# Sanity Check

| Field | Keterangan |
| :--- | :--- |
| **Event** | FIND-IT 2026 (Final) |
| **Kategori** | Misc |
| **Vulnerability** | Steganografi Sederhana |
| **Tools** | file, strings, editor teks |

## Ringkasan
Challenge pemanasan: sebuah file diberikan dan flag disembunyikan di dalamnya. Cukup periksa isi file dan flag ditemukan.

## Reconnaissance & Analisis
File challenge diberikan sebagai attachment:

![File challenge](./assets/01.png)

## Eksploitasi
Periksa isi file dengan `strings` atau buka dengan editor teks, lalu cari pola `FindITCTF{...}`. Flag langsung terlihat.

## Flag

```text
FindITCTF{selamat_mengerjakan!}
```
