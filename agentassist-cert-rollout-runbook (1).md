# Runbook: Install the `*.agentassist.adt.com` wildcard certificate (GKE Ingress, internal regional LB)

**Rollout order:** dev → test → prod
**Certificate type in GCP:** classic, self-managed **regional** SSL certificate (`us-central1`)
**Load balancer:** Regional **internal** Application Load Balancer, **created and managed by GKE Ingress**

> ⚠️ The current certificate expires on **7 Jan 2027**. Prod must be on the new certificate before then.

---

## 1. Background: what we're doing and why

### The pieces involved

| Piece | What it is | Public or secret? |
|---|---|---|
| **Leaf certificate** (`agentassist.adt.com.cer`) | Our certificate. It says "this server is `*.agentassist.adt.com` and `agentassist.adt.com`" and is signed by Sectigo. | Public |
| **Intermediate certificate** (`Sectigo_..._CA_OV_R40.cer`) | Sectigo's certificate that signed ours. Clients need it to link our cert back to a root they trust. | Public |
| **Root certificate** (`Sectigo_..._Root_R46.cer`) | Top of Sectigo's chain. Already built into browsers and operating systems. | Public |
| **Private key** (inside `agentassist.adt.com.pem`) | The secret that proves we own the certificate. Used by the load balancer in every TLS handshake. | **Secret** |

### Why we need the private key
The certificate is public; anyone can download it from our site. What proves the load balancer really *is* `agentassist.adt.com` is the private key: in each TLS handshake the LB signs part of the exchange with it, and the client checks that signature against the public key in the certificate. Without the matching key, the certificate is useless.

### Why the key must be decrypted first
The key we received is password-protected (`BEGIN ENCRYPTED PRIVATE KEY`) so it's safe while the files are passed around. GCP can't accept a password with the upload, because the LB needs the raw key on every connection. So we decrypt it **locally in Cloud Shell**, upload it, then delete the local unencrypted copy. The password never goes to GCP.

### Why we send a chain, not just our certificate
Our cert is signed by Sectigo's *intermediate*, not directly by a root, so the LB must send **leaf + intermediate** together. If the intermediate is missing, Java, mobile and server-side clients often fail with "unable to verify certificate" even if a desktop browser looks fine.

### Why one certificate covers all three environments
Subject Alternative Names (SANs) on the certificate:

- `*.agentassist.adt.com` → covers `dev.agentassist.adt.com` and `test.agentassist.adt.com`
- `agentassist.adt.com` → covers prod (a wildcard does **not** match the bare domain, so this entry is required)

Validity: **10 Dec 2026 → 26 Jun 2027**.

### ⚠️ Why we change the Ingress and NOT the load balancer directly
The load balancer (`k8s2-um-…`) was **created by GKE from a Kubernetes Ingress** (`api-connector-ingress` in namespace `ui-connector`). The GKE Ingress controller continuously makes the LB match the Ingress definition. If you change the certificate on the LB with `gcloud` or the console, the controller **puts the old one back** at its next sync, silently.

So the only correct way to change the certificate is through the **Ingress**:
- **Pre-shared cert** (most likely here): the Ingress has an annotation naming a GCP certificate (`ingress.gcp.kubernetes.io/pre-shared-cert: aa-adt-certificate`). We upload a new GCP cert and point the annotation at it.
- **Kubernetes TLS secret**: the Ingress has `spec.tls.secretName`. We update the secret and GKE creates the GCP cert itself.

Step B3 tells you which one your Ingress uses.

### Why `--region` and not `--global`
This is a **regional internal** LB in `us-central1`. Internal regional Ingress can only use **regional** certificates in the same region. A global cert won't be accepted.

---

## 2. Before you start

- [ ] You have **Compute Load Balancer Admin** (or equivalent) on each project, to create certificates.
- [ ] You have **Kubernetes edit access** to the GKE cluster (namespace `ui-connector`).
- [ ] You have the **`.pem` password for the `CN=*.agentassist.adt.com` bundle**. (Not the `CN=agentassist.adt.com` one; that's the old certificate.)
- [ ] You know **where the Ingress manifest lives** (Helm chart / repo / CI pipeline), so the change can be made permanent (Step B6).
- [ ] Change ticket/approval in place where required (especially prod).
- [ ] A low-traffic window for prod (live agent sessions use WebSockets through this LB).

### Environment reference

| Env | Hostname | GCP project ID | Region | Namespace / Ingress | Current cert | New cert name |
|---|---|---|---|---|---|---|
| dev | `dev.agentassist.adt.com` | `adtgcp-ent-dev-ccs-tlcm-fe10` | `us-central1` | `ui-connector` / `api-connector-ingress` | `aa-adt-certificate` | `aa-adt-certificate-dev-2027` |
| test | `test.agentassist.adt.com` | `adtgcp-ent-tst-ccs-tlcm-8143` | `us-central1` | confirm in B3 | confirm in B3 | `aa-adt-certificate-tst-2027` |
| prod | `agentassist.adt.com` | `<PROD_PROJECT_ID>` | `us-central1` | confirm in B3 | `aa-adt-certificate-prd` (from last install) | `aa-adt-certificate-prd-2027` |

> The namespace/ingress names for dev come from the load balancer's name (`k8s2-um-<hash>-ui-connector-api-connector-ingress-<hash>`). Confirm them for each environment in Step B3.

---

## Part A: Prepare the files (do once, reuse for all environments)

All commands run in Cloud Shell. ✅ = already done for this rollout.

### A1. Go to the certificate folder and remove leftovers ✅

```bash
cd ~/certificates-new-wildcard
rm -f privkey.pem
```

**Why:** an earlier failed decryption left an empty `privkey.pem` (0 bytes). Removing it avoids uploading an empty file by mistake.

### A2. Decrypt the private key ✅

```bash
openssl pkey -in agentassist.adt.com.pem -out privkey.pem
chmod 600 privkey.pem
head -1 privkey.pem
```

- At the prompt, type the **`.pem` password from the `*.agentassist.adt.com` block**. Nothing shows while you type; that's normal.
- Expected: `-----BEGIN PRIVATE KEY-----` (no "ENCRYPTED").

**Why:** `openssl pkey` finds the encrypted key in the bundle, decrypts it, and writes a plain key. `chmod 600` makes it readable only by you.
**Don't** use `-passin pass:...` (it saves the password in shell history), and **don't** `cat` or screenshot `privkey.pem`.

### A3. Confirm the key belongs to the certificate ✅

```bash
openssl x509 -in agentassist.adt.com.cer -noout -pubkey | openssl sha256
openssl pkey -in privkey.pem -pubout | openssl sha256
```

Expected: **both print the same hash** (`edd9a706…`).

**Why:** a certificate and its private key share one public key. Matching hashes prove they're a pair. If they differ, stop.

### A4. Convert the certificates to PEM ✅

```bash
openssl x509 -in agentassist.adt.com.cer -out leaf.pem
openssl x509 -in Sectigo_Public_Server_Authentication_CA_OV_R40.cer -out intermediate.pem
openssl x509 -in Sectigo_Public_Server_Authentication_Root_R46.cer -out root.pem
```

**Why:** GCP expects PEM (`-----BEGIN CERTIFICATE-----` text). This normalises the files so they can be joined.

### A5. Verify the chain ✅

```bash
openssl verify -CAfile root.pem -untrusted intermediate.pem leaf.pem
```

Expected: `leaf.pem: OK`

**Why:** proves our cert → intermediate → root is complete. If this fails, clients will fail too.

### A6. Decide whether to include the root

```bash
openssl x509 -in root.pem -noout -subject -issuer
```

| Result | Meaning | Action |
|---|---|---|
| `subject` and `issuer` are the same | Self-signed root; clients already have it | **Do not** include |
| `issuer` mentions **USERTrust** | Cross-signed root; helps older clients | **Include** |

### A7. Build the full chain file ✅

```bash
cat leaf.pem intermediate.pem > fullchain.pem
# Only if A6 said "Include":
# cat root.pem >> fullchain.pem

grep -c 'BEGIN CERTIFICATE' fullchain.pem
```

Expected: `2` (or `3` with the root).

**Why:** the leaf must come first, then the cert that signed it. The LB sends this file to every client as-is.

✅ **Part A done.** Keep `fullchain.pem` and `privkey.pem` until prod is finished.

---

## Part B: Install on one environment

Repeat Part B for **dev**, then **test**, then **prod**. Only the variables in B1 change.

### B1. Set the environment variables

**Dev:**
```bash
export PROJECT=adtgcp-ent-dev-ccs-tlcm-fe10
export HOST=dev.agentassist.adt.com
export REGION=us-central1
export NS=ui-connector
export INGRESS=api-connector-ingress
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
export CERT_NAME=aa-adt-certificate-prd-2027
export ENV=prd
gcloud config set project $PROJECT
cd ~/certificates-new-wildcard
```

**Why:** every later command uses these variables, so the same steps work in every environment without edits. The `2027` suffix keeps the new cert's name distinct from the current one, so the two never clash and the rollback target is obvious.

### B2. Connect to the GKE cluster

```bash
gcloud container clusters list --format="table(name,location,status)"
gcloud container clusters get-credentials <CLUSTER_NAME> --region $REGION
kubectl get ingress -A
```

Check that `$INGRESS` appears in namespace `$NS`. If the names differ, re-export `NS` / `INGRESS` with the real values.

**Why:** the certificate is controlled by the Ingress object, so we need `kubectl` access to that cluster. (If the cluster is zonal, use `--zone` instead of `--region`.)

### B3. Inspect the Ingress and back it up

```bash
kubectl get ingress $INGRESS -n $NS -o yaml > ingress-backup-$ENV.yaml

grep -E 'ingress.class|pre-shared-cert|secretName|url-map|ssl-cert' ingress-backup-$ENV.yaml
```

Check the output:

| You see | Meaning | Use |
|---|---|---|
| `kubernetes.io/ingress.class: gce-internal` (or `ingressClassName: gce-internal`) | Internal regional LB, as expected | — |
| `ingress.kubernetes.io/url-map: k8s2-um-…` | Confirms this Ingress owns the LB you saw in the console | — |
| `ingress.gcp.kubernetes.io/pre-shared-cert: aa-adt-certificate` | **Pre-shared cert** | **Path B4-A** |
| `secretName: <something>` under `tls:` | **Kubernetes TLS secret** | **Path B4-B** |

**Why:** this tells you exactly how the cert is wired, and `ingress-backup-<env>.yaml` is your rollback record.

### B4-A. (Pre-shared cert) Upload the new certificate to GCP

```bash
gcloud compute ssl-certificates create $CERT_NAME \
  --certificate=fullchain.pem \
  --private-key=privkey.pem \
  --region=$REGION

gcloud compute ssl-certificates describe $CERT_NAME --region=$REGION \
  --format="yaml(name,type,region,subjectAlternativeNames,expireTime)"
```

Expected:
- `type: SELF_MANAGED`
- `region` ends with `us-central1`
- `subjectAlternativeNames` includes `*.agentassist.adt.com` and `agentassist.adt.com`
- `expireTime: 2027-06-26…`

**Why:** this creates the certificate as a GCP resource. **Traffic is not affected yet**; nothing uses it until the Ingress points to it. Safe to do anytime.

Then point the Ingress at it (**this is the live change**):

```bash
kubectl annotate ingress $INGRESS -n $NS \
  ingress.gcp.kubernetes.io/pre-shared-cert=$CERT_NAME --overwrite
```

**Why:** the Ingress controller sees the annotation change and reconfigures the LB to serve the new cert.
**If the backup showed more than one cert** in the annotation (comma-separated), keep the others: `…pre-shared-cert=$CERT_NAME,<other-cert>`. The annotation value **replaces** the whole list.

➡️ Continue to **B5**.

### B4-B. (Kubernetes TLS secret) Update the secret

Use the secret name from B3:

```bash
export SECRET=<secretName from B3>

kubectl get secret $SECRET -n $NS -o yaml > secret-backup-$ENV.yaml
chmod 600 secret-backup-$ENV.yaml

kubectl create secret tls $SECRET -n $NS \
  --cert=fullchain.pem --key=privkey.pem \
  --dry-run=client -o yaml | kubectl apply -f -
```

**Why:** the Ingress controller watches this secret. When it changes, GKE creates a new GCP certificate from it and swaps it onto the LB. You don't create a GCP cert yourself on this path.
**Note:** `secret-backup-<env>.yaml` contains the **old private key**. Keep it only until the rollout is confirmed, then `shred -u` it.

➡️ Continue to **B5**.

### B5. Verify

Wait **3–10 minutes**. Ingress reconciliation is slower than a direct LB change.

**1. Ingress controller events:**
```bash
kubectl describe ingress $INGRESS -n $NS | sed -n '/Annotations/,/Events/p;/Events/,$p'
```
Look for the `ingress.kubernetes.io/ssl-cert` annotation showing the new cert, and `Sync` events with no errors.

**2. Console:** Network services → Load balancing → `k8s2-um-…-api-connector-ingress-…` → **Certificate** column shows the new cert.

**3. What clients actually receive:**
```bash
openssl s_client -connect $HOST:443 -servername $HOST -showcerts </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
```
Expected: `CN = *.agentassist.adt.com`, issuer `Sectigo … CA OV R40`, `notAfter=Jun 26 23:59:59 2027 GMT`.

> If this still shows the **old** cert after 10 minutes while the console shows the new one, see **Section 3: the public front end**.

**4. Functional checks:**
- [ ] Open `https://$HOST` in a browser → padlock → new expiry, no warnings.
- [ ] **WebSocket smoke test:** start a session from the Salesforce agent console / CCAI simulator. Confirm transcripts and Agent Assist suggestions flow.
- [ ] Check connector / Cloud Run logs for TLS or connection errors after the change.

### B6. Make the change permanent in the source manifests

If the Ingress is deployed from **Helm values, a manifest in a repo, or a CI/CD pipeline**, update it there too:

- Pre-shared cert path: change `ingress.gcp.kubernetes.io/pre-shared-cert: aa-adt-certificate` → `$CERT_NAME`
- Secret path: update however the secret is sourced (Secret Manager, sealed secret, etc.)

**Why:** `kubectl annotate` changes the live object only. The next deployment from the old manifest would **revert to the old certificate**, which stops working on 7 Jan 2027.

✅ **Environment done.** Move to the next only after this one has been stable (dev → test: same day is fine; test → prod: ideally a day).

---

## 3. The public front end (`35.202.238.132`)

`dig dev.agentassist.adt.com` returns a **public** IP (`35.202.238.132`), but the Ingress LB is **internal** (`100.73.16.94`). Something else sits in front: another LB, an API gateway or a proxy.

If that front layer **terminates HTTPS itself**, it has its **own** certificate and needs updating too. Check before the first change (B4), so you know what to expect:

```bash
# Cert clients currently receive via public DNS
openssl s_client -connect $HOST:443 -servername $HOST </dev/null 2>/dev/null \
  | openssl x509 -noout -fingerprint -sha256

# Cert currently on the internal Ingress LB
gcloud compute ssl-certificates describe aa-adt-certificate --region=$REGION \
  --format='value(certificate)' | openssl x509 -noout -fingerprint -sha256
```

| Result | Meaning | Action |
|---|---|---|
| Fingerprints **match** | Front layer passes TLS through; the Ingress cert is what clients see | Part B is enough |
| Fingerprints **differ** | Front layer has its own certificate | Find who owns `35.202.238.132` and update that cert too (same `fullchain.pem` / `privkey.pem`) |

---

## 4. Rollback

**Pre-shared cert path:**
```bash
kubectl annotate ingress $INGRESS -n $NS \
  ingress.gcp.kubernetes.io/pre-shared-cert=<OLD_CERT_NAME_FROM_BACKUP> --overwrite
```

**Secret path:**
```bash
kubectl apply -f secret-backup-$ENV.yaml
```

Takes effect in a few minutes. **Don't delete old certificates** until prod has been stable for a few days; they are your rollback.

---

## 5. Cleanup (after prod is done and stable)

### Remove the unencrypted key and working files from Cloud Shell
```bash
cd ~/certificates-new-wildcard
shred -u privkey.pem
shred -u secret-backup-*.yaml 2>/dev/null
rm -f leaf.pem intermediate.pem root.pem fullchain.pem
```

**Why:** Cloud Shell's home directory is persistent. An unencrypted private key left there could let someone impersonate our domain.

### Delete old GCP certificates (optional, after a few days)
```bash
gcloud compute ssl-certificates delete <OLD_CERT_NAME> --region=us-central1 --project=<PROJECT>
```
GCP refuses to delete a cert still in use, which is a useful safety check.

### Set a renewal reminder
The new certificate expires **26 Jun 2027**. Set a reminder for **early June 2027**. CA rules have shortened certificate lifetimes, so expect to repeat this roughly every 6 months.

---

## 6. Troubleshooting

| Error / symptom | Cause | Fix |
|---|---|---|
| `Mac verify error: invalid password?` | Wrong `.p12` password | Use the password from the **`*.agentassist.adt.com`** block, for the right file type. |
| `bad decrypt` / `empty password` | Wrong or empty `.pem` password | Redo A2 and type the `.pem` password carefully (it doesn't echo). |
| A3 hashes don't match | Key and cert aren't a pair | Don't upload. Check you're using files from the same bundle. |
| `privkey.pem` is 0 bytes | Leftover from a failed decrypt | `rm privkey.pem`, redo A2. |
| `The required property [project] is not currently set` | No project in this Cloud Shell session | `gcloud config set project $PROJECT` |
| `forwarding-rules list` finds nothing for the public IP | Public DNS points to a front layer, not the internal Ingress LB | Expected here. See Section 3. |
| Cert changed in console/gcloud but reverted later | GKE Ingress controller reconciled the LB | Change the **Ingress** (B4), never the LB directly. |
| Cert reverted after a deployment | Source manifest still has the old cert | Do B6. |
| Ingress event: certificate not found / invalid | Cert is global, or in a different region/project | Recreate with `--region=us-central1` in the **same project** as the cluster. |
| `ssl-certificates create` key/format error | Key still encrypted, or chain in wrong order | `head -1 privkey.pem` must not say ENCRYPTED; `fullchain.pem` starts with the leaf. |
| Browser OK, but Java/Salesforce clients fail with chain errors | Intermediate missing | Rebuild A7 (leaf + intermediate), upload under a new name, re-point the Ingress. |
| Old cert still served after 10+ minutes, console shows new | Front layer (`35.202.238.132`) has its own cert | Section 3. |

---

## 7. Rollout tracker

| Step | Dev | Test | Prod |
|---|---|---|---|
| B2 cluster connected | ☐ | ☐ | ☐ |
| B3 Ingress inspected and backed up | ☐ | ☐ | ☐ |
| Section 3 front-end fingerprint check | ☐ | ☐ | ☐ |
| B4 cert uploaded / secret updated | ☐ | ☐ | ☐ |
| B4 Ingress pointed to new cert | ☐ | ☐ | ☐ |
| B5 events/console/openssl verified | ☐ | ☐ | ☐ |
| B5 WebSocket smoke test | ☐ | ☐ | ☐ |
| B6 source manifest updated | ☐ | ☐ | ☐ |
| Old cert deleted | ☐ | ☐ | ☐ |

Part A (prepare files): ✅  Cleanup: ☐  Renewal reminder set: ☐
