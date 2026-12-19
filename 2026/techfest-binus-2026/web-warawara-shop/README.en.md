# Warawara shop

| Field | Details |
| :--- | :--- |
| **Event** | TECHFEST 2026 (Final) |
| **Category** | Web Exploitation |
| **Vulnerability** | Apache HTTP Request Smuggling (CVE-2023-25690) |
| **Tools** | Burp Suite, browser |

## Overview
A web shop with Apache 2.4.55 frontend and a PHP backend. The catalog endpoint accepts arbitrary input, enabling CSRF, and the flag is only filled through `approve_order` in `backend/internal/approve.php`. That Apache version is vulnerable to **CVE-2023-25690** (request smuggling), used to reach the internal endpoint and approve the order.

## Reconnaissance & Analysis
A URL and source ZIP are provided. Open the app, register/login, browse the catalog, and place an order (still pending):

![Shop page](./assets/01.png)

There are 2 parts, frontend and backend. The flag is stored in the environment:

![Frontend and backend structure](./assets/02.png)

Trace how the flag is displayed. The `flag` variable is invoked by `approve_order`:

![Flag called by approve_order](./assets/03.png)

When approved, the flag value is filled in. The problem: the update function only exists in `backend/internal/approve.php`. The description also mentions Apache, so check `httpd.conf`:

![approve.php and httpd.conf](./assets/04.png)

The catalog endpoint accepts arbitrary input: only products 1, 2, 3 exist, but nothing validates it, which opens a CSRF angle:

![Unvalidated catalog endpoint](./assets/05.png)

The organizers hinted at smuggling on the Apache frontend. Its version is 2.4.55, vulnerable to **CVE-2023-25690**:

![Smuggling hint and Apache version](./assets/06.png)

## Vulnerability Root Cause

1. **Request smuggling in Apache**: CVE-2023-25690 lets a request be parsed differently by the Apache frontend and the PHP backend, so smuggled requests reach internal endpoints that should not be publicly reachable.
2. **Internal endpoint without defense in depth**: `approve.php` sits in an `internal` folder and is merely "hidden", without strong authentication/authorization.
3. **Weak catalog input validation**: the catalog parameter accepts arbitrary values usable to craft malicious requests.

## Exploitation

The PoC comes from https://github.com/dhmosfunk/CVE-2023-25690-POC/. The payload was adapted: change the endpoint, point the host at the backend, and since `approve.php` is in the `internal` folder, target `/internal/approve.php?id=<order id>`:

![Crafting the payload](./assets/07.png)

After the request returns `200`, check the order status to see the flag:

![Flag obtained](./assets/08.png)

## Remediation

- **Update Apache**: upgrade to a version patched for CVE-2023-25690.
- **Normalize requests at the edge**: reject ambiguous framing headers (duplicate `Content-Length`, `Transfer-Encoding` plus `Content-Length`).
- **Protect internal endpoints**: do not rely on "hidden folders"; enforce authentication and authorization.
- **Validate catalog parameters**: use an allowlist of product IDs instead of arbitrary input.

## Flag

```text
TECHFEST2026{ootea_osmanthus_oolong_milktea_enak_banget}
```
