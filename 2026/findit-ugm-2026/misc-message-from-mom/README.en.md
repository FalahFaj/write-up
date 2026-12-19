# message from mom

| Field | Details |
| :--- | :--- |
| **Event** | FIND-IT 2026 (Qualification) |
| **Category** | Misc |
| **Vulnerability** | OSINT, Git History Analysis |
| **Tools** | Instagram, unzip, git, GitHub |

## Overview
A photo points to an Instagram account that holds a clue. That clue leads to a ZIP archive containing a `.git` folder and a `log_experiment.txt` file that is actually a decoy. The flag is recovered by inspecting the Git commit history using the hint mentioned on Instagram.

## Reconnaissance & Analysis
Extract the file to find the Instagram username of the sender:

![Extracted file with username](./assets/01.png)

Visiting the account leads to Google Drive and then a ZIP archive containing an experiment project. Inside is `log_experiment.txt`, but its content is just decoy/garbage:

![ZIP archive contents](./assets/02.png)

## Exploitation

The hint *"history never lies"* points to the `.git` folder:

```bash
unzip experiment_archive.zip
cd experiment_archive
git log --grep="24"
```

Instagram also mentions *"Experiment #24 was the turning point"*, so the commit related to number 24 is found and checked out:

```bash
git checkout <hash_commit>
cat log_experiment.txt
```

The same flag can also be found in a leaked GitHub repository:

![Flag on GitHub](./assets/03.png)

## Flag

```text
FindITCTF{e4Zy_p1zY_l3M0n_sQu1zYyyY}
```
