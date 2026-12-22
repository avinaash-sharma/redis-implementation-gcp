# Runbook: Install the `*.agentassist.adt.com` wildcard certificate on GCP load balancers

**Rollout order:** dev → test → prod
**Certificate type in GCP:** classic, self-managed SSL certificate (`gcloud compute ssl-certificates`)
**Load balancer type:** regional HTTPS load balancer in `us-central1`

> ⚠️ The current certificate expires on **7 Jan 2027**. Prod must be on the new certificate before then.

---

## 1. Background: what we're doing and why

### The pieces involved

| Piece | What it is | Public or secret? |
|---|---|---|
| **Leaf certificate** (`agentassist.adt.com.cer`) | Our certificate. It says "this server is `*.agentassist.adt.com` and `agentassist.adt.com`" and is signed by Sectigo. | Public |
| **Intermediate certificate** (`Sectigo_..._CA_OV_R40.cer`) | Sectigo's certificate that signed ours. Browsers need it to link our cert back to a root they trust. | Public |
| **Root certificate** (`Sectigo_..._Root_R46.cer`) | The top of Sectigo's chain. Browsers and OSes already have trusted roots built in. | Public |
| **Private key** (inside `agentassist.adt.com.pem`) | The secret that proves we own the certificate. The load balancer uses it in every TLS handshake. | **Secret** |

### Why we need the private key
The certificate is public; anyone can download it from our site. What proves the load balancer really *is* `agentassist.adt.com` is the private key: during each TLS handshake the LB signs part of the exchange with it, and the browser checks that signature against the public key inside the certificate. Without the matching key, the certificate is useless.

### Why the key has to be decrypted first
The key we received is password-protected (`BEGIN ENCRYPTED PRIVATE KEY`) so it's safe while the files are passed around. GCP has no way to accept a password with the upload, because the LB needs the raw key on every connection. So we decrypt it **locally in Cloud Shell**, upload it, and delete the local unencrypted copy afterwards. GCP encrypts it on its own side. The password never goes to GCP.

### Why we send a "chain" and not just our certificate
Browsers trust a short list of root CAs. Our cert is signed by Sectigo's *intermediate*, not directly by a root, so the LB must send **leaf + intermediate** together. If the intermediate is missing, some clients (especially Java, mobile and older systems) fail with "unable to verify certificate" even though browsers on desktops may look fine.

### Why one certificate works for all three environments
The certificate's Subject Alternative Names (SANs) are:

- `*.agentassist.adt.com` → covers `dev.agentassist.adt.com` and `test.agentassist.adt.com`
- `agentassist.adt.com` → covers prod (a wildcard does **not** match the bare domain, so this second entry is required)

Validity: **10 Dec 2026 → 26 Jun 2027**.

### Why `--region` and not `--global`
Our load balancers are **regional** (`us-central1`). A certificate resource must be in the same scope as the proxy that uses it: regional certs for regional proxies, global for global. Mixing them fails.

---

## 2. Before you start

- [ ] You have **Compute Load Balancer Admin** (or equivalent) on the dev, test and prod projects.
- [ ] You have the **`.pem` password for the `CN=*.agentassist.adt.com` bundle**. (Not the `CN=agentassist.adt.com` one; that's the old certificate.)
- [ ] Any change ticket/approval needed for the environment is in place (especially prod).
- [ ] You know a low-traffic window for prod (live agent sessions use WebSockets through this LB).

### Environment reference

| Env | Hostname | GCP project | Region | New cert name |
|---|---|---|---|---|
| dev | `dev.agentassist.adt.com` | `adtgcp-ent-dev-ccs-tlcm-fe10` | `us-central1` | `aa-adt-certificate-dev-2027` |
| test | `test.agentassist.adt.com` | `adtgcp-ent-tst-ccs-tlcm-8143` | `us-central1` | `aa-adt-certificate-tst-2027` |
| prod | `agentassist.adt.com` | `<PROD_PROJECT_ID>` | `us-central1` | `aa-adt-certificate-prd-2027` |

> Confirm the region for each environment in Step B2. If the forwarding rule shows a different region, use that one.

---

## Part A: Prepare the files (do once, reuse for all environments)

All commands run in Cloud Shell.

### A1. Go to the certificate folder and remove leftovers

```bash
cd ~/certificates-new-wildcard
rm -f privkey.pem
```

**Why:** an earlier failed decryption attempt left an empty `privkey.pem` (0 bytes). Removing it avoids uploading an empty file by mistake.

### A2. Decrypt the private key

```bash
openssl pkey -in agentassist.adt.com.pem -out privkey.pem
chmod 600 privkey.pem
head -1 privkey.pem
```

- At the prompt, type the **`.pem` password from the `*.agentassist.adt.com` block**. Nothing shows on screen while you type; that's normal.
- Expected output of `head -1`: `-----BEGIN PRIVATE KEY-----` (no word "ENCRYPTED").

**Why:** `openssl pkey` finds the encrypted key inside the bundle (it skips the certificate blocks), decrypts it with the password, and writes a plain key. `chmod 600` makes the file readable only by you.
**Don't** pass the password with `-passin pass:...`, because that would save it in your shell history.

### A3. Confirm the key belongs to the certificate

```bash
openssl x509 -in agentassist.adt.com.cer -noout -pubkey | openssl sha256
openssl pkey -in privkey.pem -pubout | openssl sha256
```

Expected: **both lines print the same hash** (starting `edd9a706…`).

**Why:** every certificate contains a public key, and every private key has exactly one matching public key. If the two hashes match, this key and this certificate are a pair. If they don't, stop: uploading would fail or, worse, serve a broken cert.

### A4. Convert the certificates to PEM

```bash
openssl x509 -in agentassist.adt.com.cer -out leaf.pem
openssl x509 -in Sectigo_Public_Server_Authentication_CA_OV_R40.cer -out intermediate.pem
openssl x509 -in Sectigo_Public_Server_Authentication_Root_R46.cer -out root.pem
```

**Why:** GCP expects PEM format (the `-----BEGIN CERTIFICATE-----` text format). This normalises all three files so they can be joined.

### A5. Verify the chain

```bash
openssl verify -CAfile root.pem -untrusted intermediate.pem leaf.pem
```

Expected: `leaf.pem: OK`

**Why:** this proves the chain is complete: our cert was signed by the intermediate, and the intermediate by the root. If this fails, a client will fail too.

### A6. Decide whether to include the root

```bash
openssl x509 -in root.pem -noout -subject -issuer
```

| Result | Meaning | Action |
|---|---|---|
| `subject` and `issuer` are the same | Self-signed root. Clients already have it. | **Do not** include it |
| `issuer` mentions **USERTrust** | Cross-signed root. Helps older clients that don't trust R46 directly. | **Include** it |

### A7. Build the full chain file

```bash
cat leaf.pem intermediate.pem > fullchain.pem

# Only if A6 said "Include":
# cat root.pem >> fullchain.pem

grep -c 'BEGIN CERTIFICATE' fullchain.pem
```

Expected: `2` (or `3` if you added the root).

**Why:** order matters. The leaf must come first, then the cert that signed it. The LB sends this file as-is to every client.

✅ **Part A done.** You now have `fullchain.pem` and `privkey.pem`. Keep them until prod is finished.

---

## Part B: Install on one environment

Repeat Part B for **dev**, then **test**, then **prod**. Only the variables in B1 change.

### B1. Set the environment variables

**Dev:**
```bash
export PROJECT=adtgcp-ent-dev-ccs-tlcm-fe10
export HOST=dev.agentassist.adt.com
export REGION=us-central1
export CERT_NAME=aa-adt-certificate-dev-2027
export ENV=dev
gcloud config set project $PROJECT
cd ~/certificates-new-wildcard
```

**Test:**
```bash
export PROJECT=adtgcp-ent-tst-ccs-tlcm-8143
export HOST=test.agentassist.adt.com
export REGION=us-central1
export CERT_NAME=aa-adt-certificate-tst-2027
export ENV=tst
gcloud config set project $PROJECT
cd ~/certificates-new-wildcard
```

**Prod:**
```bash
export PROJECT=<PROD_PROJECT_ID>
export HOST=agentassist.adt.com
export REGION=us-central1
export CERT_NAME=aa-adt-certificate-prd-2027
export ENV=prd
gcloud config set project $PROJECT
cd ~/certificates-new-wildcard
```

**Why:** every later command uses these variables, so the same steps work for every environment with no edits. The cert name includes `2027` so it doesn't clash with the existing cert (e.g. `aa-adt-certificate-prd`) and it's obvious which is newer.

### B2. Find the load balancer that serves this hostname

```bash
dig +short $HOST
```

Copy the IP it prints, then:

```bash
gcloud compute forwarding-rules list --filter="IPAddress=<IP_FROM_DIG>" \
  --format="table(name,region.basename(),IPAddress,portRange,target.basename())"
```

Check the output:
- **`REGION`** should be `us-central1`. If it's different, `export REGION=<that region>`.
- **`TARGET`** is the HTTPS proxy name. Save it:

```bash
export PROXY=<TARGET_FROM_ABOVE>
```

**Why:** going DNS → IP → forwarding rule → proxy guarantees you change the proxy that actually serves this hostname, not one with a similar name.
**If nothing matches:** the LB may be in another project, or something (CDN/WAF) sits in front of it. Find out before continuing.

### B3. Back up the proxy's current configuration

```bash
gcloud compute target-https-proxies describe $PROXY --region=$REGION \
  --format="yaml(sslCertificates,certificateMap)" | tee proxy-backup-$ENV.yaml
```

Check the output:
- **`certificateMap:` is present** → **STOP.** When a certificate map is attached, the LB ignores classic certificates. You'd need to update the Certificate Manager map instead.
- **`sslCertificates:`** lists the certs currently attached. Note **every** name; you'll need them in B5 and for rollback.

**Why:** this file is your rollback record. It shows exactly what the proxy looked like before the change.

### B4. Upload the certificate to GCP

```bash
gcloud compute ssl-certificates create $CERT_NAME \
  --certificate=fullchain.pem \
  --private-key=privkey.pem \
  --region=$REGION
```

Then confirm what GCP stored:

```bash
gcloud compute ssl-certificates describe $CERT_NAME --region=$REGION \
  --format="yaml(name,type,region,subjectAlternativeNames,expireTime)"
```

Expected:
- `type: SELF_MANAGED`
- `subjectAlternativeNames` includes `*.agentassist.adt.com` and `agentassist.adt.com`
- `expireTime` is `2027-06-26…`

**Why:** this creates the certificate as a resource in GCP. **It does not affect traffic yet**; nothing uses it until it's attached in B5. Safe to do anytime.

### B5. Attach the certificate to the proxy (the live change)

**If the backup in B3 showed only the old agentassist certificate:**
```bash
gcloud compute target-https-proxies update $PROXY --region=$REGION \
  --ssl-certificates=$CERT_NAME
```

**If the backup showed other certificates that must stay** (for other hostnames):
```bash
gcloud compute target-https-proxies update $PROXY --region=$REGION \
  --ssl-certificates=$CERT_NAME,<other-cert-1>,<other-cert-2>
```

**Why this needs care:**
- `--ssl-certificates` **replaces the whole list**. Any cert you leave out is removed from the proxy.
- The **first** cert in the list is the default, served when a client's hostname doesn't match any cert.
- Don't include the *old* agentassist cert alongside the new one; both match the same names.

### B6. Verify

Wait **2–5 minutes** for the change to reach all Google front ends, then:

```bash
openssl s_client -connect $HOST:443 -servername $HOST -showcerts </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
```

Expected:
- `subject` … `CN = *.agentassist.adt.com`
- `issuer` … `Sectigo Public Server Authentication CA OV R40`
- `notAfter=Jun 26 23:59:59 2027 GMT`

Check the chain is being sent:

```bash
openssl s_client -connect $HOST:443 -servername $HOST -showcerts </dev/null 2>/dev/null \
  | grep -c 'BEGIN CERTIFICATE'
```

Expected: `2` (or `3` if you included the root).

Then the functional checks:
- [ ] Open `https://$HOST` in a browser → padlock → certificate shows the new expiry, no warnings.
- [ ] **WebSocket smoke test:** start a session from the Salesforce agent console / CCAI simulator and confirm transcripts and Agent Assist suggestions still flow.
- [ ] Check Cloud Run / connector logs for TLS or connection errors in the minutes after the change.

✅ **Environment done.** Move to the next one only after this environment has been stable for a reasonable time (for dev → test, same day is fine; for test → prod, ideally a day).

---

## 3. Rollback

If anything breaks after B5, point the proxy back at the old certificate(s) listed in `proxy-backup-<env>.yaml`:

```bash
gcloud compute target-https-proxies update $PROXY --region=$REGION \
  --ssl-certificates=<OLD_CERT_NAME>[,<other certs from the backup>]
```

Takes effect in a few minutes.
**Don't delete the old certificate resources** until prod has been stable for a few days; they are your rollback.

---

## 4. Cleanup (after prod is done and stable)

### Delete the unencrypted key from Cloud Shell
```bash
cd ~/certificates-new-wildcard
shred -u privkey.pem
rm -f leaf.pem intermediate.pem root.pem fullchain.pem
```

**Why:** Cloud Shell's home directory is persistent. An unencrypted private key left there is the one file in this process that could let someone impersonate our domain.

### Delete the old certificate resources (optional, after a few days)
```bash
gcloud compute ssl-certificates delete <OLD_CERT_NAME> --region=us-central1 --project=<PROJECT>
```
Only once no proxy references them; GCP will refuse to delete a cert that's still attached.

### Set a renewal reminder
The new certificate expires **26 Jun 2027**. Put a reminder in for **early June 2027**. CA rules have shortened maximum certificate lifetimes, so expect to repeat this roughly every 6 months.

---

## 5. Troubleshooting

| Error / symptom | Cause | Fix |
|---|---|---|
| `Mac verify error: invalid password?` | Wrong password for the `.p12` | Use the password from the **`*.agentassist.adt.com`** block, and the one for the right file type. |
| `bad decrypt` / `empty password` | Wrong or empty password for the `.pem` key | Re-run A2 and type the `.pem` password carefully (it doesn't echo). |
| A3 hashes don't match | Key and cert aren't a pair | Don't upload. Check you're using the files from the same bundle. |
| `privkey.pem` is 0 bytes | Leftover from a failed decrypt | `rm privkey.pem` and redo A2. |
| `The required property [project] is not currently set` | No project configured in this Cloud Shell session | Run `gcloud config set project $PROJECT` (B1). |
| `ssl-certificates create` fails with a key/format error | Key still encrypted, or chain in wrong order | `head -1 privkey.pem` must not say ENCRYPTED; `fullchain.pem` must start with the leaf. |
| Proxy update fails with a "not found" or scope error | Cert is global and proxy regional (or vice versa), or different region | Create the cert with the **same** `--region` as the proxy. |
| Browser fine, but Java/mobile/Salesforce callouts fail with chain errors | Intermediate missing from `fullchain.pem` | Rebuild A7 with leaf + intermediate, upload under a new name, re-attach. |
| Old cert still served after the update | Propagation delay | Wait 5–10 minutes; check you updated the proxy found in B2. |
| `certificateMap` shown in B3 | LB uses Certificate Manager, not classic certs | Stop and update the certificate map instead. |

---

## 6. Rollout tracker

| Step | Dev | Test | Prod |
|---|---|---|---|
| B2 proxy identified | ☐ | ☐ | ☐ |
| B3 backup saved | ☐ | ☐ | ☐ |
| B4 cert uploaded | ☐ | ☐ | ☐ |
| B5 cert attached | ☐ | ☐ | ☐ |
| B6 openssl check | ☐ | ☐ | ☐ |
| B6 WebSocket smoke test | ☐ | ☐ | ☐ |
| Old cert deleted | ☐ | ☐ | ☐ |

Part A (prepare files): ☐  Cleanup: ☐  Renewal reminder set: ☐
