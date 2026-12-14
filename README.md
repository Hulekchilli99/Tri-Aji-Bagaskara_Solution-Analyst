# Desain Aplikasi Pinjaman Online PT. XYZ

Dokumen ini berisi rancangan versi awal aplikasi pinjaman online PT. XYZ: arsitektur, alur layar, ERD, API, dan perilaku tiap layar. Aturan utamanya sederhana: satu user hanya boleh punya satu pinjaman aktif, maksimal Rp12.000.000, tenor sampai 12 bulan.

Isi dokumen: [aturan dan asumsi](#aturan-bisnis-dan-asumsi) · [arsitektur](#1-arsitektur) · [alur layar dan ERD](#2-alur-layar-dan-erd) · [API](#3-api) · [perilaku layar](#4-perilaku-layar) · [keamanan dan pengujian](#5-keamanan-dan-pengujian)

---

## Aturan bisnis dan asumsi

Dari soal, ada enam aturan yang jadi pegangan desain:

1. Plafon Rp12.000.000 per pinjaman, dan tenor maksimal 12 bulan (pilihan 1, 3, 6, 9, 12). Keduanya disimpan di tabel `loan_products` dan divalidasi di app maupun server, jadi tidak ada angka yang ditulis mati di kode.
2. User tidak boleh mengajukan pinjaman baru selama masih ada pinjaman berstatus `SUBMITTED`, `PROCESSING`, `APPROVED`, atau `ACTIVE`. Ini dicek di server dalam satu transaksi, dan dijaga lagi oleh unique partial index di database.
3. Hasil pemrosesan hanya dua: `APPROVED` atau `REJECTED`.
4. Hasilnya dikirim lewat email dan nomor telepon terdaftar.
5. Registrasi mewajibkan nama, email, telepon, foto selfie, dan foto KTP, jadi ada alur KYC dengan OTP dan verifikasi NIK.
6. Login bisa pakai password atau biometrik kalau perangkat mendukung. Biometrik hanya membuka kunci di perangkat, password tidak disimpan di mana pun.

Ada beberapa hal yang tidak disebut di soal, jadi saya asumsikan dulu. Semuanya bisa diganti tanpa mengubah struktur desain:

- Android dan iOS, satu codebase.
- Satu akun = satu NIK = satu email = satu nomor telepon.
- Bunga dan biaya admin disimpan per produk. Untuk contoh hitungan saya pakai bunga flat 1,5% per bulan (hanya ilustrasi): pinjaman Rp12.000.000 selama 12 bulan berarti bunga Rp2.160.000, total Rp14.160.000, cicilan Rp1.180.000 per bulan.
- Dana dicairkan ke rekening atas nama user, yang diisi saat pengajuan pertama.
- Pembayaran lewat virtual account, dan statusnya masuk lewat webhook payment gateway.
- Penilaian kredit otomatis oleh decision engine dengan aturan yang bisa dikonfigurasi (usia minimum, NIK valid di Dukcapil, skor SLIK). Tidak ada review manual di versi awal.
- Dana cair otomatis begitu status `APPROVED`.

---

## 1. Arsitektur

App hanya bicara ke API gateway. Di belakangnya saya pakai **modular monolith** yang dipisah per domain. Untuk versi awal dan tim kecil, satu deployment jauh lebih gampang dirawat daripada langsung microservice. Kalau suatu saat Loan atau Notification perlu di-scale sendiri, modulnya bisa dicabut tanpa mengubah kontrak API.

```mermaid
flowchart TB
    MA[Mobile app<br/>Android / iOS] --> GW
    BO[Back office web] --> GW
    GW[API gateway<br/>TLS, WAF, rate limit, JWT]

    subgraph BE[Backend - modular monolith]
        AU[Auth<br/>login, token, OTP]
        KY[User dan KYC]
        LN[Loan<br/>pengajuan, status]
        RP[Repayment<br/>cicilan, pembayaran]
        DE[Decision engine]
        NT[Notification]
    end

    subgraph DT[Data]
        PG[(PostgreSQL)]
        RD[(Redis)]
        S3[(Object storage<br/>KTP, selfie)]
        BR[[Broker]]
    end

    subgraph EX[Layanan eksternal]
        DK[Dukcapil / e-KYC]
        OC[OCR dan liveness]
        BK[SLIK]
        PY[Payment gateway]
        MS[Email, SMS, push]
    end

    GW --> BE
    BE --> DT
    BE --> EX
```

Pilihan teknologi dan alasannya:

- **Mobile: Flutter.** Satu codebase untuk dua platform, dan plugin kamera serta biometriknya sudah matang.
- **Backend: NestJS (REST + JSON).** Struktur modulnya jelas dan cocok dengan pendekatan modular monolith.
- **Database: PostgreSQL.** Pinjaman dan cicilan butuh transaksi ACID, dan unique partial index yang saya andalkan untuk aturan satu pinjaman aktif ada di sini.
- **Redis** untuk OTP, rate limit, dan daftar token yang dicabut.
- **Object storage terenkripsi** untuk foto KTP dan selfie. File fisiknya tidak boleh masuk database.
- **RabbitMQ** untuk proses lambat seperti scoring, pencairan, dan notifikasi. Kafka rasanya berlebihan untuk skala awal.
- **Gateway: Kong** untuk rate limit, validasi JWT, dan TLS di satu tempat.

Tiga prinsip yang saya pegang sepanjang desain:

- Data KTP dan selfie dienkripsi saat disimpan, dan hanya bisa diakses lewat URL bertanda tangan yang cepat kedaluwarsa.
- Endpoint yang mengubah data menerima header `Idempotency-Key`, supaya klik ganda atau jaringan jelek tidak membuat dua pinjaman.
- Aturan satu pinjaman aktif ditegakkan di database, bukan hanya di kode. Kode bisa punya bug, constraint database tidak.

---

## 2. Alur layar dan ERD

### Alur layar

Pengguna baru harus lolos KYC dulu sebelum bisa meminjam, dan pengajuan selalu dimulai dari Beranda.

```mermaid
flowchart LR
    S01[S01 Splash] --> S03[S03 Login]
    S03 -->|akun baru| S04[S04 Registrasi]
    S04 --> S05[S05 OTP]
    S05 --> S06[S06 Foto KTP]
    S06 --> S07[S07 Selfie]
    S07 --> S08[S08 Hasil KYC]
    S08 -->|lolos| S09
    S03 --> S09[S09 Beranda]
    S09 --> S14[S14 Detail pinjaman]
    S14 --> S15[S15 Bayar tagihan]
    S09 -->|boleh mengajukan| S10[S10 Simulasi]
    S10 --> S11[S11 Pengajuan]
    S11 --> S12[S12 Diproses]
    S12 --> S13[S13 Hasil pinjaman]
    S13 --> S09
```

Layar di luar alur utama tidak saya gambar supaya diagramnya tetap terbaca: S02 Intro (hanya saat app pertama dibuka), S16 Riwayat, S17 Profil, S18 Notifikasi, dan S19 Lupa password. Riwayat, Profil, dan Notifikasi dibuka dari Beranda, sedangkan Lupa password dari Login.

Aturan navigasinya:

- Splash memeriksa token. Token valid langsung ke Beranda, token kedaluwarsa dengan biometrik aktif memunculkan prompt biometrik, selain itu ke Login.
- User yang KYC-nya belum selesai diarahkan ke langkah terakhir yang belum lengkap.
- Tombol Ajukan di Beranda nonaktif bila KYC belum lolos atau masih ada pinjaman aktif. Tombolnya hidup lagi setelah pinjaman ditolak atau lunas.

### ERD

```mermaid
erDiagram
    users ||--|| user_profiles : punya
    users ||--o{ kyc_submissions : mengajukan
    kyc_submissions }o--|| files : "ktp dan selfie"
    users ||--o{ user_devices : memakai
    user_devices ||--o{ refresh_tokens : menerbitkan
    users ||--o{ otp_codes : menerima
    users ||--o{ notifications : menerima
    users ||--o{ bank_accounts : punya
    users ||--o{ loans : mengajukan
    bank_accounts ||--o{ loans : "tujuan pencairan"
    loan_products ||--o{ loans : "dasar produk"
    loans ||--|| loan_decisions : diputuskan
    loans ||--o{ installments : dijadwalkan
    installments ||--o{ payments : dibayar

    users {
        uuid id PK
        string email UK
        string phone UK
        string password_hash
        string status
    }
    loans {
        uuid id PK
        uuid user_id FK
        uuid product_id FK
        bigint principal
        int tenor_months
        string status
        string idempotency_key
    }
    installments {
        uuid id PK
        uuid loan_id FK
        int seq
        date due_date
        bigint total_due
        bigint paid_amount
        string status
    }
    payments {
        uuid id PK
        uuid installment_id FK
        bigint amount
        string status
        string gateway_ref UK
    }
```

Beberapa keputusan desain di ERD yang perlu dicatat:

- **Sisa hutang tidak disimpan sebagai kolom.** Angkanya dihitung dari `installments` (`total_due` dikurangi `paid_amount`), jadi tidak mungkin berbeda dengan jadwal cicilan.
- **Uang disimpan sebagai `bigint` dalam rupiah**, id memakai UUID, dan waktu memakai `timestamptz`.
- **Tabel `loans`** punya dua constraint penting: unik `(user_id, idempotency_key)`, dan unique partial index pada `user_id` untuk status `SUBMITTED`, `PROCESSING`, `APPROVED`, `ACTIVE`. Yang kedua inilah yang menjaga aturan satu pinjaman aktif.
- **`loan_products`** adalah satu-satunya tempat batas nominal, tenor, bunga, dan biaya admin berada.
- **`loan_decisions`** menyimpan skor, alasan, dan versi aturan untuk setiap keputusan, supaya penolakan bisa diaudit dan dijelaskan.
- **`kyc_submissions`** boleh dicoba berkali-kali, tapi hanya satu yang berstatus `APPROVED`. NIK dan nomor rekening disimpan terenkripsi.
- **`payments.gateway_ref`** bersifat unik, sehingga webhook yang terkirim dua kali tidak membayar cicilan dua kali.
- `installments` baru dibuat saat pinjaman menjadi `ACTIVE`, bukan saat diajukan.

---

## 3. API

REST + JSON di bawah `/v1`. Konvensinya:

- Semua lewat TLS dan API gateway. Otorisasi memakai JWT akses berumur pendek, dan refresh token dirotasi setiap dipakai (hanya hash-nya yang disimpan).
- `Idempotency-Key` wajib di `POST /loans` dan `POST /installments/:id/payments`. Kunci sama dengan isi sama mengembalikan respons yang sama, isi berbeda ditolak dengan 409.
- Uang berupa integer rupiah, waktu berformat ISO 8601 UTC. Semua respons membawa `request_id`, dan NIK serta nomor rekening selalu di-mask.
- Login, OTP, dan pengajuan pinjaman dibatasi lajunya per akun dan per IP (429 dengan `Retry-After`).

Endpoint, dikelompokkan:

- **Auth:** `POST /auth/register`, `/auth/otp/verify`, `/auth/otp/resend`, `/auth/login`, `/auth/biometric/challenge`, `/auth/biometric/login`, `/auth/token/refresh`, `/auth/logout`, `/auth/password/forgot`, `/auth/password/reset`
- **Profil dan KYC:** `GET /me`, `POST /me/biometric`, `PUT /me/push-token`, `PUT /me/bank-account`, `POST /kyc/files`, `POST /kyc/submissions`, `GET /kyc/status`
- **Pinjaman:** `GET /dashboard`, `GET /loan-products/current`, `POST /loans/simulations`, `POST /loans/confirmation-otp`, `POST /loans`, `GET /loans`, `GET /loans/:id`, `GET /loans/:id/installments`
- **Pembayaran:** `POST /installments/:id/payments`, `GET /payments/:id`, dan `POST /webhooks/payment` (diverifikasi lewat tanda tangan, bukan token)
- **Notifikasi:** `GET /notifications`, `PATCH /notifications/:id/read`

Decision engine tidak punya endpoint publik. Ia berjalan dari event di broker.

### Alur pengajuan pinjaman

`POST /loans` dijawab 202 begitu data tersimpan. Keputusan kredit dihitung belakangan, supaya user tidak menunggu proses scoring yang bisa lambat.

```mermaid
sequenceDiagram
    participant U as Mobile app
    participant A as API (Loan)
    participant D as Database
    participant E as Decision engine
    participant N as Notification

    U->>A: POST /loans (Idempotency-Key)
    A->>D: cek pinjaman aktif + simpan SUBMITTED
    A-->>U: 202 SUBMITTED
    A--)E: event loan.submitted
    E->>D: simpan keputusan
    E--)N: kirim hasil
    Note over N: email, SMS, push
    Note over D,E: Bila APPROVED: cairkan dana,<br/>buat jadwal cicilan, status ACTIVE
    U->>A: GET /loans/:id
    A-->>U: 200 status akhir
```

Sebelum ada data yang tersimpan, API memeriksa tiga hal berurutan: KYC sudah lolos (kalau belum, 403 `KYC_REQUIRED`), nominal dan tenor masih dalam batas produk (422), dan tidak ada pinjaman aktif (409 `ACTIVE_LOAN_EXISTS`). Pengecekan terakhir dan penyimpanan dilakukan dalam satu transaksi. Kalau dua request masuk bersamaan, unique partial index yang menggagalkan salah satunya. App lalu membaca hasil lewat polling `GET /loans/:id` atau saat push masuk.

### Status pinjaman

Pinjaman hanya bergerak satu arah. Hanya status akhir `REJECTED` atau `PAID_OFF` yang membuka pengajuan baru.

```mermaid
stateDiagram-v2
    [*] --> SUBMITTED: POST /loans
    SUBMITTED --> PROCESSING: event diterima
    PROCESSING --> APPROVED: lolos penilaian
    PROCESSING --> REJECTED: tidak lolos
    APPROVED --> ACTIVE: dana cair
    ACTIVE --> PAID_OFF: cicilan lunas
    REJECTED --> [*]
    PAID_OFF --> [*]
```

### Contoh request dan response

`POST /loans/simulations`

```json
// request
{ "amount": 12000000, "tenor_months": 12 }
// 200
{ "amount": 12000000, "tenor_months": 12, "interest_total": 2160000, "admin_fee": 0, "total_payable": 14160000, "monthly_installment": 1180000 }
```

`POST /loans` (header `Idempotency-Key: 7c9e...`)

```json
// request
{ "amount": 12000000, "tenor_months": 12, "bank_account_id": "ba_21d0", "confirmation": { "method": "OTP", "code": "482913" } }
// 202
{ "loan_id": "ln_93ab", "status": "SUBMITTED", "submitted_at": "2026-12-14T03:40:00Z" }
// 409, bila masih ada pinjaman aktif
{ "error": { "code": "ACTIVE_LOAN_EXISTS", "message": "Masih ada pinjaman yang belum lunas", "request_id": "req_5d7e" } }
```

`GET /dashboard`

```json
{ "outstanding_debt": 9440000, "current_bill": { "installment_id": "in_77c1", "due_date": "2026-12-25", "amount": 1180000, "status": "UNPAID" }, "active_loan_id": "ln_93ab", "can_apply": false, "can_apply_reason": "ACTIVE_LOAN_EXISTS" }
```

### Kode error yang dipakai

- `401 UNAUTHENTICATED`: token hilang, kedaluwarsa, atau dicabut
- `403 KYC_REQUIRED`: user belum lolos KYC
- `409 ACTIVE_LOAN_EXISTS`: masih ada pinjaman aktif
- `409 IDEMPOTENCY_CONFLICT`: `Idempotency-Key` sama tapi isi request berbeda
- `422 AMOUNT_OUT_OF_RANGE` dan `422 TENOR_OUT_OF_RANGE`: di luar batas produk
- `422 OTP_INVALID`: OTP salah, kedaluwarsa, atau sudah dipakai
- `429 TOO_MANY_REQUESTS`: batas laju terlampaui
- `502 UPSTREAM_UNAVAILABLE`: layanan eksternal tidak merespons, aman diulang

---

## 4. Perilaku layar

Validasi di app hanya untuk umpan balik cepat, server tetap memvalidasi ulang semuanya. Angka seperti durasi OTP dan jumlah percobaan di bawah ini masih nilai awal dan bisa disetel.

### Perilaku umum

Setiap layar punya empat state: loading (skeleton), konten, kosong, dan error dengan tombol Coba lagi. Pesan error tidak menampilkan kode teknis, hanya `request_id` kecil supaya bisa dilaporkan ke CS. Token akses diperbarui otomatis oleh interceptor, dan kalau refresh gagal, sesi dihapus dan user diarahkan ke Login dengan pesan "Sesi berakhir, silakan masuk lagi".

Beberapa aturan lain yang berlaku di semua layar:

- Setelah 5 menit di background, app terkunci dan meminta biometrik atau password.
- Token disimpan di Keychain (iOS) atau Keystore (Android).
- Layar KTP, selfie, rekening, dan pembayaran memblokir screenshot dan perekaman layar.
- Tombol yang mengirim data dinonaktifkan sampai respons datang. Kalau jaringan putus, request aman diulang karena memakai `Idempotency-Key`.
- Tombol Back di layar hasil (S08, S13) membawa user ke Beranda, bukan ke layar pengisian sebelumnya.

### Registrasi dan KYC (S04 sampai S08)

**Registrasi (S04).** Field-nya nama lengkap (3 sampai 100 karakter), email, telepon (08 atau +62, dinormalkan ke +62), password (minimal 8 karakter, ada huruf dan angka), ulangi password, dan centang syarat serta kebijakan privasi. Tombol Daftar baru aktif kalau semuanya valid. Kalau email atau telepon sudah terdaftar, pesannya muncul di bawah kolom dengan tautan ke Login.

**OTP (S05).** Ada dua kolom 6 digit, untuk email dan telepon, dengan hitung mundur 5 menit. Kirim ulang baru aktif setelah 60 detik, dan lima kali salah mengunci OTP selama 15 menit.

**Foto KTP (S06).** Kamera dengan bingkai KTP. App memeriksa buram dan silau sebelum memperbolehkan jepret, lalu foto dikompres di bawah 5 MB. Hasil OCR mengisi NIK dan nama untuk dikonfirmasi user. Kalau OCR gagal, NIK diisi manual. Kalau izin kamera ditolak, tampil penjelasan dan tombol ke pengaturan.

**Selfie (S07).** Kamera depan dengan liveness check (kedip atau tengok), tiga kali percobaan per sesi. Kalau tiga kali gagal, user disarankan mencari tempat yang lebih terang.

**Hasil KYC (S08).** Status Diproses, Lolos, atau Gagal beserta alasannya. App polling `GET /kyc/status` tiap 3 detik, maksimal 60 detik. Setelah itu muncul pesan "Kami akan mengabari lewat notifikasi" dan tombol ke Beranda. Kalau gagal, user ditawari mengulang S06 atau S07.

### Akses akun (S01, S03, S19)

Splash mengecek versi minimum app dan sesi. Versi terlalu lama memunculkan dialog wajib perbarui. Di Login, tombol biometrik hanya muncul kalau perangkat mendukung dan biometrik sudah diaktifkan. Salah password lima kali mengunci akun sementara, dan biometrik gagal tiga kali mengembalikan user ke form password.

Di Lupa password (S19), pesan yang tampil selalu sama baik akun ada maupun tidak, supaya akun orang lain tidak bisa ditebak. Setelah reset, semua sesi lama dicabut.

### Beranda dan pinjaman (S09 sampai S14)

**Beranda (S09)** menampilkan kartu sisa hutang, kartu tagihan bulan ini (nominal, jatuh tempo, tombol Bayar), tombol Ajukan, dan ikon notifikasi dengan badge. Kondisi tombol dan banner tergantung status user, lihat tabel di bawah.

**Simulasi (S10).** Nominal lewat slider atau kolom isian (kelipatan Rp100.000, maksimal Rp12.000.000), tenor 1, 3, 6, 9, atau 12 bulan. Ringkasan cicilan dihitung ulang setelah jeda 400 ms supaya tidak menembak API tiap ketukan. Nominal yang melewati batas dikoreksi otomatis dengan pesan di bawah kolom.

**Pengajuan (S11)** menampilkan ringkasan (nominal, tenor, bunga, biaya, total, cicilan), rekening pencairan, dan centang persetujuan perjanjian. Saat Ajukan ditekan, app meminta OTP konfirmasi, lalu memanggil `POST /loans` dengan `Idempotency-Key` yang dibuat sekali per kunjungan layar. Kalau 409 `ACTIVE_LOAN_EXISTS`, tampil dialog dan user kembali ke Beranda. Kalau nama pemilik rekening tidak cocok dengan KTP, user diminta memakai rekening lain.

**Diproses (S12).** Polling `GET /loans/:id` tiap 5 detik, atau langsung bergerak begitu push masuk. Menutup app tidak membatalkan proses.

**Hasil (S13).** Kalau disetujui, tampil nominal, tanggal pencairan, dan cicilan pertama. Kalau ditolak, tampil alasan umum tanpa detail skor, plus penjelasan bahwa user bisa mengajukan lagi. Bila pencairan tertunda, labelnya "Dana sedang dicairkan".

**Detail pinjaman (S14)** menampilkan progres cicilan, sisa hutang, dan jadwal dengan status UNPAID, PAID, atau OVERDUE. Cicilan OVERDUE ditandai merah dan dipindah ke atas.

Kondisi tombol Ajukan dan banner di Beranda:

| Kondisi user | Kartu hutang | Tombol Ajukan | Banner |
| --- | --- | --- | --- |
| KYC belum lengkap | Disembunyikan | Nonaktif, teks "Lengkapi verifikasi" menuju langkah terakhir | "Selesaikan verifikasi identitas" |
| KYC sedang diproses | Disembunyikan | Nonaktif | "Verifikasi sedang diproses" |
| KYC lolos, belum pernah meminjam | Rp0 | Aktif | Tidak ada |
| SUBMITTED atau PROCESSING | Rp0 | Nonaktif | "Pengajuan sedang diproses", ketuk menuju S12 |
| APPROVED | Rp0 | Nonaktif | "Pinjaman disetujui, dana sedang dicairkan" |
| ACTIVE | Sisa hutang dan tagihan bulan ini | Nonaktif | Tagihan jatuh tempo; merah bila OVERDUE |
| Terakhir REJECTED | Rp0 | Aktif | "Pengajuan terakhir ditolak", ketuk menuju S13 |
| PAID_OFF | Rp0 | Aktif | "Pinjaman Anda sudah lunas" |

### Pembayaran dan layar pendukung (S15 sampai S18)

**Bayar tagihan (S15).** User memilih bank virtual account, lalu melihat nominal, nomor VA (ada tombol salin), dan batas waktu bayar. Pembayaran dibuat lewat `POST /installments/:id/payments`, statusnya dipantau lewat polling, dan setelah sukses user melihat bukti lalu kembali ke S14. Kalau VA kedaluwarsa, ada tombol Buat VA baru. Pembayaran sebagian tidak didukung di versi awal.

**Riwayat (S16)** menampilkan daftar pinjaman dan pembayaran dengan paginasi cursor. **Profil (S17)** menampilkan data diri (NIK di-mask), toggle biometrik yang meminta password dulu sebelum aktif, ganti password, dan keluar. **Notifikasi (S18)** menandai pesan terbaca saat diketuk dan membuka layar terkait lewat deep link. Kalau app sedang tertutup, push membuka layar yang sama setelah biometrik.

---

## 5. Keamanan dan pengujian

Risiko terbesar ada dua: data identitas dan keuangan yang bocor, dan aturan satu pinjaman aktif yang bisa ditembus. Sebagian besar keputusan keamanan di bawah mengarah ke dua hal itu.

### Keamanan

- KTP, selfie, NIK, dan nomor rekening dienkripsi saat disimpan. Akses file lewat URL bertanda tangan berumur pendek, dan setiap akses masuk audit log.
- Password di-hash dengan argon2id. OTP hanya disimpan sebagai hash dan cepat kedaluwarsa.
- Biometrik memakai pasangan kunci di secure enclave perangkat. Server hanya menyimpan public key dan memverifikasi tanda tangan atas challenge sekali pakai.
- Webhook pembayaran diverifikasi tanda tangannya dan diproses secara idempoten.
- Di sisi app: certificate pinning, peringatan di perangkat root atau jailbreak, dan pemblokiran screenshot di layar sensitif.
- Pengelolaan data pribadi perlu ditinjau tim legal terhadap UU Pelindungan Data Pribadi (UU No. 27 Tahun 2022) dan ketentuan OJK untuk pinjaman online.

### Target non-functional (usulan awal)

Ketersediaan API 99,9% per bulan. Endpoint baca p95 di bawah 500 ms, `POST /loans` (balasan 202) p95 di bawah 1 detik, dan keputusan kredit selesai di bawah 60 detik pada p95. Untuk pemulihan data, RPO 15 menit dan RTO 1 jam. Backend dibuat stateless supaya instance bisa ditambah tanpa mengubah kode.

### Skenario uji utama

Yang paling penting diuji adalah aturan pinjamannya, bukan semua layar:

- **T01** Registrasi dengan email yang sudah terdaftar: ditolak, akun tidak dobel.
- **T02** OTP salah 5 kali: OTP terkunci 15 menit.
- **T03** Ajukan Rp12.000.001: 422 `AMOUNT_OUT_OF_RANGE`, tidak ada data tersimpan.
- **T04** Ajukan tenor 13 bulan: 422 `TENOR_OUT_OF_RANGE`.
- **T05** Ajukan Rp12.000.000 tenor 12 bulan: status SUBMITTED, cicilan Rp1.180.000 sesuai asumsi bunga.
- **T06** Ajukan saat ada pinjaman PROCESSING: 409 `ACTIVE_LOAN_EXISTS`, dan tombol Ajukan nonaktif di Beranda.
- **T07** Dua `POST /loans` bersamaan dari satu akun: hanya satu pinjaman tersimpan.
- **T08** `POST /loans` diulang dengan `Idempotency-Key` sama: respons sama, tidak ada pinjaman baru.
- **T09** Pinjaman APPROVED: email dan SMS terkirim, status ACTIVE, 12 cicilan terbentuk.
- **T10** Pinjaman REJECTED atau cicilan terakhir lunas: tombol Ajukan aktif lagi.
- **T11** Webhook pembayaran terkirim dua kali: cicilan hanya terbayar sekali.
- **T12** Pengiriman email gagal: diulang sesuai kebijakan retry, SMS dan push tetap terkirim.

### Yang perlu dikonfirmasi ke PT. XYZ

- Suku bunga, biaya admin, dan denda keterlambatan per produk.
- Nominal minimum pinjaman dan kelipatannya.
- Apakah penilaian kredit sepenuhnya otomatis, atau ada tinjauan manual untuk kasus tertentu.
- Penyedia e-KYC, biro kredit, payment gateway, dan SMS yang akan dipakai.
