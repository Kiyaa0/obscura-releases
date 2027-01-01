# Kebijakan Privasi — Obscura

> *"Tertutup, seperti ruang gelapnya."*

Obscura dibangun untuk bekerja **100% lokal di perangkat (offline-first)**.

## Ringkasan Singkat
- **Tidak ada server backend:** Obscura tidak memiliki server sendiri, tidak memerlukan akun, dan tidak mengirim dokumenmu ke mana pun.
- **Tidak ada iklan atau pelacak:** Nol SDK analytics, nol telemetri, nol crash reporting cloud.
- **Tidak ada backup cloud otomatis:** `allowBackup="false"` dan seluruh folder dokumen, database, serta preferensi dikecualikan dari backup remote di `backup_rules.xml`.

## Izin yang Digunakan
| Izin | Kapan Dipakai |
| :--- | :--- |
| `INTERNET` | **Hanya** saat kamu membuka tab **Plugin** (pembaruan katalog otomatis di foreground), menekan **Pasang / Perbarui**, atau menekan **Cek Pembaruan Obscura** di Pengaturan. Tidak pernah berjalan di latar belakang saat aplikasi tertutup. |
| `REQUEST_INSTALL_PACKAGES` | **Hanya** untuk memasang plugin APK standar (seperti `OCR`) yang sudah diverifikasi SHA-256 & tanda tangannya. |
| `id.obscura.permission.PLUGIN_IPC` | Izin `protectionLevel="signature"` agar hanya APK yang ditandatangani dengan keystore Obscura yang sama yang dapat berkomunikasi dengan Core. |

## Penyimpanan Dokumen & Ekspor
- Semua hasil pindaian & PDF disimpan secara privat di penyimpanan internal aplikasi kecuali kamu secara eksplisit mengekspornya ke `Documents/Obscura`, `Pictures/Obscura`, atau membagikannya lewat Android Share Sheet.
- Setiap plugin opsional berjalan lokal; khusus plugin **AI Assistant (BYOK)** hanya terhubung ke endpoint API pilihanmu memakai API key milikmu sendiri ketika kamu menekan kirim.

## Verifikasi & Kode Sumber
Seluruh kode sumber dirilis di bawah lisensi **GNU GPL v3.0** (lihat [`LICENSE`](./LICENSE)).
