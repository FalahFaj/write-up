# Rentaka

| Field | Details |
| :--- | :--- |
| **Event** | GEMASTIK XIX (2026) |
| **Category** | Web Exploitation |
| **Vulnerability** | Path Normalization Bypass, Sensitive Backup Exposure, HTTP Request Smuggling, Go SSTI |
| **Tools** | Burp Suite, Python, socket, curl |

## Overview
Rentaka is a Go web service with a public echo endpoint and a privileged internal render endpoint that the reverse proxy is supposed to keep out of reach. The proxy filters the raw path and normalizes only `Content-Length`, while the backend trusts an `X-Internal-Token` header and hex-decodes a template parameter before rendering it. Chaining a path-encoding bypass, a leaked source backup, request smuggling and Go template injection allowed reading `/flag.txt` from the server.

## Reconnaissance & Analysis

The challenge provided a short description and a URL:

![Challenge description](./assets/01-challenge-description.png)

The landing page exposes several routes plus an echo feature that simply reflects whatever is submitted:

![Portal landing page](./assets/02-portal-landing.png)

Common payloads against the echo field had no effect. The page footer, however, contained a hint: some routes are proxied and filtered, the backend is not publicly accessible, and deployment artifacts sometimes remain under `/backup/`.

![Backup hint](./assets/03-backup-hint.png)

Requesting `/internal/render` directly was blocked by the proxy:

![Proxy blocked](./assets/04-proxy-blocked.png)

Encoding the first character of the path segment (`i` -> `%69`) changed the outcome:

```http
GET /%69nternal/render HTTP/1.1
```

The error changed from a proxy block to `invalid token`, which means the normalized request reached the backend and the path filter had been bypassed.

![URL encoding bypass](./assets/05-url-encoding-bypass.png)

Since the correct internal token was still unknown, the next step was the hinted backup directory. Fuzzing `/backup/` with Burp Intruder returned `main.go.bak`:

![Backup fuzzing](./assets/06-backup-fuzzing.png)

The backup disclosed both the `internal_token` value and the `handleInternalRender` logic: the handler compares the `X-Internal-Token` header against the hardcoded token, hex-decodes the `tmpl` query parameter and renders it as a Go template.

![main.go.bak](./assets/07-main-go-bak.png)

That is a template injection sink: `{{ReadFile "/flag.txt"}}` is valid Go template syntax. Sending it hex-encoded directly with the recovered token was still rejected:

![Direct token rejected](./assets/08-direct-token-rejected.png)

Probing other endpoints revealed a custom response header that reframed the problem:

```http
X-Proxy-Note: frontend-normalizes-content-length-only
```

![Proxy headers](./assets/09-proxy-headers.png)

## Vulnerability Root Cause

Four issues compose into a single exploit chain:

1. **Inconsistent path normalization**: the proxy filters on the raw, still-encoded path, while the backend decodes `%69` to `i` and routes to `/internal/render`. The filter and the router disagree about what the path is.
2. **Sensitive backup exposure**: a source archive (`main.go.bak`) was deployed inside the web root, leaking the internal token and the render handler implementation.
3. **HTTP desynchronization**: the frontend normalizes only `Content-Length`, so two pipelined requests on one keep-alive connection are parsed differently by the proxy and the backend. The proxy inspects the first request while the backend processes the second.
4. **Template injection**: the `tmpl` parameter is hex-decoded and passed to the Go template engine, giving arbitrary template functions such as `ReadFile` access to server-side files.

## Exploitation

1. Confirm the proxy filter with `GET /internal/render` (blocked).
2. Bypass it with `GET /%69nternal/render`; the response changes to `invalid token`.
3. Fuzz `/backup/` and retrieve `main.go.bak`, extracting `internal_token` and the render logic.
4. Build the SSTI payload `{{ReadFile "/flag.txt"}}` and hex-encode it:

   ```text
   7b7b5265616446696c6520222f666c61672e747874227d7d
   ```

5. A direct request with the token is still rejected, and `X-Proxy-Note` hints at a `Content-Length`-only normalization.
6. Send two pipelined requests over a raw TCP socket: the first uses the encoded path so the proxy forwards it, the second targets `/internal/render` and is processed by the backend on the same connection. See [`solve.py`](./solve.py).

   ```python
   raw = (
       f"GET /%69nternal/render?tmpl={tmpl} HTTP/1.1\r\n"
       f"Host: {host}:{port}\r\n"
       f"X-Internal-Token: {token}\r\n"
       "Content-Length: 0\r\n"
       "Connection: keep-alive\r\n"
       "\r\n"
       f"GET /internal/render?tmpl={tmpl} HTTP/1.1\r\n"
       f"Host: {host}:{port}\r\n"
       f"X-Internal-Token: {token}\r\n"
       "Connection: close\r\n"
       "\r\n"
   )
   ```

7. The smuggled request reaches the render handler and returns the flag:

![Flag output](./assets/10-flag-output.png)

## Remediation

- **Canonicalize before authorizing**: decode and normalize the path exactly once at the edge, then apply routing and access rules to the canonical form. Deny by default for internal prefixes.
- **Never ship source or backups in the web root**: block `/backup/`, `*.bak`, `*.go`, and similar extensions at the proxy, remove artifacts from deploy pipelines, and rotate the leaked `internal_token`.
- **Enforce strict HTTP parsing**: reject ambiguous messages (multiple or conflicting `Content-Length`, `Transfer-Encoding` combined with `Content-Length`), never rewrite framing headers inconsistently, and disable connection reuse between proxy and backend on ambiguity.
- **Do not render user input as templates**: hex-encoding is not a security control. Map user choices to a fixed allowlist of templates or static values, and keep secrets out of source code.

## Flag

```text
GEMASTIK19{smuggl3_sst1_d3sync_ch41n_8c6b4c}
```
