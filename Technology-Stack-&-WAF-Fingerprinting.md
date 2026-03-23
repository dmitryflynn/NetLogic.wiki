# 🚀 Technology Stack & WAF Fingerprinting

NetLogic's stack fingerprinting engine identifies CMS, frameworks, cloud providers, and active security firewalls.

---

## 1. 📂 CMS Detection (`stack_fingerprint.py`)

NetLogic identifies popular Content Management Systems and reveals version information when possible.
```bash
# Fingerprint CMS and tech stack
python3 netlogic.py target.com --stack
```

**Key Features:**
- CMS Detection: WordPress, Drupal, Joomla, Shopify, Wix, Squarespace, and more
- Version Extraction: Detects WordPress login endpoints and REST API versions
- Deep Probing: Checks for `/xmlrpc.php`, `/wp-json/`, and `/cms/` directories

---

## 2. 🏗️ Framework Fingerprinting

Identify the frontend and backend frameworks powering the target application.
```bash
# Identify application frameworks
python3 netlogic.py target.com --stack
```

**Key Features:**
- Frontend: React, Vue, Angular, Next.js, Nuxt
- Backend: Laravel, Django, Rails, Flask, Spring
- Runtime Info: Detects Node.js, PHP, Python, and Ruby versions

---

## 3. 🛡️ WAF & Firewall Detection

Identify active security measures and Web Application Firewalls protecting the target.
```bash
# Detect WAF and active security firewalls
python3 netlogic.py target.com --stack
```

**Key Features:**
- WAF Providers: Cloudflare, AWS WAF, Imperva, Akamai, Sucuri, ModSecurity
- Detection Methods: HTTP headers, custom cookies (e.g., `cf_clearance`), and active payload probing
- Bypass Notes: Provides high-level guidance for each detected product

---

## 4. ☁️ Cloud & CDN Identification

Reveal the underlying infrastructure and content delivery networks.
```bash
# Identify cloud provider and CDNs
python3 netlogic.py target.com --stack --osint
```

**Key Features:**
- Providers: AWS, Microsoft Azure, Google Cloud (GCP)
- CDNs: Fastly, Akamai, Vercel, Netlify, CloudFront
- ASN Lookup: Extracts organization and ASN details via `ipinfo.io`

---

> 💡 Combine with `--full` or `--report html` for a deep, visual tech stack overview.