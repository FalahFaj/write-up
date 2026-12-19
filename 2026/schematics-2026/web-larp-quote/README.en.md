# Larp Quote

| Field | Details |
| :--- | :--- |
| **Event** | SCHEMATICS 2026 (Final) |
| **Category** | Web Exploitation |
| **Vulnerability** | Stored XSS, Sanitizer Bypass, Mutation XSS (mXSS) |
| **Tools** | Browser DevTools, Burp Suite |

## Overview
The app lets users create quotes that can be reported to an admin, who then opens the reported quote. The sanitizer is incomplete because it still allows backticks and `$`, so an XSS payload can be smuggled in to extract the flag from the internal `/flag/legacy?f=` endpoint.

## Reconnaissance & Analysis
Open the site and inspect its features:

![Landing page](./assets/01.png)

We can create a quote, and its ID can be reported to the admin, who then opens the reported ID:

![Quote and report feature](./assets/02.png)

The scheme clearly points to XSS, but with restrictions. Inspect the source code:

![Sanitizer restrictions](./assets/03.png)

The characters `& < > " '` are encoded, but the list is incomplete: backticks and `$` still slip through. Also inspect the internal part:

![Internal section](./assets/04.png)

The flag lives at `/flag/legacy?f=` and is compared against the input. That endpoint is internal, so stored XSS is required to extract it. Since the payload cannot use encoded characters, the flag has to be collected character by character.

## Vulnerability Root Cause

1. **Incomplete sanitizer**: only some dangerous characters are encoded, so backticks and `${...}` (template literal interpolation) still execute in the browser.
2. **Stored XSS with admin access**: user-created quotes render in the admin context, which has access to the internal endpoint, so the XSS runs with admin privileges.
3. **Flag endpoint that compares input**: `/flag/legacy?f=` compares a prefix, enabling an oracle-style character-by-character flag guess.

## Exploitation

After trying several payloads, the working one used a newline and leveraged backticks and `$` to build code without the forbidden characters. The payload executes in the admin context and the comparison result is sent back, iterating character by character until the whole flag is collected:

![Payload iteration](./assets/05.png)

The final payload is in the solver table of the original write-up:

![Solver table](./assets/06.png)

AI session history: https://chat.deepseek.com/share/ubznfopss8qhudz1yn

## Remediation

- **Use a proven sanitizer**: e.g. DOMPurify with a strict configuration, instead of a manual allowlist/encode approach that misses cases.
- **Context-aware encoding**: escape according to output context (HTML, attributes, JavaScript), and never inject user input into template literals or `<script>` blocks.
- **Strict Content Security Policy**: CSP without `unsafe-inline` and `unsafe-eval` blocks inline payload execution.
- **Separate admin privileges**: the admin bot should open only a separate domain without access to internal endpoints, using `HttpOnly` and `SameSite` cookies.

## Flag

```text
SCH26{makany4_J4n6aN_k3b4ny4kaN_l4Rpin6}
```
