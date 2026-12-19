# message from mom

| Field | Keterangan |
| :--- | :--- |
| **Event** | FIND-IT 2026 (Penyisihan) |
| **Kategori** | Misc |
| **Vulnerability** | OSINT, Git History Analysis |
| **Tools** | Instagram, unzip, git, GitHub |

## Ringkasan
Foto yang diberikan mengarah ke akun Instagram untuk mendapatkan petunjuk. Petunjuk tersebut mengarah ke sebuah archive ZIP; di dalamnya terdapat folder `.git` dan file `log_experiment.txt` yang ternyata berisi decoy. Flag dapat ditemukan dengan memeriksa riwayat commit Git menggunakan petunjuk yang disebutkan di Instagram.

## Reconnaissance & Analisis
Ekstrak file untuk menemukan username Instagram pengirim (keluarga/teman "mom"):

![Hasil ekstrak dengan username](./assets/01.png)

Setelah mengunjungi akun tersebut, petunjuk yang diberikan mengarah ke Google Drive, lalu ke sebuah archive ZIP berisi proyek eksperimen. Di dalamnya ada `log_experiment.txt`, tapi isinya hanya sampah/decoy:

![Isi archive ZIP](./assets/02.png)

## Exploitation

Petunjuk *"history never lies"* mengarahkan pengecekan ke folder `.git`:

```bash
unzip experiment_archive.zip
cd experiment_archive
git log --grep="24"
```

Instagram juga menyebut *"Experiment #24 was the turning point"*, jadi dicari commit yang terkait dengan angka 24, lalu checkout commit tersebut:

```bash
git checkout <hash_commit>
cat log_experiment.txt
```

Flag yang sama juga dapat ditemukan di repository GitHub yang bocor:

![Flag di GitHub](./assets/03.png)

## Flag

```text
FindITCTF{e4Zy_p1zY_l3M0n_sQu1zYyyY}
```
