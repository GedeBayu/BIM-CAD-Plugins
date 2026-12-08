# Mulai Dari Sini

Template monorepo untuk repository
<https://github.com/GedeBayu/BIM-CAD-Plugins>

## Isi Template

- `.gitignore` — file hasil build (`bin/`, `obj/`, `.vs/`, dll.)
  tidak ikut terupload ke GitHub.
- `README.md` — katalog semua plugin. Perbarui tabelnya setiap
  menambah plugin.
- `Revit/Nano/`, `Revit/Plugin-Revit-Lain/`,
  `AutoCAD/Arka-Studio/`, `SketchUp/Plugin-SketchUp-1/` —
  folder contoh per plugin, masing-masing berisi README panduan.
  Ganti nama folder contoh sesuai nama plugin sebenarnya.

## Memasukkan Kode Plugin

1. Salin isi proyek plugin ke foldernya, contoh proyek Arka Studio
   (`.sln`, `.csproj`, folder `Core/`, `Commands/`, `UI/`,
   `PackageContents.xml`) ke `AutoCAD/Arka-Studio/`.
2. Jangan salin folder `bin/`, `obj/`, dan `.vs/` — itu hasil build.
3. Buka `.sln` dari folder plugin tersebut di Visual Studio 2022
   untuk build seperti biasa. Plugin lain tidak ikut ter-build.

## Menambah Plugin Baru

1. Buat folder baru di bawah aplikasi induknya,
   contoh `Revit/PluginBaru/` atau `SketchUp/PluginBaru/`.
2. Taruh seluruh isi proyeknya di folder itu.
3. Tambahkan satu baris ke tabel katalog di `README.md` utama
   dan buat `README.md` kecil di folder plugin tersebut.

## Rilis / Tag Versi

Karena satu repository berisi banyak plugin, beri awalan nama
plugin pada tag versi, contoh:

```text
arka-studio-v5.7
nano-v1.0
```
