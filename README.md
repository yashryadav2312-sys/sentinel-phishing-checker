# Sentinel — Phishing Awareness Checker

A browser-based tool that checks sample emails for common phishing indicators: sender spoofing, look-alike domains, mismatched links, urgent language, requests for sensitive information, and risky attachments. It shows a Low/Medium/High risk score with a plain-language explanation for every warning. Everything runs locally — links and attachments are never opened or fetched, only read as text.

**Live demo:** https://claude.ai/artifact/HR8Y5RigdfdWp9uDCZq8cA

**Author:** Yash, S.E. Electronics & Telecommunication, Shree L. R. Tiwari College of Engineering

> ⚠️ Only paste sample or fake emails — never an email containing real personal data. Sentinel is an educational tool, not a replacement for email security software or your own judgment.

## 1. Purpose of the Project

- Build an educational tool that helps users spot suspicious emails before they click or reply.
- Learn the common warning signs of phishing: suspicious links, sender mismatches, urgent language, and risky attachments.
- Understand *why* a pattern is risky, not just that it is flagged.
- Practice real-world skills: text parsing, rule-based detection, user-friendly warnings, safe testing, and documentation.

## 2. Project Overview

| Field | Value |
|---|---|
| Project name | Sentinel — Phishing Awareness Checker |
| Level | Intermediate |
| Type | Cybersecurity awareness and software development project |
| Main topics | Phishing, email headers, URL analysis, sender verification, social engineering, rule-based detection, warning design, testing |
| Approach | Define phishing indicators, build checks for links/senders/content, display explained warnings, test with safe sample emails, document the limitations |

## 3. Key Features

**Sender checks**
- Display name vs. actual email address mismatch (e.g. "PayPal Support" from a non-PayPal domain)
- Look-alike domain detection using common substitutions (`paypa1.com`, `arnazon.com`) and fake-subdomain tricks (`paypal.com.verify-login.ru`)
- Reply-To address that differs from the sender's domain
- A brand name sent from a free consumer email service (Gmail, Yahoo, etc.)

**Link checks**
- Link text that shows one website but points to another
- Raw IP-address links
- Known URL shorteners (bit.ly, tinyurl.com, etc.)
- Missing HTTPS
- Unusually long or multi-subdomain hostnames

**Content checks**
- Urgent or threatening language ("act now," "account suspended")
- Requests for passwords, one-time codes, or payment details
- Generic greetings ("Dear Customer")

**Attachment checks**
- Risky file types (`.exe`, `.scr`, `.bat`, `.js`, `.zip`, macro-enabled Office documents), each with a specific explanation

**Output**
- A weighted risk score mapped to Low (0–3) / Medium (4–7) / High (8+)
- A plain-language reason for every warning raised
- Parsed fields (sender, Reply-To, subject, attachments, links) shown transparently, so you can see exactly what the tool extracted
- Links are **never opened, fetched, or clicked** — only parsed as text

## 4. Tools and Technologies

- **Language:** JavaScript (vanilla, no frameworks)
- **Interface:** Simple web page (HTML, CSS, JavaScript) — chosen over a Python command-line tool so it is instantly shareable as a live link, with no setup required to try it
- **Parsing:** native regular expressions and the `URL` API for link/domain analysis
- **Sample data:** self-written safe sample emails using `example.com` and fake names only
- **Version control:** Git and GitHub

## 5. Project Structure

```
sentinel-phishing-checker/
├── src/
│   └── index.html            - Full application (self-contained)
├── data/
│   ├── trusted_domains.txt   - Reference list of well-known brand domains
│   └── keywords.txt          - Urgent/suspicious phrases and risky attachment types
├── sample_emails/
│   ├── legitimate_01.txt     - Safe, normal sample email
│   └── phishing_01.txt       - Safe fake phishing sample (example.com / fake domains only)
├── docs/
│   ├── indicators.md         - Every indicator checked, and why it matters
│   ├── test_report.md        - Sample email test results
│   └── limitations.md        - What the checker cannot do
└── README.md                 - This file
```

## 6. Checker Workflow

```mermaid
flowchart TD
    A[Sample email pasted] --> B[Parse sender, links, content, attachments]
    B --> C[Run sender checks]
    B --> D[Run link checks]
    B --> E[Run content and attachment checks]
    C --> F[Calculate weighted risk score]
    D --> F
    E --> F
    F --> G[Display risk level with explained warnings]
    G --> H[Show safe next steps]
```

## How It Works (Summary)

1. **Parse:** the pasted text is split into headers (From, Reply-To, Subject, Attachment) and body; links are extracted from both Markdown-style `[text](url)` and plain URLs.
2. **Sender checks:** the display name is checked against a small list of known brand keywords; the actual domain is compared against a trusted-domain list for look-alikes, fake subdomains, and free-webmail misuse.
3. **Link checks:** each link's visible text is compared to its real destination; the destination is checked for IP addresses, shorteners, missing HTTPS, and unusually complex hostnames.
4. **Content and attachment checks:** the subject and body are scanned for urgency phrases, sensitive-information requests, and generic greetings; attachment names are checked against a risky-extension list.
5. **Scoring:** every triggered indicator adds a weight (1–3) to a running total; the total maps to Low (0–3), Medium (4–7), or High (8+).
6. **Display:** every triggered indicator is shown with a plain-language reason, never just a pass/fail flag.

## Running Locally

No build step or server required.

```bash
git clone https://github.com/yashryadav2312-sys/sentinel-phishing-checker.git
cd sentinel-phishing-checker
# open src/index.html directly in a browser
```

## 11. Expected Outcome

- A working tool that checks sample emails for suspicious links, sender issues, and phishing indicators.
- A risk level with clear warnings that explain why each pattern is risky.
- Test results from safe legitimate and phishing-style sample emails (see `docs/test_report.md`).
- A limitations document that honestly explains what the checker cannot do.
- A GitHub-ready project with a clear README and documentation.

## 12. Skills Learned

- Recognizing common phishing and social engineering signs
- Parsing structured text and analyzing URLs with JavaScript
- Building rule-based detection and risk scoring
- Writing clear, educational warning messages
- Testing safely with fake sample data
- Explaining the limits of a security tool
- Technical documentation

## References

- OWASP Phishing guidance: https://owasp.org/www-community/attacks/Phishing
- Anti-Phishing Working Group: https://apwg.org/
- CISA phishing guidance: https://www.cisa.gov/topics/cyber-threats-and-advisories/phishing
