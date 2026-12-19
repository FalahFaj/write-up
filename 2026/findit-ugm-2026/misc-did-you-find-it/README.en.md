# Did You Find IT?

| Field | Details |
| :--- | :--- |
| **Event** | FIND-IT 2026 (Qualification) |
| **Category** | Misc |
| **Vulnerability** | OSINT, Base64 Decoding |
| **Tools** | Instagram, CyberChef |

## Overview
The flag is hidden in one of the official FIND-IT Instagram posts. The hint is a distinctive logo, and once the right post is found, the flag turns out to be a base64-encoded string that simply needs decoding.

## Reconnaissance & Analysis
The challenge asks to find a flag on the FIND-IT Instagram account, with a logo as the hint:

![Challenge with logo hint](./assets/01.png)

After reading the hint, open the FIND-IT Instagram account and look for the post containing that logo:

![Post containing the logo](./assets/02.png)

The post's content looks like base64 text:

![Base64 text](./assets/03.png)

## Exploitation
Copy the text and decode it with CyberChef using the *From Base64* recipe:

![Decoded base64](./assets/04.png)

The flag is revealed after decoding.

## Flag

```text
FindITCTF{jangan_lupa_follow_ig_findit}
```
