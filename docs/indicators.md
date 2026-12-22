# Phishing Indicators and Why They Matter

This document lists every indicator Sentinel checks for, in plain language, with the reasoning behind each one. It matches the categories in the project guidance (Step 2: sender, links, content, other signs) plus attachments.

## Sender Indicators

### Display name vs. actual address mismatch
**What it is:** The sender's display name suggests a trusted brand (e.g. "PayPal Support"), but the real email address uses a different domain.
**Why it matters:** Most email clients show the display name prominently and hide the real address unless you tap or hover. Attackers exploit this by setting any display name they like, regardless of which address actually sent the message.

### Look-alike domain
**What it is:** The sender's domain closely resembles a well-known domain, using character substitutions (`paypa1.com` for `paypal.com`), an extra word (`paypal-support.com`), or the real brand name stuffed into a subdomain of an unrelated domain (`paypal.com.verify-login.ru`).
**Why it matters:** A domain that *looks* right at a glance is often enough to stop someone from checking further. These substitutions are specifically designed to survive a quick visual scan.

### Reply-To mismatch
**What it is:** The Reply-To header points to a different domain than the From address.
**Why it matters:** Legitimate organizations very rarely redirect replies to an unrelated domain. This is a common technique when an attacker spoofs the visible "From" address but still needs replies to land in an account they control.

### Brand claim from a free email service
**What it is:** The message claims to be from a company, but was sent from a free consumer email provider (Gmail, Yahoo, Outlook.com, etc.).
**Why it matters:** Real organizations send official communication from their own company domain, not from a free personal email account.

## Link Indicators

### Link text vs. real destination mismatch
**What it is:** The visible link text shows one website (e.g. "www.paypal.com/login"), but the link actually points somewhere else entirely.
**Why it matters:** This is one of the oldest and most effective phishing techniques — the visible text is what a person reads, but the href is what the browser actually follows.

### IP-address link
**What it is:** The link points to a raw numeric IP address (e.g. `http://192.0.2.44/`) instead of a domain name.
**Why it matters:** Legitimate businesses register and use domain names. A bare IP address is unusual enough in a real email that it's almost always a red flag, often used for throwaway or temporary malicious infrastructure.

### URL shortener
**What it is:** The link uses a known shortening service (bit.ly, tinyurl.com, etc.).
**Why it matters:** Shorteners hide the real destination until after the link is clicked, defeating a quick visual check of where a link actually goes.

### Missing HTTPS
**What it is:** The link uses `http://` instead of `https://`.
**Why it matters:** A page handling a login or payment should always be encrypted in transit. A missing HTTPS doesn't prove malicious intent on its own, but it's inconsistent with how legitimate sensitive-data pages are normally served.

### Unusually long or multi-subdomain hostname
**What it is:** The link's domain has many subdomains or an unusually long hostname.
**Why it matters:** Attackers sometimes bury a real brand name deep inside a long chain of subdomains to make the URL look more legitimate at a glance, while the actual registered domain (the part that matters) is something unrelated.

## Content Indicators

### Urgent or threatening language
**What it is:** Phrases that create time pressure or imply a negative consequence for not acting quickly ("act now," "account will be suspended," "failure to respond").
**Why it matters:** Urgency is a deliberate social-engineering tactic. It's designed to make a reader act before they stop to think carefully or double-check anything.

### Requests for sensitive information
**What it is:** The message asks for a password, one-time code, PIN, card number, or other payment details.
**Why it matters:** Legitimate services do not ask you to send your password or a one-time code by email, and reputable payment processors don't ask you to re-enter full card details through an emailed link.

### Generic greeting
**What it is:** A greeting like "Dear Customer" or "Dear User" instead of your actual name.
**Why it matters:** An organization that genuinely has your account details usually addresses you by name. A generic greeting suggests a message sent to many people at once, which is typical of phishing campaigns but not of personalized account communication.

## Attachment Indicators

### Risky file type
**What it is:** An attachment with an extension commonly used to deliver malware: `.exe`, `.scr`, `.bat`, `.cmd`, `.js`, `.vbs`, `.jar`, `.zip`, `.rar`, or a macro-enabled Office format (`.docm`, `.xlsm`, `.pptm`).
**Why it matters:** These file types can run code the moment they're opened, or hide an executable inside what looks like a harmless document or archive. A legitimate invoice or report is very unlikely to arrive as an executable or macro-enabled file.

## A Note on Combinations

No single indicator above proves an email is phishing, and Sentinel is careful to phrase every warning as "this pattern is risky," never "this email is definitely phishing" (see `docs/limitations.md`). But the more indicators that appear together in one message, the more confident a reader can reasonably be that something is wrong — which is exactly why Sentinel's risk score adds up every triggered indicator rather than relying on any single one.
