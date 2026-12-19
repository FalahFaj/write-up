# Sanity Check

| Field | Details |
| :--- | :--- |
| **Event** | FIND-IT 2026 (Final) |
| **Category** | Misc |
| **Vulnerability** | Simple Steganography |
| **Tools** | file, strings, text editor |

## Overview
A warm-up challenge: a file is provided with the flag hidden inside. Inspecting the file content is enough to recover it.

## Reconnaissance & Analysis
The challenge file is given as an attachment:

![Challenge file](./assets/01.png)

## Exploitation
Inspect the file with `strings` or open it in a text editor and look for the `FindITCTF{...}` pattern. The flag is directly visible.

## Flag

```text
FindITCTF{selamat_mengerjakan!}
```
