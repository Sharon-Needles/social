# CLAUDE.md — social.sh

Social engineering surface hunter — identifies email security flaws, clickjacking, open redirects, OAuth misconfigurations, and other SE attack vectors.

## What It Does

10-phase scanner focused on social engineering attack surfaces rather than technical vulns:
1. Surface mapping (contact pages, OAuth, password reset flows)
2. Email security (SPF/DKIM/DMARC spoofing potential)
3. Clickjacking (frame-busting bypass)
4. Open redirects
5. Content spoofing (reflected content)
6. Reverse tabnabbing (window.open abuse)
7. CSRF (state-change attacks)
8. OAuth misconfiguration (redirect URI validation, scope leakage)
9. Subdomain takeover (dangling CNAMEs)
10. Security headers (missing HSTS, SRI, CSP)

Output is VRT-categorized and ready for Bugcrowd/H1 submission.

## When to Use

- Before hunt.sh to identify SE surfaces
- When target involves user interaction (auth, password reset, phishing vectors)
- To audit OAuth flows for misconfiguration
- To find missing security headers

## Common Commands

```bash
# Full audit
social --target "Target" --domains scope.txt --platform bugcrowd

# Resume
social --resume ./hunts/Target_SE_20260423_120000

# Single domain
social --target "Test" -d example.com --platform hackerone
```

## Output

- `manifest.json` — phase status
- `findings.txt` — all discoveries
- `[SUBMIT:Px].txt` — severity-categorized findings
- `report.md` — Bugcrowd/H1 ready

See README.md for full phase descriptions.

---

Part of Sharon-Needles OSINT toolkit. MIT License.
