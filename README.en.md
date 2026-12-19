# CTF Write-ups - Muhammad Fajrul Falah (`Ikantuk`)

A collection of CTF write-ups in **Web Penetration Testing**, **Vulnerability Analysis**, **Whitebox Code Auditing**, and **Defensive Security**. Every write-up is available in Indonesian (`README.md`) and English (`README.en.md`).

- GitHub: https://github.com/FalahFaj
- LinkedIn: https://www.linkedin.com/in/muhammad-falah-/

## Master Index

Web exploitation is listed first.

| Year | Event | Challenge | Category | Vulnerability Type | Write-up |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2026 | GEMASTIK XIX (Qualification) | Rentaka | Web | Path Normalization Bypass, Backup Exposure, HTTP Request Smuggling, Go SSTI | [ID](./2026/gemastik-xix-2026/web-rentaka/README.md) / [EN](./2026/gemastik-xix-2026/web-rentaka/README.en.md) |
| 2026 | FIND-IT UGM (Qualification) | Demacia Shield | Web | State Desync, Predictable AES Key, Blind SSTI -> RCE | [ID](./2026/findit-ugm-2026/web-demacia-shield/README.md) / [EN](./2026/findit-ugm-2026/web-demacia-shield/README.en.md) |
| 2026 | TECHFEST BINUS (Qualification) | amoniak | Web | Mutation XSS, Sanitizer Inconsistency, CSP Nonce Bypass | [ID](./2026/techfest-binus-2026/web-amoniak/README.md) / [EN](./2026/techfest-binus-2026/web-amoniak/README.en.md) |
| 2026 | TECHFEST BINUS (Qualification) | DéjàVu | Web | CVE-2021-22204 ExifTool DjVu RCE (Blind Oracle) | [ID](./2026/techfest-binus-2026/web-dejavu/README.md) / [EN](./2026/techfest-binus-2026/web-dejavu/README.en.md) |
| 2026 | TECHFEST BINUS (Final) | Warawara shop | Web | Apache Request Smuggling (CVE-2023-25690) | [ID](./2026/techfest-binus-2026/web-warawara-shop/README.md) / [EN](./2026/techfest-binus-2026/web-warawara-shop/README.en.md) |
| 2026 | THE ACE CTF | telemetry | Web | Go SSTI -> RCE, Command Allowlist Bypass | [ID](./2026/the-ace-ctf-2026/web-telemetry/README.md) / [EN](./2026/the-ace-ctf-2026/web-telemetry/README.en.md) |
| 2026 | THE ACE CTF | Pachinkuy | Web | Self-Transfer, Race Condition, Missing Fund Reservation | [ID](./2026/the-ace-ctf-2026/web-pachinkuy/README.md) / [EN](./2026/the-ace-ctf-2026/web-pachinkuy/README.en.md) |
| 2026 | SCHEMATICS (Final) | Larp Quote | Web | Stored XSS, Sanitizer Bypass, Mutation XSS | [ID](./2026/schematics-2026/web-larp-quote/README.md) / [EN](./2026/schematics-2026/web-larp-quote/README.en.md) |
| 2026 | FIND-IT UGM (Qualification) | Did You Find IT? | Misc | OSINT, Base64 Decoding | [ID](./2026/findit-ugm-2026/misc-did-you-find-it/README.md) / [EN](./2026/findit-ugm-2026/misc-did-you-find-it/README.en.md) |
| 2026 | FIND-IT UGM (Qualification) | message from mom | Misc | OSINT, Git History | [ID](./2026/findit-ugm-2026/misc-message-from-mom/README.md) / [EN](./2026/findit-ugm-2026/misc-message-from-mom/README.en.md) |
| 2026 | FIND-IT UGM (Final) | Sanity Check | Misc | Simple Steganography | [ID](./2026/findit-ugm-2026/misc-sanity-check/README.md) / [EN](./2026/findit-ugm-2026/misc-sanity-check/README.en.md) |
| 2026 | FIND-IT UGM (Final) | ProjectDiscovery | Misc/Web | Arbitrary Nuclei Template, DNS Exfiltration, RCE | [ID](./2026/findit-ugm-2026/misc-projectdiscovery/README.md) / [EN](./2026/findit-ugm-2026/misc-projectdiscovery/README.en.md) |
| 2026 | TECHFEST BINUS (Qualification) | Dumb Calculator | Misc | Prompt Injection (LLM) | [ID](./2026/techfest-binus-2026/misc-dumb-calculator/README.md) / [EN](./2026/techfest-binus-2026/misc-dumb-calculator/README.en.md) |

## Repository Structure

```text
ctf-writeups/
├── README.md / README.en.md      # Landing page + index
├── 2026/
│   ├── <event-slug>/
│   │   ├── README.md / README.en.md
│   │   └── <category>-<challenge>/
│   │       ├── README.md / README.en.md
│   │       ├── assets/
│   │       └── solve.py (if available)
```

Indonesian version of this page: [README.md](./README.md)
