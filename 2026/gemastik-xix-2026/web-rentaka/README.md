# Rentaka

| Field | Keterangan |
| :--- | :--- |
| **Event** | GEMASTIK XIX (2026) |
| **Kategori** | Web Exploitation |
| **Vulnerability** | Path Normalization Bypass, Sensitive Backup Exposure, HTTP Request Smuggling, Go SSTI |
| **Tools** | Burp Suite, Python, socket, curl |

## Ringkasan
Rentaka adalah service web Go dengan endpoint echo publik dan endpoint render internal berhak istimewa yang seharusnya ditutup dari luar oleh reverse proxy. Proxy memfilter path mentah dan hanya menormalisasi `Content-Length`, sementara backend memercayai header `X-Internal-Token` dan men-decode hex parameter template sebelum merendernya. Rangkaian bypass path encoding, kebocoran backup source, request smuggling, dan Go template injection berhasil membaca `/flag.txt` dari server.

## Reconnaissance & Analisis

Challenge memberikan deskripsi singkat dan sebuah URL:

![Deskripsi challenge](./assets/01-challenge-description.png)

Halaman utama menampilkan beberapa route dan fitur echo yang hanya merefleksikan input:

![Halaman utama](./assets/02-portal-landing.png)

Payload umum pada field echo tidak berpengaruh. Namun footer halaman berisi hint: beberapa route di-proxy dan difilter, backend tidak bisa diakses publik, dan artefak deploy kadang tersisa di `/backup/`:

![Hint backup](./assets/03-backup-hint.png)

Mengakses `/internal/render` langsung diblokir proxy:

![Diblokir proxy](./assets/04-proxy-blocked.png)

Meng-encode karakter pertama segmen path (`i` -> `%69`) mengubah hasilnya:

```http
GET /%69nternal/render HTTP/1.1
```

Error berubah menjadi `invalid token`, artinya request yang dinormalisasi mencapai backend dan filter path berhasil dilewati:

![URL encoding bypass](./assets/05-url-encoding-bypass.png)

Karena token internal yang benar belum diketahui, langkah berikutnya adalah direktori backup sesuai hint. Fuzzing `/backup/` dengan Burp Intruder menemukan `main.go.bak`:

![Fuzzing backup](./assets/06-backup-fuzzing.png)

Backup tersebut membocorkan `internal_token` dan logika `handleInternalRender`: handler membandingkan header `X-Internal-Token` dengan token hardcoded, men-decode hex parameter `tmpl`, lalu merendernya sebagai template Go:

![main.go.bak](./assets/07-main-go-bak.png)

Itu adalah sink template injection: `{{ReadFile "/flag.txt"}}` adalah sintaks valid template Go. Mengirimnya langsung dalam hex dengan token yang didapat tetap ditolak:

![Token langsung ditolak](./assets/08-direct-token-rejected.png)

Probing endpoint lain memunculkan header respons khusus yang mengubah arah analisis:

```http
X-Proxy-Note: frontend-normalizes-content-length-only
```

![Header proxy](./assets/09-proxy-headers.png)

## Akar Kerentanan

Empat isu menyusun satu rantai eksploitasi:

1. **Normalisasi path tidak konsisten**: proxy memfilter path mentah yang masih ter-encode, sedangkan backend men-decode `%69` menjadi `i` dan merutekannya ke `/internal/render`. Filter dan router tidak sepakat soal "path apa ini".
2. **Backup sensitif terekspos**: arsip source (`main.go.bak`) ada di web root dan membocorkan token internal serta implementasi render.
3. **HTTP desynchronization**: frontend hanya menormalisasi `Content-Length`, sehingga dua request pipelined pada satu koneksi keep-alive diparse berbeda oleh proxy dan backend. Proxy memeriksa request pertama, backend memproses request kedua.
4. **Template injection**: parameter `tmpl` di-decode hex lalu diteruskan ke engine template Go, membuka akses fungsi seperti `ReadFile` ke file server.

## Eksploitasi

1. Konfirmasi filter proxy dengan `GET /internal/render` (diblokir).
2. Bypass dengan `GET /%69nternal/render`; respons berubah menjadi `invalid token`.
3. Fuzzing `/backup/`, ambil `main.go.bak`, ekstrak `internal_token` dan logika render.
4. Susun payload SSTI `{{ReadFile "/flag.txt"}}` lalu encode hex:

   ```text
   7b7b5265616446696c6520222f666c61672e747874227d7d
   ```

5. Request langsung dengan token tetap ditolak, dan `X-Proxy-Note` mengisyaratkan normalisasi hanya `Content-Length`.
6. Kirim dua request pipelined lewat socket TCP mentah: request pertama memakai path ter-encode sehingga diteruskan proxy, request kedua menarget `/internal/render` dan diproses backend pada koneksi yang sama. Lihat [`solve.py`](./solve.py).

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

7. Request yang diselundupkan mencapai handler render dan mengembalikan flag:

![Output flag](./assets/10-flag-output.png)

## Remediasi

- **Kanonisasi sebelum otorisasi**: decode dan normalisasi path sekali saja di edge, lalu terapkan routing dan aturan akses pada bentuk kanonik. Tolak secara default untuk prefix internal.
- **Jangan pernah mengirim source atau backup ke web root**: blokir `/backup/`, `*.bak`, `*.go`, dan sejenisnya di proxy, bersihkan artefak dari pipeline deploy, dan rotate `internal_token` yang bocor.
- **Parsing HTTP yang ketat**: tolak message ambigu (`Content-Length` ganda/konflik, `Transfer-Encoding` bersama `Content-Length`), jangan menulis ulang header framing secara tidak konsisten, dan matikan reuse koneksi proxy-backend saat ambigu.
- **Jangan render input pengguna sebagai template**: hex encoding bukan kontrol keamanan. Petakan pilihan pengguna ke allowlist template atau nilai statis, dan jauhkan secret dari source code.

## Flag

```text
GEMASTIK19{smuggl3_sst1_d3sync_ch41n_8c6b4c}
```
