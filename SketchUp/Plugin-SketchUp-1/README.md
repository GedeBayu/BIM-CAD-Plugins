# Plugin-SketchUp-1 (SketchUp)

Folder contoh. Ganti nama folder ini dengan nama plugin SketchUp
sebenarnya, lalu perbarui tabel katalog di `README.md` utama.

Plugin SketchUp ditulis dengan Ruby (`.rb`), tidak dicompile
seperti C#.

## Isi Folder Ini

Struktur ekstensi SketchUp umumnya:

```text
Plugin-SketchUp-1/
├── nama_plugin.rb        <- file loader ekstensi
└── nama_plugin/          <- folder isi ekstensi
    ├── main.rb
    └── ... file .rb, .html, ikon, dll.
```

## Pasang untuk Uji Coba

Salin file loader `.rb` dan folder ekstensinya ke folder Plugins
SketchUp, lalu mulai ulang SketchUp. Untuk dibagikan, kemas
keduanya menjadi file `.rbz` (arsip zip) dan pasang lewat
Extension Manager.
