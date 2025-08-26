---

# Static Website Hosting on GCP and AWS

This repository documents the step-by-step process of deploying a **static website** using **Google Cloud Platform (GCP)** and **Amazon Web Services (AWS)**.

---

#  Static Website on GCP

## Task 1 — Project & API Setup

### A) In Cloud Shell (recommended)

Run the following commands (replace `YOUR_PROJECT_ID` with your project ID):

```bash
gcloud config set project YOUR_PROJECT_ID  

gcloud services enable \
  storage.googleapis.com \
  compute.googleapis.com \
  certificatemanager.googleapis.com
```

---

## Task 2 — Create the Storage Bucket for Your Website

```bash
gsutil mb -p static-website-469715 -c STANDARD -l US -b on gs://sitebucket469715/
```

**Explanation:**

* `-p static-website-469715` → your project ID
* `-c STANDARD` → storage class (Standard)
* `-l US` → location
* `-b on` → uniform bucket-level access enabled
* `gs://sitebucket469715/` → bucket name

Upload the website files:

```bash
gsutil cp index.html 404.html gs://sitebucket469715/
```

Configure the bucket as a website:

```bash
gsutil web set -m index.html -e 404.html gs://sitebucket469715/
```

Your files are now hosted in the storage bucket.

---

## Task 4 — Make Bucket Objects Public

### A) Add Public Read Policy

```bash
gsutil iam ch allUsers:objectViewer gs://sitebucket469715
```

### B) Public Access URL

Your website files are now accessible at:

```
https://storage.googleapis.com/sitebucket469715/index.html  
https://storage.googleapis.com/sitebucket469715/404.html  
```

---

## Task 5 — Configure Load Balancer + CDN with Custom Domain

### A) Create a Backend Bucket

```bash
gcloud compute backend-buckets create site-backend \
    --gcs-bucket-name=sitebucket469715 \
    --enable-cdn
```

### B) Create a URL Map

```bash
gcloud compute url-maps create site-url-map \
    --default-backend-bucket=site-backend
```

### C) Create an SSL Certificate (for `soumya.online`)

```bash
gcloud compute ssl-certificates create site-ssl-cert \
    --domains=<your_domain_name>
```

### D) Create a Target HTTPS Proxy

```bash
gcloud compute target-https-proxies create site-https-proxy \
    --url-map=site-url-map \
    --ssl-certificates=site-ssl-cert
```

### E) Create a Forwarding Rule (Port 443, HTTPS)

```bash
gcloud compute forwarding-rules create site-https-rule \
    --global \
    --target-https-proxy=site-https-proxy \
    --ports=443
```

Retrieve the Load Balancer IP:

```bash
gcloud compute forwarding-rules describe site-https-rule \
    --global \
    --format="value(IPAddress)"
```

Example output:

```
34.128.164.232
```

---

## Task 6 — Point Domain to Load Balancer

### A) Configure DNS Records

Log in to your domain registrar (e.g., Google Domains, Namecheap, GoDaddy) and add the following:

| Type | Name / Host | Value (IP Address) | TTL             |
| ---- | ----------- | ------------------ | ---             |
| A    | @ (root)    | 34.128.164.232  (give your own ip)   | 300 |

Optional: For `www.soumya.online`, add:

| Type  | Name / Host | Value         | TTL                  |
| ----- | ----------- | ------------- | ---                  |
| CNAME | www         | soumya.online (give your own domain) | 300 |

---

### B) Verify DNS Propagation

After \~5–10 minutes, verify:

```bash
dig +short soumya.online
```

Or use [DNS Checker](https://dnschecker.org).
It should return your Load Balancer IP (`34.128.164.232`).

---

### C) Wait for SSL Certificate Activation

Check the certificate status:

```bash
gcloud compute ssl-certificates describe site-ssl-cert \
    --format="value(managed.status)"
```

Status flow:

* `PROVISIONING` → once DNS is configured → `ACTIVE`

---
When it is `Active` you will be able to access your website


## AWS part will be soon uploaded
