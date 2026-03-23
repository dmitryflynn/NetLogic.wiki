# 🛡️ Scanner Modules (SSL, DNS, OSINT)

NetLogic's strength comes from its deep specialized audit engines that go beyond basic port discovery.

---

## 1. 🛡️ SSL/TLS Analysis (`tls_analyzer.py`)

NetLogic's SSL engine performs a deep handshake analysis to find protocol weaknesses and vulnerabilities.
```bash
# Deep scan for SSL/TLS weaknesses
python3 netlogic.py target.com --tls
```

**Key Features:**
- Protocol probing for TLSv1.0, 1.1, 1.2, and 1.3
- Weak cipher suite detection (RC4, DES, 3DES, NULL, EXPORT)
- Specific vulnerability checks: POODLE, BEAST, CRIME, DROWN
- Certificate analysis: Expiry, self-signed, hostname mismatch, SAN coverage
- Automated Letter Grading: A through F security score

---

## 2. 🌐 DNS & Email Security (`dns_security.py`)

Analyzes DNS health and calculates an "Email Spoofability Score" based on anti-spoofing postures.
```bash
# Full DNS and email security assessment
python3 netlogic.py target.com --dns
```

**Key Features:**
- SPF Audit: Presence, mechanism strength, and DNS lookup limit check
- DKIM Check: Probes 25+ common selectors for public key exposure
- DMARC Policy: Enforcement level audit (none/quarantine/reject)
- DNSSEC/CAA Verification: Certificate Authority and security record checks
- Zone Transfer (AXFR): Automated attempt against all nameservers

---

## 3. 🕵️ Passive OSINT (`osint.py`)

Enumerates subdomains and fingerprints the technology stack without ever touching the target directly.
```bash
# Passive reconnaissance via OSINT
python3 netlogic.py target.com --osint --stack
```

**Key Features:**
- Subdomain Discovery: Aggregates from Certificate Transparency (crt.sh)
- Technology Stack Fingerprint: Identifies CMS (WordPress, Drupal), Frameworks (React, Next.js), and Cloud providers
- WAF Detection: Detects Cloudflare, AWS WAF, Imperva, Akamai, and others
- No-Contact Recon: Uses public APIs — zero log footprint on the target

---

## 4. 🚀 Subdomain Takeover (`takeover.py`)

Monitors for "dangling" DNS records that could lead to full domain hijacking.
```bash
# Check for takeovers on all discovered subdomains
python3 netlogic.py target.com --takeover
```

**Key Features:**
- 25+ Providers Supported: GitHub Pages, Heroku, S3, Azure, Netlify, and more
- CNAME Chain Analysis: Follows full delegation chains via Cloudflare DoH
- Confidence Scoring: Flags HIGH (CNAME + Body match) vs. MEDIUM (CNAME only) confidence takeovers

---

> 💡 Each module is designed to run independently or as part of the `--full` scan suite.