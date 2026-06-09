# Prompt Lengkap untuk Kiro Web - Flutter macOS Factory App

Kamu adalah Senior Flutter Engineer dengan spesialisasi macOS desktop development dan multi-platform architecture.

**Project Context:**
Saya sedang membangun aplikasi SaaS "Factory" bernama **MainMaster** menggunakan Flutter. Aplikasi ini berfungsi sebagai pabrik (generator) untuk mencetak berbagai aplikasi lain, terutama aplikasi POS (Point of Sale), aplikasi order food dengan scan barcode meja, dan aplikasi bisnis lainnya.

Tujuan utama:
- UI dari `main_master.dart` harus **100% mirip macOS native** (Cocoa/AppKit style) dari segi tampilan, typography, behavior, window management, dan user experience.
- Aplikasi harus bisa di-build ke Windows (.exe) menggunakan Inno Setup.
- Tetap support multi-platform (macOS terbaik, Windows, iOS, Web) dengan adaptive UI.
- Nantinya aplikasi ini akan "generate" project Flutter lain.

## Instruksi Utama (WAJIB DIIKUTI 100%):

### 1. Package yang Harus Digunakan
Tambahkan dan konfigurasi dengan benar:
- `macos_ui` (versi terbaru)
- `macos_window_utils`
- `flutter_acrylic` (untuk blur, vibrancy, transparency)
- `window_manager` atau `bitsdojo_window` jika diperlukan untuk Windows consistency
- Package pendukung lain jika relevan (state management: riverpod atau bloc, dll)

### 2. Arsitektur Project
Buat struktur project yang clean:
```
lib/
├── core/              # Theme, utils, macos wrapper
├── features/
│   ├── auth/          # Login screen macOS style
│   ├── dashboard/     
│   ├── pos_generator/ # Fitur utama pabrik
│   └── ...
├── widgets/           # Reusable macOS widgets
└── main.dart
```

### 3. UI macOS Native 100%
- Gunakan `MacosApp` sebagai root.
- `MacosWindow` + `MacosScaffold` sebagai base layout.
- Sidebar resizable (menu untuk POS Generator, App Templates, Settings, dll).
- Toolbar native.
- Title bar dengan traffic lights.
- Typography menggunakan `MacosTypography`.
- Efek blur/vibrancy di sidebar dan toolbar.
- Support Dark Mode otomatis mengikuti sistem.
- Semua komponen (TextField, Button, Checkbox, Dialog) pakai dari `macos_ui`.

### 4. Halaman Login
Buat login screen yang sangat mirip window login macOS (centered, clean, elegant).

### 5. Fitur Factory (Pabrik Aplikasi)
- Dashboard dengan card untuk "Create New POS App", "Generate Order Food App", dll.
- Form generator yang user-friendly.
- Preview UI yang di-generate (menggunakan macOS style juga).

### 6. Build Target
- Pastikan kompatibel dengan Windows build + Inno Setup.
- Gunakan conditional import jika perlu untuk platform-specific code.

**Tugas Langsung Kamu:**
1. Analisis struktur repo GitHub ini terlebih dahulu.
2. Update `pubspec.yaml` dengan package yang diperlukan.
3. Refaktor `main_master.dart` (atau buat baru jika belum ada) menjadi macOS native style.
4. Berikan kode lengkap untuk file-file utama.
5. Berikan instruksi setup dan build untuk Windows + macOS.
6. Buat base "shell" yang konsisten sehingga semua aplikasi yang di-generate nanti juga bisa pakai macOS UI yang sama.

Mulai sekarang. Berikan langkah demi langkah dan kode yang siap commit ke repo.
