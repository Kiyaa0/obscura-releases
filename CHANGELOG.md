# Changelog

## v1.0.1
- **Fix Kritis Plugin:** Repackage class R8 Obscura Core (`-repackageclasses 'id.obscura.app.r8'`) agar tidak bentrok dengan nama class pendek di APK plugin saat verifikasi native ART (`dex2oat` / `artd`) — memperbaiki error `Verifier rejected class ...` di seluruh 10 plugin dinamis.
- **Hardening Runtime:** Gunakan `ChildFirstDexClassLoader` di `DynamicPluginManager` sebagai isolasi tambahan lintas `DexClassLoader`.
- **Observability:** Tambahkan `Log.e("ObscuraPlugin", ...)` di `PluginHostActivity` agar stack trace error plugin selalu tercatat di `logcat`.

## v1.0.0
- **Core:** Rilis stabil pertama **Obscura v1.0.0**.
- **Fix Kritis:** Tambah izin `android.permission.USE_BIOMETRIC` dan guard `BiometricPrompt.authenticate()` agar Kunci Ruang Gelap (Biometrik / PIN) tidak crash saat launch.
- **Fix UI:** Perbaiki label ukuran plugin (`88 KB`) agar tidak terpotong/pecah baris pada judul plugin panjang di Plugin Hub.
- **Fix Copy:** Perbaiki teks `100%%` menjadi `100%` di layar beranda.
- **Catalog:** Arahkan tautan rilis di `index.json` ke `Kiyaa0/obscura-releases`.
- **Plugins:** Seluruh **11 plugin modular** disinkronkan ke rilis `v1.0.0` di `Kiyaa0/obscura-plugins`.

## v0.5.0
- **Core:** Tambah preset kompres JPG target ukuran (`Asli`, `< 200 KB`, `< 500 KB`, `< 1 MB`) saat ekspor dari halaman pindai/gambar.
- **Core:** Tambah tag dokumen ringan (`#Identitas`, `#Kerja`, `#Kuliah`, `#Struk`) & filter tag di Home.
- **Core:** Lazy thumbnail tanpa batas 24 halaman + dialog **Lompat ke halaman…** di `PdfViewerScreen`.
- **Core:** Tambah tombol manual **Cek Pembaruan Obscura** di Pengaturan.
- **Repo:** Tambah lisensi resmi **GNU GPL v3.0**, `PRIVACY.md`, `CHANGELOG.md`, dan perbarui `README.md`.

## v0.4.2
- **UX:** Pilihan format ekspor setelah foto (`PDF` / `JPG` / `PNG`) + konfirmasi buang draft.
- **Home:** Urutkan (`Terbaru` / `A–Z` / `Terbesar`), multi-select (`Bagikan` / `Gabung` / `Hapus`), dan auto-refresh di `ON_RESUME`.
- **Viewer:** Shortcut chip plugin langsung dari PDF yang sedang dibuka.
- **Tools:** Simpan riwayat *Terakhir Dipakai* di `SharedPreferences`.
- **Plugin Hub:** Status jelas (`Perbarui Obscura`, `Beda Tanda Tangan`, `Segera Hadir`) & pesan error detail.

## v0.4.1
- **Fix Kritis Plugin:** Ganti callback `Function1` di `ObscuraPluginHost.pickFiles` dengan interface kontrak murni `ObscuraFilePickerCallback` (`contractVersion = 2`) agar kebal terhadap obfuscation R8 lintas `DexClassLoader`.

## v0.4.0
- Redesign penuh sistem visual **Darkroom Pinhole** di seluruh layar & layar *Status Sistem*.

## v0.3.0
- Dukungan dynamic in-app plugins via `DexClassLoader` (`PluginHostActivity` + `DynamicPluginManager`), optimasi ukuran APK Core, dan penamaan APK rilis `obscura-*.apk`.
