# Testing Report

## Scope

This report covers functional testing of Sentinel's parsing, detection rules and scoring, using the sample test case table from the project guidance plus additional isolated cases. The detection logic went through one round of correction during testing — see "Revision History" at the end.

## Test Environment

| Item | Detail |
|---|---|
| Application | Sentinel (single-page HTML/CSS/JS) |
| Method | Manual testing in browser, plus hand-verification of the parsing and scoring logic line by line |
| Browsers tested | Chrome (desktop and mobile), [add any others you tested] |
| Primary samples | `sample_emails/legitimate_01.txt`, `sample_emails/phishing_01.txt`, plus isolated snippets below |

## Sample Test Case Table

### TC_PHISH_01

| Field | Detail |
|---|---|
| Scenario | Run a normal, legitimate sample email (`sample_emails/legitimate_01.txt`) |
| Expected | Low risk with no or very few warnings |
| Result | **Pass** — 0 findings, risk score 0, Low Risk. Sender, Reply-To, and link all match with no indicators triggered. |

### TC_PHISH_02

| Field | Detail |
|---|---|
| Scenario | Display name shows a brand but the address uses another domain. Isolated test: `From: Netflix Support <support@updates-mailer247.net>`, no Reply-To, no links, neutral body |
| Expected | Sender mismatch warning with explanation |
| Result | **Pass** — "Sender display name does not match the address" fires (weight 3). No other indicator is triggered, confirming this check works in isolation. |

### TC_PHISH_03

| Field | Detail |
|---|---|
| Scenario | Link text shows one website but the real URL is different. Isolated test: clean sender, body contains `[www.examplebank.com/login](https://totally-different-site.net/phish)` |
| Expected | Link mismatch warning |
| Result | **Pass** — "Link text does not match where it actually goes" fires (weight 3). This check was corrected during testing; see Revision History. |

### TC_PHISH_04

| Field | Detail |
|---|---|
| Scenario | Email contains a look-alike domain. Isolated test: `From: Account Team <no-reply@arnaz0n.com>` (character substitutions resolve to "amazon.com") |
| Expected | Look-alike domain warning |
| Result | **Pass** — "Sender domain looks like a known brand, but isn't" fires (weight 3), correctly resolving `arnaz0n.com` to `amazon.com` via the `rn`→m and `0`→o substitutions. |

### TC_PHISH_05

| Field | Detail |
|---|---|
| Scenario | Email uses urgent language and asks for a password. Isolated test: clean sender, body: "URGENT: Please confirm your password immediately to avoid account suspended." |
| Expected | Content warnings and Medium or High risk |
| Result | **Pass** — both "Urgent or threatening language" (weight 2) and "Requests a password, OTP, or payment details" (weight 3) fire. Total score 5 → **Medium** risk, within the expected range. |

### TC_PHISH_06

| Field | Detail |
|---|---|
| Scenario | Email has a risky attachment name (`report.exe`). Isolated test: clean sender and body, `Attachment: report.exe` |
| Expected | Attachment warning |
| Result | **Pass** — "Risky attachment type: report.exe" fires (weight 3), with the specific explanation for `.exe` files. |

### TC_PHISH_07

| Field | Detail |
|---|---|
| Scenario | Email with many combined indicators (`sample_emails/phishing_01.txt`) |
| Expected | High risk with a clear list of reasons |
| Result | **Pass** — 10 findings fire: sender mismatch, look-alike domain, Reply-To mismatch, link-text mismatch, IP-address link, missing HTTPS, urgent language, sensitive-information request, generic greeting, and risky attachment. Total score 24 → **High** risk, with every warning shown alongside its own plain-language explanation. |

### TC_PHISH_08

| Field | Detail |
|---|---|
| Scenario | Empty or badly formatted email file |
| Expected | Clear message; no crash |
| Result | **Pass** — an empty textarea shows "No email analyzed" without calling the parser at all. Pasting unstructured text with no headers (e.g. a single line with no colon) is parsed without error, producing zero findings rather than throwing an exception. |

### TC_PHISH_09

| Field | Detail |
|---|---|
| Scenario | Check that the tool never opens links or attachments |
| Expected | Links are only analyzed as text |
| Result | **Pass** — confirmed by code review: there is no `fetch`, `XMLHttpRequest`, or `<a href>` anywhere in the script. Detected links are rendered as plain `<span>` text, not clickable anchors, so a link cannot be accidentally opened even by clicking on the result itself. |

## Summary

| Result | Count |
|---|---|
| Pass | 9 |
| Fail | 0 |

## Revision History

This detection logic went through one correction during testing, found by hand-verifying the sample test cases against the code rather than assuming it was correct:

1. **False positive:** the look-alike domain check used a plain substring search (`domain.indexOf(base)`), which meant `example.com` was incorrectly flagged as resembling `x.com`, since "example" happens to contain the letter "x" and the check had no concept of word boundaries.
2. **Missed/incorrect detection:** the link-text-domain-extraction regex only matched a single `word.word` segment, so a multi-label domain like `www.paypal.com` was truncated to `www.paypal`, which could cause both false positives on links where the text and destination actually matched, and in one case, an inability to correctly compare the full domain in the sample phishing email.

Both were fixed by: (a) requiring look-alike substring matches to be at least 4 characters and anchored to the start of the domain or set apart by a clear separator, rather than any bare substring match anywhere in the domain, and (b) changing the domain-extraction regex to capture a full multi-label hostname instead of stopping at the first dot.

This history is kept here deliberately, per the project guidance's own emphasis on testing and honest documentation — the value of the sample test case table is in catching exactly this kind of bug before relying on the tool.

## Known Limitations Surfaced During Testing

- The brand-keyword list in `BRAND_KEYWORDS` is small (14 entries); a phishing email impersonating a brand not on this list will not trigger the sender-mismatch or look-alike checks, even though its link or content indicators may still be caught.
- The look-alike domain check requires the brand name to be at least 4 characters to avoid false positives like the `x.com`/`example.com` case above; this means very short brand names (if any were added later) would need a different detection approach.
- See `docs/limitations.md` for the complete list.

## How to Reproduce These Tests

1. Open the live app or `src/index.html` locally.
2. For TC_PHISH_01, click **Load legitimate sample** then **Analyze email**.
3. For TC_PHISH_07, click **Load phishing sample** then **Analyze email**.
4. For TC_PHISH_02 through 06, clear the textarea and paste the isolated snippet described in that row, then **Analyze email**.
5. For TC_PHISH_08, test both an empty textarea and a single line of unstructured text.
6. Compare the risk badge, score, and warning list against the expected result in each row.

## Next Steps for Testing

- Add automated unit tests for `parseEmail()`, `analyze()`, `subChars()`/`normalizeDomain()`, and the link-extraction regexes if the project is extended.
- Expand the brand-keyword and trusted-domain lists and retest for new false positives, since every addition changes which substrings can collide.
- Cross-browser test on Firefox and Safari.
