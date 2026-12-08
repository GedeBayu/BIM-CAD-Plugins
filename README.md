# BIM-CAD-Plugins

Kumpulan plugin BIM & CAD dalam satu repository (monorepo).
Setiap plugin punya folder dan proyeknya sendiri, dikelompokkan
berdasarkan aplikasi induknya.

## Katalog Plugin

| Aplikasi | Plugin | Keterangan | Status |
| --- | --- | --- | --- |
| Revit | [Nano](Revit/Nano/) | TODO: tulis fungsi plugin ini | Pengembangan |
| Revit | [Plugin-Revit-Lain](Revit/Plugin-Revit-Lain/) | TODO: ganti nama folder & tulis fungsinya | Rencana |
| AutoCAD | [Arka-Studio](AutoCAD/Arka-Studio/) | Plugin bantu gambar arsitektur untuk AutoCAD 2026 | Pengembangan |
| SketchUp | [Plugin-SketchUp-1](SketchUp/Plugin-SketchUp-1/) | TODO: ganti nama folder & tulis fungsinya | Rencana |

## Struktur Repository

```text
BIM-CAD-Plugins/
├── .gitignore          <- aturan ignore bersama untuk semua proyek
├── .gitattributes      <- aturan akhir baris & file binary
├── README.md           <- katalog ini
├── MULAI-DARI-SINI.md  <- panduan memakai template ini
├── Revit/
│   ├── Nano/                   <- Nano.csproj, Nano.addin, App.cs, dll.
│   └── Plugin-Revit-Lain/
├── AutoCAD/
│   └── Arka-Studio/            <- .csproj AutoCAD (AcMgd, AcDbMgd)
└── SketchUp/
    └── Plugin-SketchUp-1/      <- file .rb dan folder ekstensi Ruby
```

## Cara Kerja

- Satu repository menampung banyak plugin, tetapi tiap plugin
  tetap dibangun (build) sendiri-sendiri dari foldernya.
  Plugin C# dibuka per `.sln` / `.csproj` di Visual Studio 2022.
- Folder baru untuk plugin baru: buat di bawah aplikasi induknya,
  contoh `Revit/NamaPluginBaru/`, lalu tambahkan ke tabel katalog di atas.
- Versi rilis dibedakan dengan awalan nama plugin pada tag Git,
  contoh `arka-studio-v5.7`, `nano-v1.0`.

## Lisensi

TODO: tentukan lisensi sebelum repository dibuat publik.
Jangan asal memakai lisensi terbuka (mis. MIT) kalau plugin
rencananya akan dikomersialkan.
