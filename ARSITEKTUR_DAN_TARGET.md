# Arsitektur dan target validasi

## Jalur mesin emulator

`Android UI → JNI/native bridge → libxemu-core-i386.so → emulasi hardware Xbox → Vulkan/GLES presentation path`

Java biasa cocok untuk UI, pengaturan, pemilih file, tombol, dan konfigurasi. Emulasi Xbox Original memerlukan implementasi hardware/software konsol (CPU x86, chipset, GPU NV2A, audio, kernel/storage) melalui mesin native. Menulis semua komponen dari nol terlalu besar untuk satu tahap; rute realistis adalah memakai port xemu open-source yang sudah memiliki core Android sebagai baseline, lalu menilai dan memperbaikinya.

## Target uji setelah APK dibangun

1. APK debug terbentuk dan SHA-256 tercatat.
2. APK terpasang pada Android 10+ ARM64 dan aplikasi dapat dibuka.
3. Perangkat memiliki dukungan driver/API grafis yang diperlukan.
4. Konfigurasi file sistem dan disk dilakukan melalui aplikasi dengan file milik pengguna sendiri.
5. Uji boot emulator tanpa game, lalu uji satu game yang kompatibel.
6. Catat FPS, suhu, crash/logcat, audio, input kontroler, pause/resume, dan penggunaan RAM per game.
7. Jangan mengklaim “stabil 30 FPS” sebelum ada hasil pengukuran berulang pada perangkat dan game yang disebutkan.

## Mengapa JStudio bukan satu-satunya toolchain

JStudio dapat menangani banyak proyek Android Java, tetapi core emulator ini berisi C/C++ dan membangun library native. Proyek upstream mengandalkan Android SDK, NDK, CMake, Gradle, dan library native ARM64. Workflow CI menghindari mengasumsikan bahwa semua toolchain native tersedia di JStudio pada HP.
