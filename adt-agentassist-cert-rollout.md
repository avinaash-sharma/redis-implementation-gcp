# Runbook: Install the `*.agentassist.adt.com` wildcard certificate (classic regional cert + GKE Ingress)

**Rollout order:** dev ✅ → test → prod
**Certificate type in GCP:** classic, self-managed **regional** SSL certificate (`us-central1`)
**Load balancer:** Regional **internal** Application Load Balancer, **managed by GKE Ingress** (`ui-connector/api-connector-ingress`)

> ⚠️ The current certificate expires on **7 Jan 2027**. Prod must be on the new certificate before then.

---

## 1. Background: what we're doing and why

### The files we received

| File | What it is | Used? |
|---|---|---|
| `agentassist.adt.com.cer` | **Leaf certificate**: our cert, for `*.agentassist.adt.com` + `agentassist.adt.com`, signed by Sectigo | ✅ Yes |
| `Sectigo_Public_Server_Authentication_CA_OV_R40.cer` | **Intermediate certificate**: Sectigo's cert that signed ours | ✅ Yes |
| `Sectigo_Public_Server_Authentication_Root_R46.cer` | **Root certificate**: top of Sectigo's chain | Only to verify the chain |
| `agentassist.adt.com.pem` | Bundle: certificates + **password-protected private key** | ✅ Yes, the key comes from here |
| `agentassist.adt.com.p12` | Same cert + key in PKCS#12 format (password-protected) | Not needed |
| `agentassist.adt.com.jks` | Same cert + key as a Java keystore (password-protected) | Not needed for the LB |

### Why we need the private key
The certificate is public; anyone can download it from our site. What proves the load balancer really *is* `agentassist.adt.com` is the **private key**: in each TLS handshake the LB signs part of the exchange with it, and the client checks that signature against the public key in the certificate.

### Why we need the password
The private key inside `agentassist.adt.com.pem` is encrypted (`BEGIN ENCRYPTED PRIVATE KEY`) so it's safe while the files are passed around. GCP only accepts an **unencrypted** key, because the LB needs the raw key on every connection and can't prompt for a password. So we decrypt it **locally in Cloud Shell**, upload it, and delete the local copy afterwards. The password itself never goes to GCP.

### Where the passwords come from
The certificate owner (**Neeraj Negi**) shared the passwords on Teams, in two blocks:

| Block | Which certificate | Use it? |
|---|---|---|
| `CN=agentassist.adt.com passwords` | The **old** non-wildcard certificate | ❌ No |
| `CN=*.agentassist.adt.com passwords` | **This** wildcard certificate | ✅ Yes, use its **`.pem`** line |

Each file type (`.pem`, `.p12`, `.jks`) has a **different** password. We only need the **`.pem` password from the `*.agentassist.adt.com` block**.

> 🔒 Never put the passwords in this document, a ticket, a group chat or shell history. Type them at the prompt only.

### Why we build a chain file
Our cert is signed by Sectigo's **intermediate**, not directly by a root. The LB must send **leaf + intermediate** together so clients can link our cert to a root they trust. Without the intermediate, Java, Salesforce and other server-side clients often fail with "unable to verify certificate", even when a desktop browser looks fine.

### Why one certificate works for all three environments
SANs on the certificate:
- `*.agentassist.adt.com` → covers `dev.agentassist.adt.com` and `test.agentassist.adt.com`
- `agentassist.adt.com` → covers prod (a wildcard does **not** match the bare domain)

Validity: **10 Dec 2026 → 26 Jun 2027**.

### Why `--region=us-central1`
Our LBs are **regional internal** LBs in `us-central1`. They can only use **regional** certificates in the same region and project.

### ⚠️ Why we attach the cert through the Ingress, not the LB
The LB (`k8s2-um-…-ui-connector-api-connector-ingress-…`) was **created by GKE from a Kubernetes Ingress**. The Ingress references the GCP certificate by name through this annotation:

```
ingress.gcp.kubernetes.io/pre-shared-cert: <cert name>
```

The GKE Ingress controller keeps the LB in sync with the Ingress. If you change the certificate on the LB directly (console or `gcloud … target-https-proxies update`), the controller **silently reverts it**. So:

1. **Create** the classic certificate in GCP (`gcloud compute ssl-certificates create`). No traffic impact.
2. **Attach** it by changing the Ingress annotation (`kubectl annotate`). This is the live change.

---

## 2. Before you start

- [ ] **Compute Load Balancer Admin** (or equivalent) on the project, to create certificates.
- [ ] **Kubernetes edit access** to the GKE cluster (namespace `ui-connector`).
- [ ] The **`.pem` password** from the `CN=*.agentassist.adt.com` block.
- [ ] You know where the Ingress manifest / Helm values live, for Step B6.
- [ ] Change ticket/approval in place where required (especially prod).
- [ ] A low-traffic window for prod (agent sessions use WebSockets through this LB).

### Environment reference

| Env | Hostname | GCP project ID | Region | Namespace / Ingress | Old cert | New cert | Status |
|---|---|---|---|---|---|---|---|
| dev | `dev.agentassist.adt.com` | `adtgcp-ent-dev-ccs-tlcm-fe10` | `us-central1` | `ui-connector` / `api-connector-ingress` | `aa-adt-certificate` | `aa-adt-certificate-dev-2027` | ✅ Done |
| test | `test.agentassist.adt.com` | `adtgcp-ent-tst-ccs-tlcm-8143` | `us-central1` | confirm in B3 | confirm in B3 | `aa-adt-certificate-tst-2027` | ☐ |
| prod | `agentassist.adt.com` | `<PROD_PROJECT_ID>` | `us-central1` | confirm in B3 | `aa-adt-certificate-prd` | `aa-adt-certificate-prd-2027` | ☐ |

---

## Part A: Prepare the files (once, reused for all environments) ✅

All commands run in Cloud Shell from the certificate folder.

### A1. Go to the folder and clear leftovers

```bash
cd ~/certificates-new-wildcard
rm -f privkey.pem
```

**Why:** a failed decrypt attempt leaves an empty (0-byte) `privkey.pem`. Removing it prevents uploading an empty key by mistake.

### A2. Decrypt the private key (uses the password)

```bash
openssl pkey -in agentassist.adt.com.pem -out privkey.pem
chmod 600 privkey.pem
head -1 privkey.pem
```

- At `Enter pass phrase`, type the **`.pem` password from the `*.agentassist.adt.com` block**. Nothing appears on screen while typing; that's normal.
- Expected output: `-----BEGIN PRIVATE KEY-----` (no word "ENCRYPTED").

**Why:** `openssl pkey` finds the encrypted key inside the `.pem` bundle (skipping the certificate blocks), decrypts it, and writes a plain key. `chmod 600` makes it readable only by you.

**Don't:**
- use `-passin pass:<password>` (it saves the password in shell history)
- `cat`, print or screenshot `privkey.pem`

### A3. Confirm the key matches the certificate

```bash
openssl x509 -in agentassist.adt.com.cer -noout -pubkey | openssl sha256
openssl pkey -in privkey.pem -pubout | openssl sha256
```

Expected: **both lines print the same hash** (`edd9a706…`).

**Why:** a certificate and its private key share one public key. Matching hashes prove they're a pair. If they differ, **stop**; you have the wrong key.

### A4. Convert the certificates to PEM

```bash
openssl x509 -in agentassist.adt.com.cer -out leaf.pem
openssl x509 -in Sectigo_Public_Server_Authentication_CA_OV_R40.cer -out intermediate.pem
openssl x509 -in Sectigo_Public_Server_Authentication_Root_R46.cer -out root.pem
```

**Why:** GCP expects PEM format (`-----BEGIN CERTIFICATE-----` text). This puts all three in the same format so they can be checked and joined.

### A5. Verify the chain

```bash
openssl verify -CAfile root.pem -untrusted intermediate.pem leaf.pem
```

Expected: `leaf.pem: OK`

**Why:** proves leaf → intermediate → root links up correctly. If this fails, clients will fail too.

### A6. Build the chain file

```bash
cat leaf.pem intermediate.pem > fullchain.pem
grep -c 'BEGIN CERTIFICATE' fullchain.pem
```

Expected: `2`

**Why:**
- **Order matters**: the leaf first, then the intermediate that signed it.
- The **root is left out** on purpose. Clients already have trusted roots built in, and sending it only adds bytes to every handshake.

✅ **Part A done.** You now have:
- `fullchain.pem`: leaf + intermediate (the certificate to upload)
- `privkey.pem`: unencrypted private key (keep private, delete after prod)

---

## Part B: Install on one environment

Repeat for **test**, then **prod**. Only the variables in B1 change. (Dev is already done.)

### B1. Set the environment variables

**Dev** (done; kept for reference/rollback):
```bash
export PROJECT=adtgcp-ent-dev-ccs-tlcm-fe10
export HOST=dev.agentassist.adt.com
export REGION=us-central1
export NS=ui-connector
export INGRESS=api-connector-ingress
export OLD_CERT=aa-adt-certificate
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
export NS=ui-connector               # confirm in B3
export INGRESS=api-connector-ingress # confirm in B3
export OLD_CERT=<from B3>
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
export NS=ui-connector               # confirm in B3
export INGRESS=api-connector-ingress # confirm in B3
export OLD_CERT=aa-adt-certificate-prd  # confirm in B3
export CERT_NAME=aa-adt-certificate-prd-2027
export ENV=prd
gcloud config set project $PROJECT
cd ~/certificates-new-wildcard
```

**Why:** every later command uses these variables, so the steps are identical across environments. The `-2027` suffix keeps the new cert distinct from the current one, so the two never clash and rollback is just "point back to `$OLD_CERT`".

### B2. Create the classic certificate in GCP (no traffic impact)

```bash
gcloud compute ssl-certificates create $CERT_NAME \
  --certificate=fullchain.pem \
  --private-key=privkey.pem \
  --region=$REGION
```

Confirm what GCP stored:

```bash
gcloud compute ssl-certificates describe $CERT_NAME --region=$REGION \
  --format="yaml(name,type,region,subjectAlternativeNames,expireTime)"
```

Expected:
- `type: SELF_MANAGED`
- `region` ends with `us-central1`
- `subjectAlternativeNames`: `*.agentassist.adt.com`, `agentassist.adt.com`
- `expireTime: 2027-06-26…`

**Why:** this uploads the chain + key as a GCP certificate resource. **Nothing uses it yet**, so this step is safe to run anytime.

### B3. Connect to the cluster and back up the Ingress

```bash
gcloud container clusters list --format="table(name,location,status)"
gcloud container clusters get-credentials <CLUSTER_NAME> --region $REGION

kubectl get ingress -A
kubectl get ingress $INGRESS -n $NS -o yaml > ingress-backup-$ENV.yaml
grep -E 'pre-shared-cert|secretName|url-map' ingress-backup-$ENV.yaml
```

Check the output:
- `ingress.gcp.kubernetes.io/pre-shared-cert: <old cert>` → as expected. Note the name; that's your `OLD_CERT` (re-export it if different).
- `ingress.kubernetes.io/url-map: k8s2-um-…` → confirms this Ingress owns the LB you see in the console.
- If the annotation lists **more than one** cert (comma-separated), note all of them; see B4.
- If you see `secretName:` under `tls:` instead → **stop**: this environment uses a Kubernetes TLS secret, not a pre-shared cert (see Troubleshooting).

**Why:** confirms how the cert is wired, and `ingress-backup-<env>.yaml` is your rollback record.

### B4. Attach the new certificate via the Ingress (the live change)

```bash
kubectl annotate ingress $INGRESS -n $NS \
  ingress.gcp.kubernetes.io/pre-shared-cert=$CERT_NAME --overwrite
```

If B3 showed other certs in the annotation that must stay:
```bash
kubectl annotate ingress $INGRESS -n $NS \
  ingress.gcp.kubernetes.io/pre-shared-cert=$CERT_NAME,<other-cert> --overwrite
```

**Why:** the Ingress controller picks up the annotation change and reconfigures the LB to serve the new cert. The annotation value **replaces** the whole list, so include any other certs you need to keep.

### B5. Verify

Wait **3–10 minutes** for the Ingress controller to sync.

**1. Ingress shows the new cert:**
```bash
kubectl describe ingress $INGRESS -n $NS | grep -E 'pre-shared-cert|ssl-cert'
kubectl describe ingress $INGRESS -n $NS | sed -n '/Events/,$p'
```
Expected: both annotations show `$CERT_NAME`; events show `Sync` with no errors.

**2. Console:** Network services → Load balancing → `k8s2-um-…-api-connector-ingress-…` → **Certificate** column = `$CERT_NAME`.

**3. What clients receive:**
```bash
openssl s_client -connect $HOST:443 -servername $HOST </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
```
Expected: `CN = *.agentassist.adt.com`, issuer `Sectigo … CA OV R40`, `notAfter=Jun 26 23:59:59 2027 GMT`.

**4. Functional checks:**
- [ ] `https://$HOST` in a browser → padlock → new expiry, no warnings.
- [ ] **WebSocket smoke test** from the Salesforce agent console / CCAI simulator: transcripts and Agent Assist suggestions flow.
- [ ] No new TLS/connection errors in connector or Cloud Run logs.

### B6. Make the change permanent in the source manifests

`kubectl annotate` changes only the live Ingress. If the Ingress is deployed from **Helm values, a manifest in a repo, or a CI/CD pipeline**, update the annotation there too:

```yaml
ingress.gcp.kubernetes.io/pre-shared-cert: aa-adt-certificate-<env>-2027
```

**Why:** the next deployment from the old manifest would **switch back to the old certificate**, which stops working on **7 Jan 2027**.

✅ **Environment done.** Move to the next one after this one is stable (test → prod: ideally a day apart).

---

## 3. Rollback

Point the Ingress back at the old certificate:

```bash
kubectl annotate ingress $INGRESS -n $NS \
  ingress.gcp.kubernetes.io/pre-shared-cert=$OLD_CERT --overwrite
```

Or restore the full backup:

```bash
kubectl apply -f ingress-backup-$ENV.yaml
```

Takes effect in a few minutes. **Don't delete old certificates** until prod has been stable for a few days; they are the rollback.

---

## 4. Cleanup (after prod is done and stable)

### Remove the unencrypted key and working files
```bash
cd ~/certificates-new-wildcard
shred -u privkey.pem
rm -f leaf.pem intermediate.pem root.pem fullchain.pem
```

**Why:** Cloud Shell's home directory is persistent. An unencrypted private key left there could let someone impersonate our domain.

### Delete old certificates (optional, a few days after prod)
```bash
gcloud compute ssl-certificates delete <OLD_CERT> --region=us-central1 --project=<PROJECT>
```
GCP refuses to delete a cert that's still in use, which is a useful safety check.

### Set a renewal reminder
The new certificate expires **26 Jun 2027**. Set a reminder for **early June 2027** and ask the cert owner for the new bundle **and passwords** together. CA rules have shortened certificate lifetimes, so expect to repeat this roughly every 6 months.

---

## 5. Troubleshooting

| Error / symptom | Cause | Fix |
|---|---|---|
| `bad decrypt` / `empty password` on A2 | Wrong password, or password from the wrong block | Use the **`.pem`** line from the **`CN=*.agentassist.adt.com`** block. Type carefully; it doesn't echo. |
| `Mac verify error: invalid password?` | You're opening the `.p12` (different password) | Not needed; use the `.pem` as in A2. |
| `privkey.pem` is 0 bytes | Leftover from a failed decrypt | `rm privkey.pem`, redo A2. |
| A3 hashes don't match | Key and cert aren't a pair | Don't upload. Check the files are from the same bundle. |
| `The required property [project] is not currently set` | No project set in this Cloud Shell session | `gcloud config set project $PROJECT` |
| `ssl-certificates create` key/format error | Key still encrypted, or wrong chain order | `head -1 privkey.pem` must not say ENCRYPTED; `fullchain.pem` must start with the leaf. |
| `already exists` on B2 | Cert with that name already created | Fine if it's this cert (check with `describe`); continue to B3. |
| Ingress event: certificate not found | Cert is global, or in another region/project | Recreate with `--region=us-central1` in the **same project** as the cluster. |
| Cert changed on LB but reverted later | Changed the LB directly; Ingress controller reconciled | Always change the **Ingress annotation** (B4). |
| Cert reverted after a deployment | Source manifest still has the old name | Do B6. |
| B3 shows `secretName` instead of `pre-shared-cert` | That Ingress uses a Kubernetes TLS secret | Update the secret instead: `kubectl create secret tls <secretName> -n $NS --cert=fullchain.pem --key=privkey.pem --dry-run=client -o yaml \| kubectl apply -f -` (back up the old secret first). B2 isn't needed in that case. |
| Browser OK, but Java/Salesforce clients fail with chain errors | Intermediate missing from the chain | Rebuild A6, create the cert under a new name, re-annotate. |
| `forwarding-rules list` finds nothing for the public DNS IP | Public DNS points to a front layer, not the internal Ingress LB | Expected. Use the console LB page / Ingress to find the LB instead. |
| Old cert still served publicly 10+ min after console shows the new one | A front layer in front of the internal LB has its own cert | Compare fingerprints of `openssl s_client` vs. the GCP cert; if different, update the front layer too. |

---

## 6. Rollout tracker

| Step | Dev | Test | Prod |
|---|---|---|---|
| B2 classic cert created | ✅ | ☐ | ☐ |
| B3 Ingress backed up | ✅ | ☐ | ☐ |
| B4 Ingress annotated | ✅ | ☐ | ☐ |
| B5 verified (openssl + console) | ✅ | ☐ | ☐ |
| B5 WebSocket smoke test | ☐ | ☐ | ☐ |
| B6 source manifest updated | ☐ | ☐ | ☐ |
| Old cert deleted | ☐ | ☐ | ☐ |

Part A (prepare files): ✅  Cleanup: ☐  Renewal reminder set: ☐
