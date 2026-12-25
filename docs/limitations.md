# Limitations

Sentinel is a learning project. It helps you recognize common phishing patterns, but it is **not** a replacement for email security software, spam filtering, or your own judgment. Read this honestly before relying on it for anything real.

## What Sentinel Cannot Do

- **It may miss new or well-written phishing emails.** Sentinel only checks for known, pattern-based indicators (listed in `docs/indicators.md`). A skilled attacker who avoids urgent language, uses a domain not on the look-alike list, and writes a personalized greeting can produce an email with zero detected indicators. A Low risk score means "no known patterns were found," not "this email is safe."

- **Legitimate emails can sometimes be flagged (false positives).** A real company that happens to use urgency in a time-sensitive notice (e.g. "your flight check-in closes in 2 hours"), or a legitimate link through a URL shortener, will still trigger a warning. Every warning should be read as "this pattern is sometimes associated with phishing," not "this is definitely phishing."

- **It cannot check if a website is actually malicious.** Sentinel only compares link text to the link's destination and checks the destination's format (IP address, shortener, domain shape). It does not visit the link, check it against a real-time threat intelligence feed, or know whether the destination currently hosts malware or a credential-harvesting page.

- **It cannot see full email authentication results (SPF/DKIM/DMARC) unless they are explicitly provided.** Real email security relies heavily on these technical authentication checks, which live in raw email headers that Sentinel's simplified header format does not capture. A full `.eml` file's authentication results would need to be parsed separately and are not currently supported.

- **Its rules need regular updates, because attackers change their methods.** The brand-keyword list, trusted-domain list, urgent-phrase list, and risky-attachment list are all small, fixed, illustrative sets (see `data/trusted_domains.txt` and `data/keywords.txt`). A phishing campaign using a brand, phrase, or file type not on these lists will not be caught by the matching check.

- **It is a learning aid, not a replacement for email security software or human judgment.** Production email security relies on much larger, continuously updated threat intelligence, machine learning models trained on huge datasets, and authentication protocols Sentinel does not implement.

## Scope Limitations

- The email format Sentinel parses is a simplified plain-text header format (`From:`, `Reply-To:`, `Subject:`, `Attachment:`, then a blank line, then the body). It does not parse real `.eml` files, MIME multipart messages, or HTML email bodies.
- Links are only recognized in two forms: Markdown-style `[text](url)` and bare `http(s)://` URLs. A real HTML email's `<a href="...">text</a>` tags are not parsed directly; they would need to be converted to one of these two forms first.
- The look-alike domain check only compares against the domains in `data/trusted_domains.txt` (about 28 entries) — it cannot catch impersonation of a brand or organization not on that list.
- The urgent-language, sensitive-request, and generic-greeting checks are exact (case-insensitive) phrase matches. A rephrased version of a listed phrase (e.g. "respond right away" instead of "act now") will not be caught.
- Risky-attachment detection relies entirely on the file extension given in the `Attachment:` header; it cannot inspect actual file contents (which it never receives, by design — see Safety below).

## Why These Limitations Are Disclosed

Per the project guidance: say "possible phishing indicators found," never "this email is definitely phishing." Sentinel's warnings are phrased this way throughout the interface, and this document exists so anyone relying on the tool understands exactly where that caution comes from.

## Safety Design (Not a Limitation, But Worth Restating Here)

Sentinel never opens, fetches, downloads, or clicks any link or attachment it analyzes — it only ever reads the pasted text as a string. This is a deliberate, absolute rule, not a toggle, and it is the reason several checks (like real-time URL reputation) are out of scope rather than optional features that were simply not built yet.

## Possible Future Improvements

- Support for parsing real `.eml` files, including MIME structure and HTML bodies
- A larger, maintained brand/trusted-domain list, ideally sourced from a public dataset
- Fuzzy/similarity-based phrase matching instead of exact phrase matches, to catch reworded urgent or sensitive-request language
- Optional parsing of SPF/DKIM/DMARC results from raw headers, when provided
- A "report this email" safe-next-steps panel, as suggested in the project guidance's Step 9
