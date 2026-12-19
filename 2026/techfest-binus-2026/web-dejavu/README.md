# DéjàVu

| Field | Keterangan |
| :--- | :--- |
| **Event** | TECHFEST 2026 (Penyisihan) |
| **Kategori** | Web Exploitation |
| **Vulnerability** | CVE-2021-22204: ExifTool DjVu Metadata Arbitrary Code Execution |
| **Tools** | ExifTool PoC, Python, requests |

## Ringkasan
Web upload file rentan terhadap **CVE-2021-22204**, yaitu eksekusi kode arbitrer pada ExifTool versi lama saat memproses metadata file DjVu. Karena web hanya mengembalikan indikator lampu (ada tidaknya file), eksploitasi bersifat **blind oracle**: kita bisa membuat file DjVu yang menjalankan perintah, lalu menebak isi `/flag.txt` karakter demi karakter.

## Reconnaissance & Analisis
Diberikan instance masing-masing; buat instance terlebih dahulu lewat CTFd access token, lalu buka web:

![Halaman instance](./assets/01.png)

Web dapat menerima upload file. Hipotesis awal adalah LFI:

![Fitur upload](./assets/02.png)

Dokumentasi menyebut flag ada di `/flag.txt` dan ping dari bulb ada di `/challenge_tmp/ping.txt`:

![Dokumentasi challenge](./assets/03.png)

Ada indikator lampu: jika perintah benar, lampu menyala kuning:

![Indikator lampu](./assets/04.png)

Percobaan pertama: upload gambar biasa dengan komentar payload PHP, tapi endpoint tempat file disimpan tidak ditemukan. Setelah berdiskusi dengan AI, diketahui kerentanannya adalah **CVE-2021-22204** pada ExifTool saat memproses metadata DjVu. Servernya blind: bulb hanya mengembalikan status ada tidaknya file yang dicari, sehingga eksploitasi berupa blind oracle.

Membuat file DjVu manual gagal, jadi dipakai PoC publik dari https://github.com/UNICORDev/exploit-CVE-2021-22204, tersimpan di [`exploit-CVE-2021-22204.py`](./exploit-CVE-2021-22204.py). Jalankan dengan `-c` diikuti perintah:

![Generate file DjVu](./assets/05.png)

Uji RCE dengan `touch /challenge_tmp/ping.txt`, lalu rename file hasil generate menjadi `.djvu` (`cp image.jpg evil.djvu`), upload, dan cek lampu.

## Akar Kerentanan

1. **Dependency dengan RCE**: ExifTool versi lama rentan saat memproses metadata DjVu yang dimodifikasi (CVE-2021-22204), dan web memproses file upload pengguna dengan tool tersebut.
2. **Eksekusi perintah tanpa sandbox**: metadata yang diekstrak dijalankan sebagai perintah, sehingga upload file menjadi jalur RCE.
3. **Oracle berbasis status**: karena output tidak ditampilkan, hanya status file, penyerang dapat memakai RCE sebagai oracle 1-bit untuk menebak isi file rahasia.

## Eksploitasi

Setelah RCE terbukti (lampu kuning), dilakukan otomasi per karakter. Perintah yang dijalankan di server:

```bash
cut -c {pos} /flag.txt | grep -q {char} && touch /challenge_tmp/ping.txt
```

Untuk setiap posisi dan karakter, perintah mengecek apakah karakter pada posisi tersebut cocok; jika benar, lampu menyala kuning. Proses diulang hingga semua karakter flag diketahui. Instance dibatasi 30 menit sehingga perlu beberapa kali mengaktifkan instance ulang.

Solver otomasi ada di [`solver.py`](./solver.py): ia memanggil script CVE untuk setiap kandidat karakter, mengunggah file DjVu, lalu mengecek status lampu.

Demonstrasi langsung memakai posisi 27 karena karakter sebelumnya sudah ditebak:

![Demo ekstraksi](./assets/06.png)

Riwayat sesi AI: https://chat.deepseek.com/share/0kib96vh7fu9u9eeyv

## Remediasi

- **Perbarui ExifTool**: upgrade ke versi yang sudah dipatch (>= 12.24 untuk CVE-2021-22204).
- **Proses file di sandbox**: ekstraksi metadata sebaiknya dijalankan di proses terisolasi tanpa akses filesystem sensitif.
- **Validasi tipe file ketat**: cek magic bytes dan hanya terima format yang benar-benar dibutuhkan, bukan berdasarkan ekstensi.
- **Jangan bocorkan oracle status**: batasi umpan balik ke pengguna agar tidak bisa dipakai menebak isi file rahasia.

## Flag

```text
TECHFEST2026{ayomabarissac}
```
