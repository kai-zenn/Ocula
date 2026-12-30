# Ocula — TRASPAC Competition 2027 (Web/Mobile Apps)

Ocula adalah aplikasi pembelajaran Android berbasis eye-gaze untuk siswa dengan keterbatasan anggota gerak atas. Siswa menavigasi materi, membaca PDF, dan mengerjakan kuis dengan kursor tatapan dan dwell selection. Guru mengelola ruang belajar, materi, lampiran, dan kuis lewat aplikasi yang sama.

Repositori ini adalah pintu masuk untuk juri. Kode sumber ada di dua repositori terpisah agar konfigurasi Gradle dan modul Go masing-masing tetap berdiri sendiri.

## Daftar Isi

- [Peta repositori](#peta-repositori)
- [Tautan dan akun demo](#tautan-dan-akun-demo)
- [Panduan uji cepat untuk juri](#panduan-uji-cepat-untuk-juri)
- [Ocula-App (Android)](#ocula-app-android)
- [Ocula-Backend (API)](#ocula-backend-api)
- [Menjalankan end-to-end secara lokal](#menjalankan-end-to-end-secara-lokal)
- [Keamanan](#keamanan)
- [Pemecahan masalah](#pemecahan-masalah)
- [Batasan rilis demo](#batasan-rilis-demo)

## Peta repositori

| Repositori | Isi | Acuan | Teknologi |
|---|---|---|---|
| [Ocula](https://github.com/kai-zenn/Ocula) (repo ini) | Dokumentasi, tautan, dan panduan | `main` | Markdown |
| [Ocula-App](https://github.com/kai-zenn/Ocula-App) | Aplikasi Android untuk guru dan siswa | Tag `v1.0.0-demo`. Pengembangan di `feature/eyedid-integration` | Kotlin, Jetpack Compose, AGP 9.x, Eyedid SDK |
| [Ocula-Backend](https://github.com/kai-zenn/Ocula-Backend) | REST API, autentikasi, database, lampiran, konversi dokumen | Branch `deploy/demo-backend` (aktif di Render) | Go 1.26, Gin, PostgreSQL, Neon Object Storage, Gotenberg |

flowchart TB
    subgraph Client["Android · Ocula-App"]
        APP["Jetpack Compose<br/>Bearer token"]
    end

    subgraph Render["Render · Ocula-Backend (Go + Gin)"]
        direction TB
        MW["Router & middleware<br/>auth · role · rate limit"]
        H["Handler + DTO"]
        U["Usecase<br/>aturan bisnis"]
        RP["Repository"]
        FS["File storage<br/>driver S3"]
        DC["Document converter"]
        MW --> H --> U
        U --> RP
        U --> FS
        U --> DC
    end

    subgraph Neon["Neon"]
        PG[("PostgreSQL")]
        OS[("Object Storage<br/>S3-compatible")]
    end

    GB["Gotenberg<br/>DOCX / PPTX → PDF"]

    APP -->|HTTPS · /api/v1| MW
    RP --> PG
    FS --> OS
    DC -->|multipart| GB

## Tautan dan akun demo

| Kebutuhan | Tautan / nilai |
|---|---|
| APK demo juri (mode `mock`) | [LINK_GITHUB_RELEASE]  (lampiran: `OculaDemo-juri.apk`) |
| Video demo (alur dan eye-gaze asli) | [LINK_YOUTUBE_UNLISTED] |
| Pitch deck (PDF) | [LINK_PITCH_DECK] |
| Backend live | https://ocula-backend-nwl4.onrender.com |
| Cek kesiapan backend | https://ocula-backend-nwl4.onrender.com/readyz |

Akun demo di server live:

| Peran | Login |
|---|---|
| Guru | Email `teacher@example.test`, password [PASSWORD_GURU] |
| Siswa | Kode `STU-0001`, PIN [PIN_SISWA] |

## Panduan uji cepat untuk juri

Perkiraan waktu: 5–10 menit. Tidak perlu membangun kode atau menjalankan Docker.

**1. Bangunkan backend.** Server gratis di Render bisa tidur. Buka https://ocula-backend-nwl4.onrender.com/readyz dan tunggu sampai ada respons sukses. Kunjungan pertama setelah tidur bisa memakan waktu beberapa puluh detik.

**2. Pasang APK juri.**
1. Unduh `OculaDemo-juri.apk` dari GitHub Release `v1.0.0-demo` di repo Ocula-App.
2. Gunakan perangkat Android 11 (API 30) atau lebih baru.
3. Izinkan instalasi dari sumber tidak dikenal saat diminta.
4. APK ini memakai mode `mock`. Tidak perlu kamera depan atau lisensi Eyedid, dan semua elemen bisa disentuh.

**3. Uji alur guru.**
1. Masuk sebagai guru dengan `teacher@example.test`.
2. Buat atau buka Learning Space, lalu catat kode undangannya.
3. Tambahkan Subject dan Topic.
4. Buat Material dan unggah lampiran. Gunakan PDF, atau DOCX/PPTX jika konverter dokumen aktif di server. Lalu terbitkan Material.
5. Buat Quiz dan soalnya, lalu terbitkan versi kuis.

**4. Uji alur siswa.**
1. Keluar dari akun guru, lalu masuk sebagai siswa dengan kode `STU-0001` dan PIN demo.
2. Gabung ke Learning Space memakai kode dari langkah 3.
3. Buka Subject → Topic → Material, lalu buka lampiran PDF di pembaca dalam aplikasi.
4. Kerjakan kuis sampai selesai, lalu lihat skor di layar hasil. Skor ditampilkan dalam skala **dari 100 poin**.

## Ocula-App (Android)

Repositori: https://github.com/kai-zenn/Ocula-App

### Cakupan

- **Antarmuka guru dan siswa** dengan Jetpack Compose. Ada layar autentikasi terpisah, pengelolaan ruang belajar, materi, dan kuis, serta layar detail dan hasil kuis.
- **Input gaze** dengan dua sumber. `eyedid` memakai Eyedid SDK, kamera depan, dan kalibrasi. `mock` memakai sentuhan dan tidak memerlukan kamera atau lisensi.
- **Pembaca PDF dalam aplikasi.** Lampiran PDF dibuka di dalam aplikasi, tidak di aplikasi eksternal.
- **Klien REST API dan sesi terenkripsi.** Sesi login disimpan terenkripsi di perangkat.

### Dua varian APK

| Berkas | Flag build | Kegunaan | Distribusi |
|---|---|---|---|
| `OculaDemo-juri.apk` | `-PGAZE_SOURCE=mock` | Juri menguji dengan sentuhan | Publik (GitHub Release) |
| `OculaDemo-eyedid.apk` | Default (Eyedid) | Rekaman eye-gaze asli untuk video | Internal, tidak dipublikasikan karena berisi license key |

### Prasyarat

- Android Studio versi terbaru yang mendukung AGP 9.x.
- Perangkat Android 11 (API 30) atau lebih baru, atau emulator.
- Internet untuk mengunduh dependensi Gradle saat build pertama.

### Build APK juri

```bash
git clone https://github.com/kai-zenn/Ocula-App.git
cd Ocula-App
git checkout v1.0.0-demo

./gradlew assembleDebug \
  -PGAZE_SOURCE=mock \
  -POCULA_API_BASE_URL_DEBUG=https://ocula-backend-nwl4.onrender.com/
```

Hasilnya ada di `app/build/outputs/apk/debug/app-debug.apk`. Pasang ke perangkat dengan:

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Di Windows PowerShell, jalankan perintah di atas dalam satu baris, atau pakai `gradlew.bat`.

**Penting untuk APK juri:** nilai `EYEDID_LICENSE_KEY` dari `local.properties` tetap ditulis ke `BuildConfig` walaupun mode `mock`. Jadi APK juri harus dibuild tanpa key itu. Hapus baris `EYEDID_LICENSE_KEY` dari `local.properties` sebelum build, lalu periksa `app/build/generated/source/buildConfig/debug/.../BuildConfig.java` sebelum mengunggah APK.

### Build APK Eyedid (untuk video)

1. Tambahkan `EYEDID_LICENSE_KEY=<license key milik Anda>` ke `local.properties` di root proyek.
2. Build tanpa `-PGAZE_SOURCE=mock`:
   ```bash
   ./gradlew assembleDebug -POCULA_API_BASE_URL_DEBUG=https://ocula-backend-nwl4.onrender.com/
   ```
3. Jalankan di perangkat fisik dengan kamera depan. Saat siswa pertama kali masuk, selesaikan kalibrasi.

### Catatan build

- Tanpa `-POCULA_API_BASE_URL_DEBUG`, build debug mengarah ke `http://10.0.2.2:8080/`. Alamat itu hanya bisa diakses dari emulator.
- Signing config untuk build release belum ada, jadi distribusi memakai build debug.
- Branch `feature/eyedid-integration` berisi riwayat pengembangan. Kode rilis demo ada di tag `v1.0.0-demo`.

## Ocula-Backend (API)

Repositori: https://github.com/kai-zenn/Ocula-Backend (branch aktif: `deploy/demo-backend`)

### Cakupan

- **API `/api/v1`** untuk autentikasi guru dan siswa, Learning Space, kode undangan, enrollment, Subject, Topic, Material, lampiran, progres materi, serta Quiz dan attempt.
- **PostgreSQL** dengan 5 migrasi skema. Migrasi berjalan otomatis saat container `api` dinyalakan.
- **Penyimpanan file** dengan driver `local` atau S3-compatible. Demo memakai Neon Object Storage.
- **Konversi dokumen** lewat Gotenberg. Saat upload, DOCX dan PPTX dikonversi menjadi pratinjau PDF. Siswa menerima PDF tersebut.

### Struktur direktori

```text
Ocula-Backend/
├── cmd/api/                   entrypoint dan perintah serve, migrate, seed, healthcheck
├── internal/
│   ├── delivery/http/         router, handler, middleware
│   ├── usecase/               aturan bisnis dan transaksi
│   ├── repository/            akses data PostgreSQL
│   └── pkgs/
│       ├── filestorage/       driver lokal dan S3 (Neon)
│       └── documentconverter/ klien Gotenberg
├── migrations/                5 pasang migrasi up/down
├── .env.example
├── Dockerfile
├── docker-compose.yml
└── go.mod
```

### Cek server live

```bash
curl -i https://ocula-backend-nwl4.onrender.com/readyz
```

### Menjalankan secara lokal dengan Docker

**Prasyarat:** Docker dan Docker Compose. Go 1.26 hanya diperlukan jika menjalankan kode tanpa Docker.

**1. Clone dan siapkan `.env`**

```bash
git clone https://github.com/kai-zenn/Ocula-Backend.git
cd Ocula-Backend
git checkout deploy/demo-backend
cp .env.example .env
openssl rand -base64 48   # salin hasilnya ke JWT_SECRET di .env
```

**2. Isi variabel lingkungan**

| Variabel | Status | Keterangan |
|---|---|---|
| `APP_ENV` | Wajib | `development` untuk lokal. `production` menonaktifkan seed |
| `JWT_SECRET` | Wajib | Minimal 32 byte. Server menolak berjalan jika masih memakai contoh bawaan |
| `MATERIAL_STORAGE_DRIVER` | Wajib | `local` untuk disk lokal, atau `s3` untuk Neon |
| `AWS_ENDPOINT_URL_S3`, `AWS_REGION`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `MATERIAL_STORAGE_BUCKET` | Wajib jika driver `s3` | Kredensial dari Neon Console |
| `DOCUMENT_CONVERTER_URL` | Opsional | Alamat Gotenberg. Tanpa ini, DOCX dan PPTX tidak punya pratinjau PDF |
| `DOCUMENT_CONVERTER_USERNAME`, `DOCUMENT_CONVERTER_PASSWORD` | Wajib jika `DOCUMENT_CONVERTER_URL` diisi | Basic Auth Gotenberg |
| `SEED_TEACHER_PASSWORD`, `SEED_STUDENT_PIN` | Opsional | Dipakai oleh perintah seed |

**3. Jalankan**

```bash
docker compose up --build
```

- Container `db` (PostgreSQL) berjalan dan membuka port host `5433`.
- Container `api` menjalankan migrasi, lalu melayani API di port `8080`.
- Cek: `curl -i http://localhost:8080/readyz`

**4. Buat akun demo (sekali saja, bukan production)**

```bash
docker compose exec api /app/server seed
```

Perintah ini membuat satu guru (`teacher@example.test`) dan dua siswa (`STU-0001` dan `STU-0002`). Seed tidak membuat Learning Space, Subject, Material, atau Quiz. Buat semuanya lewat aplikasi sebagai guru.

**Perintah lain di dalam container**

```bash
docker compose exec api /app/server migrate up
docker compose exec api /app/server migrate down
docker compose exec api /app/server healthcheck
```

## Menjalankan end-to-end secara lokal

Setelah backend berjalan di `http://localhost:8080`, hubungkan aplikasi dengan salah satu cara berikut.

**Opsi A: emulator Android.** Alamat `10.0.2.2:8080` sudah menjadi default build debug.

```bash
cd Ocula-App
./gradlew assembleDebug -PGAZE_SOURCE=mock
```

**Opsi B: perangkat fisik di Wi-Fi yang sama.** Cari IP komputer yang menjalankan Docker, misalnya `192.168.1.15`.

```bash
cd Ocula-App
./gradlew assembleDebug \
  -PGAZE_SOURCE=mock \
  -POCULA_API_BASE_URL_DEBUG=http://192.168.1.15:8080/
```

Build debug mengizinkan HTTP tanpa TLS, jadi alamat `http://` di atas bisa dipakai. Build release tetap memakai HTTPS.

## Keamanan

- **Password dan PIN** di-hash dengan Argon2id dan salt acak 16 byte.
- **Access token** berupa JWT HS256 dengan issuer dan audience yang divalidasi. Masa berlaku default 15 menit.
- **Refresh token** dirotasi. Database hanya menyimpan hash SHA-256.
- **Otorisasi** memakai middleware role untuk grup `/teacher` dan `/student`. Usecase juga memeriksa kepemilikan resource dan enrollment.
- **Proteksi login:** rate limit per akun dan per IP, serta lockout setelah kegagalan beruntun. Penghitung ini ada di memori proses, jadi direset saat server restart.
- **Sesi di Android** disimpan dengan AES/GCM dan kunci dari Android Keystore.
- **Kunci Eyedid** tidak disimpan di repositori. APK juri dibuild tanpa `EYEDID_LICENSE_KEY`.

## Pemecahan masalah

| Gejala | Penyebab | Solusi |
|---|---|---|
| Request pertama ke Render sangat lambat atau timeout | Server gratis sedang tidur | Buka `/readyz` dan tunggu sampai merespons |
| Container `api` gagal start dengan pesan `JWT_SECRET` | Secret masih contoh atau kurang dari 32 byte | Buat secret baru dengan `openssl rand -base64 48` |
| Port `8080` atau `5433` bentrok | Port dipakai proses lain | Hentikan proses itu atau ubah port di `docker-compose.yml` |
| DOCX atau PPTX tidak punya pratinjau PDF | `DOCUMENT_CONVERTER_*` belum diisi atau file diunggah sebelum konverter aktif | Lengkapi variabel converter, lalu unggah ulang file Office |
| Akun seed tidak punya ruang belajar | Seed memang hanya membuat akun | Login sebagai guru lalu buat konten |
| Kamera tidak aktif di APK juri | APK juri memakai `mock` | Itu disengaja. Lihat video untuk eye-gaze asli |
| Peringatan keamanan saat instalasi APK | Build debug di luar Play Store | Izinkan instalasi dari sumber tidak dikenal |

## Batasan rilis demo

- **Eye-gaze dan kalibrasi** tersedia di kode, tetapi pengujian penuh di perangkat bergantung pada kamera, pencahayaan, dan license key. APK juri memakai `mock`.
- **Dwell scroll** belum termasuk rilis demo. Pada daftar yang panjang, gulir dilakukan dengan sentuhan.
- **Distribusi APK** memakai build debug karena signing config rilis belum dibuat.
- Saat meninjau backend, pastikan branch yang dibuka adalah `deploy/demo-backend`, karena itu yang berjalan di Render.
