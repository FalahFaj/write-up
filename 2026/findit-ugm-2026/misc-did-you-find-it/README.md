# Did You Find IT?

| Field | Keterangan |
| :--- | :--- |
| **Event** | FIND-IT 2026 (Penyisihan) |
| **Kategori** | Misc |
| **Vulnerability** | OSINT, Base64 Decoding |
| **Tools** | Instagram, CyberChef |

## Ringkasan
Flag disembunyikan di salah satu unggahan (feed) Instagram resmi FIND-IT. Petunjuknya berupa logo khas, dan setelah menemukan unggahan yang tepat, flag ternyata disimpan sebagai teks terenkode base64 dan tinggal didecode.

## Reconnaissance & Analisis
Challenge meminta mencari flag di Instagram FIND-IT dengan petunjuk berupa logo:

![Soal dengan petunjuk logo](./assets/01.png)

Setelah membaca petunjuk, buka akun Instagram FIND-IT dan cari unggahan yang berisi logo tersebut:

![Unggahan berisi logo](./assets/02.png)

Isi dari unggahan tersebut terlihat seperti teks base64:

![Teks base64](./assets/03.png)

## Eksploitasi
Salin teks tersebut lalu decode menggunakan CyberChef dengan resep *From Base64*:

![Hasil decode base64](./assets/04.png)

Flag langsung terlihat setelah decode.

## Flag

```text
FindITCTF{jangan_lupa_follow_ig_findit}
```
