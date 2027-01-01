<p align="center">
  <a href="https://ag.tavardt.com/uk/">
    <img src="https://ag.tavardt.com/assets/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# HTTP Security Headers & NCSC & UK GDPR Art. 32 Auditor

[![CI](https://github.com/TAVARDT-UK/security-headers-ncsc-auditor/actions/workflows/ci.yml/badge.svg)](https://github.com/TAVARDT-UK/security-headers-ncsc-auditor/actions/workflows/ci.yml)
[![TAVARDT Web Diagnostics](https://img.shields.io/badge/TAVARDT-Web%20Diagnostics-1e00ff.svg)](https://tools.tavardt.com/uk/security-headers-check/)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

NCSC Cyber Essentials / Web Check guidance and UK GDPR Article 32 technical security controls for UK web platforms

***

## 1. Technical & Regulatory Scope

* **Strict-Transport-Security (HSTS)** (`max-age >= 31536000s`)
* **Content-Security-Policy (CSP)**
* **Clickjacking Defence (X-Frame-Options / frame-ancestors)**
* **X-Content-Type-Options (nosniff)**
* **Referrer-Policy**
* **Permissions-Policy**
* **Server Banner Minimisation (Server / X-Powered-By)**

***

## 2. Quick Start (Zero-Dependency CLI)

```bash
python scanner.py https://your-site.co.uk
python scanner.py https://your-site.co.uk --markdown --strict
```

```text
==============================================================
  TAVARDT: HTTP Security & NCSC & UK GDPR Art. 32 Auditor
==============================================================
  Target: https://your-site.co.uk
  Score:  [####################] 100/100 (Grade A+)
  Status: COMPLIANT (>= 80)
==============================================================
```

***

## 3. GitHub Actions Automation (CI/CD)

```yaml
name: HTTP Security Audit
on: [push, pull_request]

jobs:
  http-security:
    runs-on: ubuntu-latest
    steps:
      - uses: TAVARDT-UK/security-headers-ncsc-auditor@v1
        with:
          target: https://your-site.co.uk
          strict: "true"
          format: "markdown"
```

***

## 4. Automated Tests

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

***

## 5. Frequently Asked Questions (Legal & Technical FAQ)

### 1. How do HTTP headers support UK GDPR Article 32 and NCSC guidance?

Article 32 requires appropriate technical measures to ensure ongoing confidentiality and integrity. NCSC guidance recommends strong TLS/HSTS, CSP against script injection, and anti-sniffing protections.

### 2. Why is `max-age >= 31536000` checked for HSTS?

NCSC Web Check and industry best practice recommend a 1-year (`31536000` seconds) HSTS policy so browsers consistently refuse unencrypted HTTP connections.

### 3. Why are `Server` and `X-Powered-By` banners checked?

Suppressing detailed version numbers reduces passive vulnerability enumeration by automated scanners.

### 4. Is `CSP frame-ancestors` accepted instead of `X-Frame-Options`?

Yes. Both `X-Frame-Options` and `CSP frame-ancestors` satisfy the clickjacking defence check.

### 5. How can UK engineering teams enforce these checks in Pull Requests?

Add this GitHub Action with `strict: "true"` to post a Markdown scorecard and block deployments scoring under 80/100.

***

## Useful Links

* **Free Web Analyser:** https://tools.tavardt.com/uk/security-headers-check/
* **Corporate Portal:** https://your-site.co.uk
* **Technical Contact:** https://ag.tavardt.com/uk/contact/

***

## Licence

Distributed under the MIT Licence. See [LICENSE](LICENSE).

© 2027 TAVARDT. All rights reserved.
