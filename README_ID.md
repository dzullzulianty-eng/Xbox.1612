# XBOX G88 EDITION — paket integrasi mesin emulator

## Apa isi paket ini?

Paket ini menambahkan workflow GitHub Actions untuk membangun APK dari **X-OG Mobile**, yaitu port Android eksperimental berbasis mesin emulator open-source xemu. Workflow mengambil source code asli dari repositori upstream saat dijalankan, mengganti label aplikasi menjadi `XBOX G88 EDITION`, lalu membangun varian debug ARM64 dan mengunggah APK sebagai artifact.

**Penting:** ZIP ini bukan source code penuh xemu dan bukan proyek yang dapat dibuka lalu dikompilasi langsung oleh JStudio. Mesin Xbox asli menggunakan core native C/C++ dan library ARM64. Untuk baseline mesin nyata, workflow build dikerjakan oleh GitHub Actions; JStudio dapat tetap dipakai nanti untuk mengembangkan UI Java terpisah setelah integrasi dirancang.

## Cara memasang workflow lewat HP

1. Ekstrak ZIP ini di File Manager.
2. Buka repositori GitHub kamu, `XBOXsue`.
3. Masuk ke folder `.github/workflows`. Jika belum ada, buat folder tersebut.
4. Unggah file `build-xbox-g88-engine.yml` ke jalur tepat berikut di akar repositori:

   `.github/workflows/build-xbox-g88-engine.yml`

   Jangan unggah hanya isi YAML ke folder lain. Jangan menaruhnya di dalam folder `XBOX_G88_ENGINE_BOOTSTRAP`.
5. Commit perubahan.
6. Buka tab **Actions** dan pilih **Build XBOX G88 Edition (xemu Android engine)**.
7. Tekan **Run workflow**. Jika workflow tidak terlihat, muat ulang halaman Actions dan pastikan file berada di jalur yang benar.
8. Jika status workflow hijau, buka hasil run dan cari **Artifacts → XBOX-G88-ENGINE-DEBUG-APK**. Unduh ZIP artifact, ekstrak, lalu cari `XBOX_G88_EDITION_DEBUG.apk`.
9. Jika gagal, buka **Build debug APK** → log dan kirim screenshot bagian error merah. Jangan menyimpulkan APK berhasil jika tidak ada artifact.

## Batasan penting

- APK hasil workflow adalah build **debug**, bukan APK release bertanda tangan untuk Play Store.
- Aplikasi upstream saat ini menargetkan Android 10+ (API 29+) dan ABI ARM64 (`arm64-v8a`), tidak mendukung perangkat 32-bit.
- Port Android ini masih eksperimen / proof of concept. Label aplikasi diubah, tetapi package ID, emulator core, dan UI inti tetap mengikuti upstream. Ini belum menyatukan starter Java kita dengan mesin native.
- Vulkan/GPU, driver, RAM, game, serta file sistem yang sah memengaruhi kompatibilitas. Tidak ada jaminan 30 FPS pada Helio G80/G88 atau semua game.
- Workflow tidak menyertakan BIOS, MCPX ROM, image hard disk Xbox, dashboard, atau game. Pengguna perlu menyediakan file sistem dan game yang diperoleh secara legal.
- Periksa lisensi GPL dan pemberitahuan lisensi upstream sebelum memodifikasi atau mendistribusikan aplikasi. Informasi build mencatat commit source yang persis digunakan.

## Source upstream dan bukti status

Source yang diambil saat workflow berjalan: https://github.com/Ashnar2602/X-OG_Mobile

Paket ini hanya menyiapkan mekanisme build; APK belum dibangun dalam sesi pembuatan ZIP ini. Keberhasilan baru terbukti setelah workflow selesai dan artifact dapat diunduh.
