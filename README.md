<div align="center">
  <img src="./assets/obscura-logo.svg" width="104" height="104" alt="Obscura Logo" />
  <h1>Obscura</h1>
  <p><em>"Dari gelap, jadi jelas."</em></p>
  <p>
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-GPLv3-FFD27A.svg?style=flat-square&labelColor=14161A" alt="License: GPL v3" /></a>
    <img src="https://img.shields.io/badge/Platform-Android%208.0%2B-F5F1E8.svg?style=flat-square&labelColor=14161A" alt="Android 8.0+" />
    <img src="https://img.shields.io/badge/Offline-100%25%20Lokal-81C784.svg?style=flat-square&labelColor=14161A" alt="100% Offline" />
  </p>
</div>

Aplikasi pemindai dokumen & suite PDF modular Android — **100% offline/on-device**, antarmuka *dark-first*, APK Core yang ringan, dan **11 plugin opsional** yang dapat dipasang langsung dari dalam aplikasi.

---

## Pratinjau Aplikasi

> *Ilustrasi pratinjau antarmuka Obscura menggunakan data contoh fiktif (bebas informasi pribadi).*

| Ruang Gelap (Home) | Alat (Tools) | Plugin Hub | Penampil PDF |
| :---: | :---: | :---: | :---: |
| <img src="./assets/screenshots/home.png" width="210" alt="Obscura Home" /> | <img src="./assets/screenshots/tools.png" width="210" alt="Obscura Tools" /> | <img src="./assets/screenshots/plugins.png" width="210" alt="Obscura Plugin Hub" /> | <img src="./assets/screenshots/viewer.png" width="210" alt="Obscura PDF Viewer" /> |

---

## Prinsip Inti
- **Tertutup, seperti ruang gelapnya:** Nol server backend, nol akun, nol iklan, nol analytics/telemetri.
- **Core tetap ringan:** Fitur esensial ada di `:app`; mesin berat hidup di APK plugin opsional.
- **Jaringan hanya saat diminta:** `INTERNET` dan `REQUEST_INSTALL_PACKAGES` hanya dipicu oleh aksi manual di **Plugin Hub** atau tombol **Cek Pembaruan** di Pengaturan.
- **Terverifikasi:** Setiap unduhan plugin dicek **SHA-256** terhadap `index.json`; komunikasi IPC dilindungi `protectionLevel="signature"` dan kontrak ABI `ObscuraFilePickerCallback` (`contractVersion = 2`) yang kebal R8.

## Ekosistem Plugin (`Kiyaa0/obscura-plugins`)

Katalog plugin publik di-host di [`Kiyaa0/obscura-plugins`](https://github.com/Kiyaa0/obscura-plugins):

| Plugin | Paket | Pengiriman | Fitur |
| :--- | :--- | :--- | :--- |
| **PDF Tools** | `id.obscura.plugin.pdftools` | Dynamic | Gabung, Pisah, dan Kompres PDF |
| **PDF Security** | `id.obscura.plugin.security` | Dynamic | Kunci AES-256, Buka Kunci, Watermark, Metadata, **Tanda Tangan Tersimpan**, & **Sensor Permanen** |
| **OCR** | `id.obscura.plugin.ocr` | APK (Universal) | Ekstrak teks & Searchable PDF (ML Kit) |
| **Convert** | `id.obscura.plugin.convert` | Dynamic | TXT, Markdown, HTML, DOCX → PDF |
| **Annotate & Forms** | `id.obscura.plugin.annotate` | Dynamic | Highlight, catatan formulir, & stempel centang |
| **Media & EXIF** | `id.obscura.plugin.media` | Dynamic | Hapus EXIF/GPS, konversi batch JPG/PNG/WebP, & **Video → GIF** |
| **QR & Barcode** | `id.obscura.plugin.barcode` | Dynamic | Pindai QR/Barcode dari gambar/PDF & buat QR Code (termasuk Wi-Fi) |
| **Archive ZIP** | `id.obscura.plugin.archive` | Dynamic | Gabung & ekstrak ZIP aman (anti Zip-Slip) |
| **AI Assistant (BYOK)** | `id.obscura.plugin.ai` | Dynamic | Ringkas & tanya dokumen pakai API key milikmu sendiri |
| **Penjernih Papan Tulis** | `id.obscura.plugin.whiteboard` | Dynamic | Hapus bayangan lampu, putihkan latar kertas kusut, & pertajam tinta |
| **Inspektor Metadata & Hash** | `id.obscura.plugin.inspector` | Dynamic | Audit EXIF/GPS foto, baca metadata PDF, & verifikasi SHA-256 / MD5 |

## Cara Pasang & Update
1. Unduh APK **Obscura** terbaru dari **[GitHub Releases](https://github.com/Kiyaa0/obscura-releases/releases/latest)** (tersedia `arm64-v8a`, `armeabi-v7a`, dan `universal`).
2. *(Opsional)* Tambahkan repo `https://github.com/Kiyaa0/obscura-releases` ke **Obtainium** untuk pembaruan aplikasi Core otomatis.
3. Buka tab **Plugin → Muat Katalog**, lalu pasang hanya modul yang kamu butuhkan.

## Build & Test

```bash
./gradlew testDebugUnitTest
./gradlew :app:assembleRelease
```

### Signing Keystore (GitHub Actions Secrets)
Core dan seluruh plugin wajib ditandatangani dengan keystore yang sama:
- `KEYSTORE_BASE64`
- `KEYSTORE_PASSWORD`
- `KEY_ALIAS`
- `KEY_PASSWORD`

## Lisensi & Privasi
- Lisensi: **[GNU GPL v3.0](./LICENSE)** — bebas dipakai, diaudit, dan dimodifikasi selama tetap terbuka di bawah GPL-3.0.
- Kebijakan Privasi: lihat [`PRIVACY.md`](./PRIVACY.md).
- Riwayat perubahan: lihat [`CHANGELOG.md`](./CHANGELOG.md).
