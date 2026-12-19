# DéjàVu

| Field | Details |
| :--- | :--- |
| **Event** | TECHFEST 2026 (Qualification) |
| **Category** | Web Exploitation |
| **Vulnerability** | CVE-2021-22204: ExifTool DjVu Metadata Arbitrary Code Execution |
| **Tools** | ExifTool PoC, Python, requests |

## Overview
The file upload service is vulnerable to **CVE-2021-22204**, arbitrary code execution in older ExifTool versions when processing DjVu metadata. Since the app only returns a lamp indicator (whether a file exists), exploitation is a **blind oracle**: a crafted DjVu file runs commands, and the contents of `/flag.txt` are guessed character by character.

## Reconnaissance & Analysis
Each player gets a private instance; start it via the CTFd access token, then open the web app:

![Instance page](./assets/01.png)

The app accepts file uploads. The initial hypothesis was LFI:

![Upload feature](./assets/02.png)

The docs mention the flag at `/flag.txt` and the bulb ping at `/challenge_tmp/ping.txt`:

![Challenge documentation](./assets/03.png)

There is a lamp indicator: it turns yellow when the command succeeds:

![Lamp indicator](./assets/04.png)

First attempt: upload a normal image with a PHP payload comment, but the storage endpoint could not be found. After consulting AI, the vulnerability turned out to be **CVE-2021-22204** in ExifTool's DjVu metadata handling. The server is blind: the bulb only reports whether a searched file exists, making the exploit a blind oracle.

Hand-crafting the DjVu failed, so a public PoC was used: https://github.com/UNICORDev/exploit-CVE-2021-22204, kept as [`exploit-CVE-2021-22204.py`](./exploit-CVE-2021-22204.py). Run it with `-c` followed by a command:

![Generating the DjVu file](./assets/05.png)

Test RCE with `touch /challenge_tmp/ping.txt`, rename the generated file to `.djvu` (`cp image.jpg evil.djvu`), upload it, and check the lamp.

## Vulnerability Root Cause

1. **Outdated dependency with RCE**: older ExifTool is vulnerable when processing crafted DjVu metadata (CVE-2021-22204), and the app processes user uploads with it.
2. **Unsandboxed command execution**: extracted metadata is executed as a command, turning file upload into an RCE path.
3. **Status-based oracle**: since only file status is shown, the attacker can use RCE as a 1-bit oracle to guess secret file contents.

## Exploitation

Once RCE is confirmed (yellow lamp), extraction is automated per character. The command run on the server:

```bash
cut -c {pos} /flag.txt | grep -q {char} && touch /challenge_tmp/ping.txt
```

For each position and character, it checks whether the character at that position matches; if so, the lamp turns yellow. Repeat until the whole flag is known. Instances last 30 minutes, so the instance has to be restarted several times.

The automation solver is [`solver.py`](./solver.py): it invokes the CVE script for every candidate character, uploads the DjVu file, and checks the lamp status.

A live demo used position 27 since earlier characters were already known:

![Extraction demo](./assets/06.png)

AI session history: https://chat.deepseek.com/share/0kib96vh7fu9u9eeyv

## Remediation

- **Update ExifTool**: upgrade to a patched version (>= 12.24 for CVE-2021-22204).
- **Sandbox file processing**: run metadata extraction in an isolated process without access to sensitive filesystem paths.
- **Strict file type validation**: check magic bytes and accept only the formats actually needed, not by extension.
- **Do not leak a status oracle**: limit feedback to users so it cannot be used to guess secret file contents.

## Flag

```text
TECHFEST2026{ayomabarissac}
```
