# Changelog

Semua perubahan penting pada proyek **`@ardianryan/dapodik-sdk`** akan didokumentasikan di file ini.

Format changelog ini mengacu pada [Keep a Changelog](https://keepachangelog.com/id-ID/1.1.0/), dan proyek ini mematuhi [Semantic Versioning](https://semver.org/lang/id/).

---

## [1.3.0] - 2026-12-31

### Ditambahkan
- **`postNilaiBatch(rows, options?)`**: Pengiriman nilai e-Rapor secara batch/chunked (`chunkSize` default 50, `concurrency` default 2, `retries` default 2, callback `onProgress`) untuk mempercepat sinkronisasi ke WebService Dapodik `5774`.

---

## [1.2.1] - 2026-12-30

### Keamanan (Security)
- **Menutup seluruh temuan `npm audit` (0 vulnerabilities)**:
  - Upgrade `vitest` dari `^3.2.7` ke `^5.1.2` untuk mengatasi advisory pada `@vitest/mocker` dan `tinypool`.
  - Perbaikan versi `esbuild` melalui `npm audit fix`.

### Diubah & Ditingkatkan
- **Pembaruan Dependensi**:
  - `@types/node` ke `26.6.12`.
  - `tsx` ke `4.23.18`.
  - `vitest` ke `^5.1.2`.
- Build dan seluruh `13/13` unit test lulus 100%.

---

## [1.2.0] - 2026-10-15

### Diubah & Ditingkatkan
- **Migrasi ke GitHub Packages (`npm.pkg.github.com`)**:
  - Scope paket dialihkan ke `@ardianryan/dapodik-sdk` agar terintegrasi penuh secara native dengan GitHub Packages.
  - Alur CI/CD rilis (`publish.yml`) kini menggunakan token bawaan GitHub Actions (`secrets.GITHUB_TOKEN`) dengan izin `packages: write`, mengeliminasi kebutuhan secret eksternal (`NPM_TOKEN`) dan meniadakan risiko kebocoran maupun kerumitan rotasi PAT.
- **Pembaruan Dependensi (*Dependencies Update*)**:
  - Update `@types/node` ke `^26.6.5`.
  - Update `tsx` ke `^4.23.15`.
  - Update `tsup` ke `^8.5.1`.
  - Pinning stabil `typescript` ke `^5.9.3` dan `vitest` ke `^3.2.7` demi stabilitas penuh pada Node.js 18, 20, dan 22.
- **Peningkatan Keamanan (Security Hardening)**:
  - Pembersihan total terhadap berkas workflow eksternal tidak resmi.
- **Pembaruan Dokumentasi**:
  - Panduan instalasi berbasis registry GitHub Packages dan konfigurasi `.npmrc`.

## [1.1.0] - 2026-09-08

### Ditambahkan
- **Dukungan Endpoint Resmi `/getPrasarana`**:
  - Tipe data TypeScript `DapodikPrasarana`, `DapodikBangunan`, dan `DapodikRuang`.
  - Method `getPrasarana(params?)` dan alias `prasarana(params?)`.
  - Auto-paginator `fetchAllPrasarana(options)` dan Async Generator stream `iteratePrasarana(limit)`.
  - Unit tests Vitest lulus 100%.

## [1.0.0] - 2026-08-30

### Ditambahkan
- **Inisialisasi Project**: Setup SDK TypeScript modern dengan dukungan dual build **ES Module (ESM)** dan **CommonJS (CJS)** via `tsup`.
- **DapodikClient Core**:
  - Implementasi komunikasi HTTP berbasis *native fetch* (zero external HTTP dependencies) dengan integrasi `AbortController` timeout (default 30 detik).
  - Autentikasi otomatis menggunakan header `Authorization: Bearer <token>` dan query parameter `npsn`.
  - Normalisasi otomatis respons envelope Dapodik (array, wrapped `data`, dan single object `rows`).
- **Dukungan Endpoint Resmi (GET)**:
  - `getSekolah(params?)`: Penarikan profil & izin operasional sekolah (termasuk parameter `semester_id`).
  - `getPengguna(params?)`: Penarikan akun operator/pengguna Dapodik.
  - `getGtk(params?)`: Penarikan data Guru dan Tenaga Kependidikan (GTK).
  - `getRombonganBelajar(params)`: Penarikan data rombongan belajar (kelas) dengan skema bersarang (*nested relations*: `anggota_rombel` dan `pembelajaran`).
  - `getPesertaDidik(params?)`: Penarikan data siswa/peserta didik lengkap.
  - `getMataPelajaran(params?)`: Penarikan data referensi mata pelajaran nasional.
  - `getMatevNilai(params?)`: Penarikan data mata evaluasi nilai.
  - `getAnggotaRombel(params)` & `getPembelajaran(params)`: Endpoint fallback untuk instalasi khusus.
- **Dukungan Operasi Tulis (POST)**:
  - `post(endpoint, body, params)`: Generic HTTP POST handler.
  - `postMatevRapor(body, params)`: Pengiriman data mata evaluasi rapor.
  - `postNilai(body, params)`: Pengiriman data nilai rapor ke tabel `rapor`.
- **Fitur Auto-Pagination & Streaming**:
  - `fetchAllPesertaDidik(options)`: Penarikan otomatis seluruh data siswa tanpa perlu manual looping.
  - `fetchAllGtk(options)`: Penarikan otomatis seluruh data PTK.
  - `iteratePesertaDidik(limit)` & `iterateGtk(limit)`: Async Generator untuk streaming data batch per-halaman.
- **Kompatibilitas Sintaks PHP**:
  - Class factory `Dapodik` (`new Dapodik(host, port).api(token, npsn)`).
  - Method aliases: `sekolah()`, `pd()`, `gtk()`, `rombel()`, `pengguna()`, `mataPelajaran()`, `matevNilai()`.
- **Error Handling Terstruktur**:
  - Hierarki error: `DapodikError`, `DapodikAuthError`, `DapodikConnectionError`, `DapodikHttpError`.
- **Pengujian & CI/CD**:
  - 12 unit tests berbasis `vitest` dengan 100% kelulusan.
  - Workflow GitHub Actions untuk CI (uji otomatis) dan rilis publikasi otomatis ke npmjs.
