# Warawara shop

| Field | Keterangan |
| :--- | :--- |
| **Event** | TECHFEST 2026 (Final) |
| **Kategori** | Web Exploitation |
| **Vulnerability** | Apache HTTP Request Smuggling (CVE-2023-25690) |
| **Tools** | Burp Suite, browser |

## Ringkasan
Web shop dengan frontend Apache 2.4.55 dan backend PHP. Endpoint katalog dapat dimasuki input bebas sehingga memungkinkan CSRF, dan flag hanya diisi lewat fungsi `approve_order` di `backend/internal/approve.php`. Apache versi tersebut rentan **CVE-2023-25690** (request smuggling), yang dipakai untuk mengakses endpoint internal dan menyetujui order.

## Reconnaissance & Analisis
Diberikan URL dan ZIP source code. Buka web, register/login, lihat katalog, dan lakukan order (status masih pending):

![Halaman shop](./assets/01.png)

Ada 2 bagian, frontend dan backend. Flag disimpan di environment:

![Struktur frontend dan backend](./assets/02.png)

Telusuri bagaimana flag ditampilkan. Flag dipanggil oleh variabel `flag` yang dijalankan oleh `approve_order`:

![Flag dipanggil approve_order](./assets/03.png)

Jika di-approve, nilai flag terisi. Masalahnya, fungsi update hanya ada di `backend/internal/approve.php`. Deskripsi juga menyebut Apache, jadi cek `httpd.conf`:

![approve.php dan httpd.conf](./assets/04.png)

Endpoint katalog menerima input bebas: produk aslinya hanya 1, 2, 3, tapi endpoint tidak memvalidasi, sehingga bisa jadi celah CSRF:

![Endpoint katalog tanpa validasi](./assets/05.png)

Probset memberikan hint untuk mencoba *smuggling* pada request Apache frontend. Versi Apache frontend adalah 2.4.55, dan versi tersebut memiliki **CVE-2023-25690**:

![Hint smuggling dan versi Apache](./assets/06.png)

## Akar Kerentanan

1. **Request smuggling di Apache**: CVE-2023-25690 memungkinkan request yang di-parse berbeda antara frontend Apache dan backend PHP, sehingga request terselundup dapat mencapai endpoint internal yang tidak seharusnya diakses publik.
2. **Endpoint internal tanpa proteksi berlapis**: `approve.php` berada di folder `internal` dan hanya "disembunyikan" dari publik, tanpa autentikasi/otorisasi yang kuat.
3. **Validasi input katalog yang lemah**: parameter katalog menerima nilai bebas yang bisa dipakai untuk menyusun request berbahaya.

## Eksploitasi

PoC diambil dari https://github.com/dhmosfunk/CVE-2023-25690-POC/. Payload disesuaikan: ganti endpoint, host diarahkan ke backend, dan karena `approve.php` ada di folder `internal`, targetnya `/internal/approve.php?id=<id order>`:

![Penyusunan payload](./assets/07.png)

Setelah request dikirim dan respons `200`, tinggal cek status/order untuk melihat flag:

![Flag didapat](./assets/08.png)

## Remediasi

- **Perbarui Apache**: upgrade ke versi yang sudah dipatch untuk CVE-2023-25690.
- **Normalisasi request di edge**: tolak request dengan header framing ambigu (`Content-Length` ganda, `Transfer-Encoding` + `Content-Length`).
- **Lindungi endpoint internal**: jangan bergantung pada "folder tersembunyi"; terapkan autentikasi dan otorisasi.
- **Validasi parameter katalog**: gunakan allowlist ID produk, bukan input bebas.

## Flag

```text
TECHFEST2026{ootea_osmanthus_oolong_milktea_enak_banget}
```
