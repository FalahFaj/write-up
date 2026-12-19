# Larp Quote

| Field | Keterangan |
| :--- | :--- |
| **Event** | SCHEMATICS 2026 (Final) |
| **Kategori** | Web Exploitation |
| **Vulnerability** | Stored XSS, Sanitizer Bypass, Mutation XSS (mXSS) |
| **Tools** | Browser DevTools, Burp Suite |

## Ringkasan
Aplikasi memungkinkan user membuat quote yang bisa direport ke admin. Admin kemudian membuka quote yang direport. Sanitizer yang digunakan tidak lengkap karena masih meloloskan karakter backtick dan `$`, sehingga payload XSS dapat diselundupkan untuk mengekstrak flag dari endpoint internal `/flag/legacy?f=`.

## Reconnaissance & Analisis
Buka web dan lihat fiturnya:

![Halaman utama](./assets/01.png)

Kita bisa membuat quote, dan ID-nya bisa direport ke admin. Admin lalu membuka ID yang direport:

![Fitur quote dan report](./assets/02.png)

Skemanya jelas mengarah ke XSS, tapi ada batasan. Periksa source code:

![Batasan sanitizer](./assets/03.png)

Karakter `& < > " '` di-encode, tapi daftarnya tidak lengkap: backtick dan `$` masih lolos. Periksa juga bagian internal:

![Bagian internal](./assets/04.png)

Flag berada di `/flag/legacy?f=` dan nilainya dibandingkan dengan input. Endpoint ini internal, jadi butuh stored XSS untuk mengekstraknya. Karena payload tidak boleh memakai karakter yang di-encode, flag perlu dikumpulkan karakter demi karakter.

## Akar Kerentanan

1. **Sanitizer tidak lengkap**: hanya sebagian karakter berbahaya yang di-encode, sehingga backtick dan `${...}` (template literal/interpolasi) tetap dieksekusi browser.
2. **Stored XSS dengan akses admin**: quote yang dibuat user dirender di konteks admin yang memiliki akses ke endpoint internal, sehingga XSS berjalan dengan hak admin.
3. **Endpoint flag yang membandingkan input**: endpoint `/flag/legacy?f=` membandingkan nilai prefix, memungkinkan penebakan flag karakter per karakter secara oracle.

## Eksploitasi

Setelah mencoba berbagai payload, yang berhasil adalah payload dengan newline dan memanfaatkan backtick serta `$` untuk menyusun kode tanpa karakter terlarang. Payload dieksekusi di konteks admin, lalu hasil perbandingan dikirim balik untuk diiterasi karakter demi karakter hingga seluruh flag terkumpul:

![Iterasi payload](./assets/05.png)

Payload akhir tersedia di tabel solver pada write-up asli:

![Tabel solver](./assets/06.png)

Catatan riwayat pengerjaan (AI): https://chat.deepseek.com/share/ubznfopss8qhudz1yn

## Remediasi

- **Gunakan sanitizer standar yang teruji**: misalnya DOMPurify dengan konfigurasi ketat, bukan allowlist/encode manual yang mudah terlewat.
- **Encode berbasis konteks**: gunakan escaping sesuai konteks output (HTML, atribut, JavaScript), dan jangan pernah menyisipkan input user ke dalam template literal atau blok `<script>`.
- **Content Security Policy yang ketat**: CSP tanpa `unsafe-inline` dan `unsafe-eval` akan memblokir eksekusi payload inline.
- **Pisahkan hak admin**: admin bot sebaiknya hanya membuka domain terpisah yang tidak memiliki akses ke internal endpoint, dan gunakan cookie `HttpOnly` serta `SameSite`.

## Flag

```text
SCH26{makany4_J4n6aN_k3b4ny4kaN_l4Rpin6}
```
