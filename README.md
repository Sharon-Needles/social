# social.sh — 10-Phase Social Engineering Surface Hunter

**Identifies social engineering attack surfaces for bug bounty reporting. Audits email security, clickjacking vectors, open redirects, OAuth misconfigurations, and subdomain takeover opportunities.**

---

## Features

### 10-Phase Pipeline
1. **Surface Mapping** — Discover entry points (contact pages, auth forms, OAuth flows)
2. **Email Security** — SPF/DKIM/DMARC checks, MX tampering, domain spoofing potential
3. **Clickjacking** — Frame-busting bypass, sensitive form framing
4. **Open Redirect** — Parameter mutation, URL encoding tricks
5. **Content Spoofing** — Reflected content, CORS on unauth endpoints
6. **Reverse Tabnabbing** — `opener` / `window.open()` navigation abuse
7. **CSRF** — Cross-site request forgery on state-changing actions
8. **OAuth Misconfiguration** — Redirect URI validation, code reuse, scope leakage
9. **Subdomain Takeover** — Dangling CNAMEs, unclaimed registrars
10. **Header/Cookie Audit** — Missing HSTS, SRI, CSP; insecure cookie flags

### Quality
- **VRT-aware** — Findings tagged for Bugcrowd/H1 submission
- **Program-specific rules** — Excludes known-rejected patterns
- **Resume support** — Continue from any phase
- **Phase 1 feeds all others** — Surface mapping output drives deeper scans

---

## Requirements

### Required Tools
```bash
sudo pacman -S curl jq nmap whois
```

### Recommended
```bash
gau linkfinder cariddi secretfinder
```

### Optional API Keys
```bash
export GITHUB_TOKEN="your_token"        # Code search for email leaks
export URLSCAN_API_KEY="your_key"       # Domain tech fingerprint
```

---

## Installation

```bash
git clone https://github.com/Sharon-Needles/social
cd social

sudo ln -s "$(pwd)/social.sh" /usr/local/bin/social
```

---

## Quick Start

### Interactive Mode
```bash
social
```

### CLI Mode
```bash
social --target "Company" --domains scope.txt --platform bugcrowd
```

### Resume
```bash
social --resume ./hunts/Company_SE_20260423_120000
```

---

## Usage

```
Usage: social.sh [OPTIONS]

Options:
  --target NAME           Target name
  --domains FILE          Domains file
  --platform PLATFORM     bugcrowd | hackerone
  --out DIR               Output directory
  --resume PATH           Resume hunt
  -h, --help              Show help
```

### Examples

**Full scope audit:**
```bash
social --target "Acme Inc" --domains scope.txt --platform bugcrowd
```

**Single domain (quick test):**
```bash
social --target "Test" -d example.com --platform hackerone
```

**Resume after interruption:**
```bash
social --resume ./hunts/Acme_SE_20260423_120000
```

---

## Output Structure

```
Acme_Inc_SE_20260423_*/
├── README.txt
├── manifest.json
├── phase_1_surfaces.txt       # Entry points found
├── phase_2_email_security.txt # SPF/DKIM/DMARC results
├── phase_3_clickjacking.txt   # Frameable pages
├── phase_4_open_redirect.txt  # Redirect parameters
├── phase_5_content_spoof.txt  # Content reflection
├── phase_6_tabnabbing.txt     # Window.open abuse
├── phase_7_csrf.txt           # CSRF-able actions
├── phase_8_oauth.txt          # OAuth issues
├── phase_9_takeover.txt       # Dangling CNAMEs
├── phase_10_headers.txt       # Security header gaps
├── findings.txt               # All findings
├── [SUBMIT:Px].txt           # Ready-to-submit
└── report.md                  # Markdown report
```

---

## Tested On

- BlackArch Linux
- Bash 5.x
- curl, jq, nmap, whois

---

## License

MIT

---

## Disclaimer

Use responsibly with explicit written permission only.
