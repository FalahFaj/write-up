# Pachinkuy

| Field | Keterangan |
| :--- | :--- |
| **Event** | THE ACE CTF 2026 |
| **Kategori** | Web Exploitation |
| **Vulnerability** | Self-Transfer, Missing Fund Reservation, Race Condition (CWE-362, CWE-457) |
| **Tools** | Python, requests, thread |

## Ringkasan
Aplikasi wallet/game Laravel + money service terpisah memperbolehkan transfer ke diri sendiri dan tidak mereservasi saldo saat transfer pending. Ditambah update saldo non-atomik di money service, kita bisa membuat banyak pending transfer dari saldo yang sama lalu mengeksekusinya secara paralel, sehingga saldo bertambah tanpa batas dan cukup untuk membeli flag.

## Reconnaissance & Analisis
Diberikan 2 URL (utama dan mirror) serta ZIP source code:

![Attachment challenge](./assets/01.png)

Kerentanan pertama ada di `pachinkuy/routes/api.php`:

![routes/api.php](./assets/02.png)

Route tersebut mengarah ke `pachinkuy/app/Http/Controllers/TransferController.php`:

![TransferController.php](./assets/03.png)

Di sini tidak ada pembanding antara pengirim dan penerima: selama nilai yang dimasukkan cocok sebagai penerima atau pengirim, transfer sah. Artinya transfer ke diri sendiri dianggap valid:

![Tidak ada validasi self-transfer](./assets/04.png)

Kerentanan kedua di `pachinkuy/app/Services/TransferService.php`. Setelah wallet ditemukan, program hanya mengecek saldo source account:

![TransferService.php](./assets/05.png)

Kemudian dibuat transfer berstatus pending. Pada tahap inquiry ini saldo belum dikurangi, belum di-reserve, tidak ada row lock pada account, tidak ada pembatasan jumlah pending transfer dari saldo yang sama, dan tidak ada validasi source harus berbeda dari target. Akibatnya banyak pending transfer bisa dibuat dari saldo yang sama.

Kerentanan ketiga ada di money service, `money-service/app/Http/Controllers/TransferController.php`:

![money-service TransferController](./assets/06.png)

Transfer pending akan mengurangi source dan menambah beneficiary. Jika keduanya berbeda, alurnya normal; jika sama, saldo dikirim ke diri sendiri. Update dilakukan memakai nilai dari objek/relasi Eloquent yang sudah di-load, bukan operasi atomik seperti `increment()`/`decrement()` dengan row lock. Akibatnya operasi kedua bisa memakai nilai balance lama (stale), dan di sinilah race condition terjadi.

## Akar Kerentanan

1. **Self-transfer diizinkan**: tidak ada validasi `source != target`, sehingga transfer ke diri sendiri sah.
2. **Saldo tidak di-reserve saat pending**: inquiry hanya mengecek saldo tanpa mengunci atau memotongnya, jadi satu saldo bisa menjamin banyak pending transfer.
3. **Update saldo non-atomik**: money service memakai nilai objek yang sudah di-load (bukan `increment()`/`decrement()` + row lock), sehingga eksekusi paralel membaca saldo stale dan saldo akhirnya bertambah, bukan berkurang.

## Eksploitasi

Alur sistem: registrasi membuat main wallet dengan saldo 10.000. User bisa membuat wallet game (slot, roulette, pachinko) dan memindahkan saldo main ke wallet game lewat fitur switch wallet. Transfer dua tahap: inquiry (cek wallet, saldo, daily limit; buat transfer pending + `reference_no`), lalu execute (kirim `reference_no` ke money-service).

Untuk membeli flag, checkout membuat bill dari main wallet. Setelah bill dibayar, item di inventory berstatus paid, dan endpoint detail produk menampilkan flag. Jadi flag hanya bisa dibayar pakai main wallet, sedangkan hasil game ada di wallet game; saldo harus dipindahkan ke main wallet dulu.

Solver:
1. Register + login, dapat 10.000.
2. Cek harga flag, set `target` sedikit di atas harga flag.
3. Karena self-transfer sah, kirim main -> main.
4. Buat 25 pending transfer per burst, ulang 3 kali dengan jeda 65 detik antar-burst (melewati rate limit).
5. Setelah 3 putaran, saldo cukup, beli flag.

![Solver dan hasil](./assets/07.png)

Referensi:
- https://chatgpt.com/share/6a4f12a0-b67c-83ec-87a8-f4435c4ffa6d

## Remediasi

- **Tolak self-transfer**: validasi eksplisit `source != target` di controller dan service.
- **Reservasi saldo saat inquiry**: potong atau kunci saldo (row lock / `SELECT ... FOR UPDATE`) saat membuat pending transfer, dan batasi jumlah pending per akun.
- **Update atomik**: gunakan `increment()`/`decrement()` atau query kondisional (`WHERE balance >= amount`) dengan transaksi database dan isolasi yang benar.
- **Idempotensi dan rate limit**: kunci `reference_no` sekali pakai, dan batasi laju eksekusi transfer per akun.

## Flag

```text
ACE{ecf2d46b6176cb7afa07452cccd92a55ce4fa8b2}
```
