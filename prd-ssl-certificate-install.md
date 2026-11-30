# PRD — SSL Certificate Install: `aa-adt-certificate-prd`

| | |
|---|---|
| **Project** | `adtgcp-ent-prd-ccs-nsght-f9f1` |
| **Region** | `us-central1` |
| **Certificate resource** | `aa-adt-certificate-prd` (regional, self-managed) |
| **Hostname** | `agentassist.adt.com` (SANs: `agentassist.adt.com`, `www.agentassist.adt.com`) |
| **Issuer** | Sectigo Public Server Authentication CA OV R36 → Root R46 |
| **Valid** | 23 Jun 2026 → **7 Jan 2027 23:59:59 GMT** |
| **Installed** | 30 Nov 2026 (`creationTimestamp: 2026-11-30T05:44:57-08:00`) |
| **TST equivalent** | `aa-adt-certificate-tst` (same cert, same expiry) in `adtgcp-ent-tst-ccs-tlcm-8143` |
| **Run from** | Cloud Shell (these are control-plane calls; no VPC access needed) |

---

## What this certificate is for

```
Salesforce LWC → F5 XC → [TLS] → GCP internal Application LB (100.73.12.58) → pods (ui-connector)
                                  ▲
                                  └─ presents aa-adt-certificate-prd
```

The internal load balancer handles the encryption for the F5 → GCP hop. To do that it needs:

- the **certificate chain**, which proves "I am `agentassist.adt.com`";
- the **private key**, which proves it owns that certificate.

GCP stores both together as an **SSL certificate resource**. The prod Ingress (`api-connector-ingress`) references it by name through the annotation `ingress.gcp.kubernetes.io/pre-shared-cert: "aa-adt-certificate-prd"`.

**Creating the resource does not affect any traffic.** It sits unused until a load balancer references it.

---

## Inputs

These files are produced by `~/verify-cert.sh` in `~/prd-cert/`, built from the ADT package in `~/production_ADT/certificates/agentassist.adt.com_2026/`.

| File | Contents | Why it's in this form |
|---|---|---|
| `fullchain.pem` | Leaf cert **first**, then the R36 intermediate. **No root.** | GCP checks the private key against the *first* certificate. Clients need the intermediate to build the trust path. They already have the root, and sending it caused "self-signed certificate in chain" warnings in DEV. The ADT bundle was intermediate-first, so it had to be rebuilt. |
| `tls.key` | RSA 2048 private key, unencrypted PEM, no extra text | A load balancer can't enter a passphrase. GCP also rejects the PKCS#12 "Bag Attributes" text that came with the export (`unexpected data before 1PEM block`). |
| `leaf.pem` | Leaf cert only | Used for the fingerprint comparison after upload. |

---

## Step 1 — Pre-check (read-only)

```bash
D=$HOME/prd-cert; PRD=adtgcp-ent-prd-ccs-nsght-f9f1
ls -l "$D"/fullchain.pem "$D"/tls.key "$D"/leaf.pem
grep -c "BEGIN CERTIFICATE" "$D"/fullchain.pem
openssl x509 -in "$D"/fullchain.pem -noout -subject -enddate
CP=$(openssl x509 -in "$D"/fullchain.pem -noout -pubkey 2>/dev/null)
KP=$(openssl pkey -in "$D"/tls.key -pubout 2>/dev/null)
if [ -n "$CP" ] && [ "$CP" = "$KP" ]; then echo "PASS key matches"; else echo "FAIL (missing file or mismatch)"; fi
gcloud compute ssl-certificates list --project $PRD
```

| Command | What it does | Why |
|---|---|---|
| `D=...; PRD=...` | Sets the folder and project once | Full paths work from any folder. Earlier runs failed because the shell was in a different folder. |
| `ls -l` | Confirms the three files exist | Every check below is meaningless if a file is missing. |
| `grep -c "BEGIN CERTIFICATE"` | Counts the certs in the chain | Must be **2**: leaf + intermediate. |
| `openssl x509 ... -subject -enddate` | Shows the *first* cert's subject and expiry | Confirms the leaf (`CN = agentassist.adt.com`) is first, and records the expiry. |
| `CP=` / `KP=` / `if` | Compares the cert's public key with the key file's public key | Proves the key belongs to the cert. **The `-n "$CP"` guard matters:** without it, two missing files produce two empty strings that "match" and print a false PASS. That happened once during this work. |
| `ssl-certificates list` | Lists existing certs in prod | Confirms the name `aa-adt-certificate-prd` isn't already taken. |

**Result on 30 Nov 2026:**
- 3 files present.
- `2` certs.
- `subject=C = US, ST = Florida, O = ADT LLC, CN = agentassist.adt.com`, `notAfter=Jan 7 23:59:59 2027 GMT`.
- `PASS key matches`.

---

## Step 2 — Create the certificate resource

```bash
gcloud compute ssl-certificates create aa-adt-certificate-prd \
  --certificate="$D"/fullchain.pem --private-key="$D"/tls.key \
  --region=us-central1 --project=$PRD
```

| Flag | What it does | Why |
|---|---|---|
| `aa-adt-certificate-prd` | Resource name | Follows the TST naming (`aa-adt-certificate-tst`). This exact name goes in the Ingress annotation. |
| `--certificate` | Uploads the chain | Leaf first, so GCP pairs it with the key correctly. |
| `--private-key` | Uploads the key | GCP stores it encrypted. It never enters the cluster or any manifest. That's the advantage of a pre-shared cert over a Kubernetes TLS Secret. |
| `--region=us-central1` | Makes it a **regional** resource | The internal Ingress (`gce-internal`) accepts only regional certificates, in the same region as the load balancer. A cert created without `--region` would be global and unusable here. |
| `--project=$PRD` | Targets prod explicitly | Doesn't rely on whichever project Cloud Shell currently has set. |

**What can't go wrong here:**
- If the command fails (bad format, key mismatch, name taken, missing IAM), **nothing is created**. Fix the cause and rerun.
- Certificate resources can't be changed after creation. A renewal is always a *new* resource; see "Renewal" below.

**Result on 30 Nov 2026:**

```
Created [.../projects/adtgcp-ent-prd-ccs-nsght-f9f1/regions/us-central1/sslCertificates/aa-adt-certificate-prd].
NAME: aa-adt-certificate-prd
TYPE: SELF_MANAGED
CREATION_TIMESTAMP: 2026-11-30T05:44:57.387-08:00
EXPIRE_TIME: 2027-01-07T15:59:59.000-08:00
REGION: us-central1
```

---

## Step 3 — Verify what GCP stored

### 3a. Metadata

```bash
gcloud compute ssl-certificates describe aa-adt-certificate-prd --region=us-central1 --project=$PRD \
  --format="yaml(name,type,region,expireTime,subjectAlternativeNames)"
```

**What it does:** shows what GCP parsed out of the uploaded certificate.

**Why:** it proves GCP read the cert correctly. It's regional, the expiry is right, and the hostname is covered.

| Field | Expected | Result |
|---|---|---|
| `type` | `SELF_MANAGED` | ✅ `SELF_MANAGED` |
| `region` | `.../regions/us-central1` | ✅ |
| `expireTime` | `2027-01-07T15:59:59-08:00` (= 23:59:59 GMT) | ✅ |
| `subjectAlternativeNames` | `agentassist.adt.com`, `www.agentassist.adt.com` | ✅ both |

### 3b. Fingerprint: is it exactly our certificate?

```bash
echo "GCP : $(gcloud compute ssl-certificates describe aa-adt-certificate-prd --region=us-central1 --project=$PRD \
  --format='value(certificate)' | openssl x509 -noout -fingerprint -sha256)"
echo "LOCAL: $(openssl x509 -in "$D"/leaf.pem -noout -fingerprint -sha256)"
```

**What it does:**
- Downloads the certificate GCP stored and computes its SHA-256 fingerprint.
- Computes the fingerprint of the local leaf.

**Why:** a fingerprint is unique to one exact certificate. If the two match, GCP holds the precise cert we verified, not an older one or a different cert in the bundle.

**Result on 30 Nov 2026:**

```
GCP  : sha256 Fingerprint=F4:59:86:6D:ED:1E:22:39:C2:02:15:C2:B5:F1:A8:4C:26:2F:0F:65:FF:4A:5B:F9:65:0B:03:D8:4F:FE:06:F7
LOCAL: sha256 Fingerprint=F4:59:86:6D:ED:1E:22:39:C2:02:15:C2:B5:F1:A8:4C:26:2F:0F:65:FF:4A:5B:F9:65:0B:03:D8:4F:FE:06:F7
```

✅ Identical.

### 3c. Chain completeness

```bash
gcloud compute ssl-certificates describe aa-adt-certificate-prd --region=us-central1 --project=$PRD \
  --format='value(certificate)' | grep -c "BEGIN CERTIFICATE"
```

**What it does:** counts the certificates GCP stored.

**Why:** the load balancer sends clients exactly what's stored here. If the intermediate is missing, strict clients fail with "unable to get local issuer certificate".

**Expected / result:** `2` ✅

---

## Step 4 — Remove the working key copy

```bash
shred -u ~/prd-cert/tls.key ~/prd-cert/agentassist.adt.com.key && ls -l ~/prd-cert
```

**What it does:** overwrites and deletes the decrypted key copies in the working folder.

**Why:**
- GCP now holds the key.
- Cloud Shell's home directory **persists** between sessions, so a decrypted prod key shouldn't be left in it.

The original ADT package (including `.key` and `.p12`) is still in `~/production_ADT/certificates/agentassist.adt.com_2026/`. Decide whether that should stay in Cloud Shell or move to ADT-approved storage.

---

## What happens next (not part of this install)

The certificate goes live only when the prod Ingress in `deployment-prd.yaml` is applied with:

```yaml
ingress.gcp.kubernetes.io/pre-shared-cert: "aa-adt-certificate-prd"
kubernetes.io/ingress.regional-static-ip-name: "adtgcp-cent1-ccs-prd-insight-api-ip"
kubernetes.io/ingress.allow-http: "false"
```

**Confirm it's attached once the Ingress is applied:**

```bash
gcloud compute target-https-proxies list --project $PRD \
  --format="table(name,sslCertificates.basename())"
# expect: k8s2-ts-...  ['aa-adt-certificate-prd']
```

**Live test from the prod bastion** (the load balancer IP is internal):

```bash
openssl s_client -connect 100.73.12.58:443 -servername agentassist.adt.com </dev/null 2>/dev/null \
  | openssl x509 -noout -fingerprint -sha256 -enddate
# fingerprint must be F4:59:86:6D:...:FE:06:F7
```

---

## Renewal — before 7 Jan 2027

⚠️ About **38 days of validity remained at install**, and they include the year-end holidays.

1. Request the renewed certificate from ADT now. If possible, ask for SANs `agentassist.adt.com` and `*.agentassist.adt.com`.
2. Run the same checks (`verify-cert.sh`, Step 1) on the new files.
3. Create a **new** resource, e.g. `aa-adt-certificate-prd-2027`. Resources can't be changed after creation, so never reuse the name.
4. Update the Ingress annotation to `"aa-adt-certificate-prd-2027,aa-adt-certificate-prd"` (the new cert first), apply, and run the live test.
5. Remove the old name from the annotation, apply, then delete the old cert:
   ```bash
   gcloud compute ssl-certificates delete aa-adt-certificate-prd --region=us-central1 --project=$PRD
   ```

This swap causes no downtime. Do the same in TST for `aa-adt-certificate-tst`, which expires on the same date.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `No such file or directory` | Shell is in the wrong folder | Use the `D=$HOME/prd-cert` full-path form |
| `unexpected data before 1PEM block` | Bag Attributes / extra text in the PEM | Rebuild with `verify-cert.sh` (it strips the text) |
| `SSL certificate and key do not match` | Chain isn't leaf-first, or wrong key | Rerun the Step 1 key check |
| `The SSL key could not be parsed` | Encrypted key | `openssl pkey -in <key> -out tls.key` (prompts for the passphrase) |
| `already exists` | Name taken | Choose a new name. Never delete a cert that's in use. |
| `Required 'compute.sslCertificates.create' permission` | IAM | Needs Compute Load Balancer Admin (or equivalent) on the prod project |
