# Plugin-Revit-Lain (Revit)

Folder contoh. Ganti nama folder ini dengan nama plugin Revit
berikutnya, lalu perbarui tabel katalog di `README.md` utama.

## Isi Folder Ini

Taruh proyek plugin Revit di folder ini, contoh:

```text
NamaPlugin/
├── NamaPlugin.sln
├── NamaPlugin.csproj
├── NamaPlugin.addin  <- pendaftaran plugin ke Revit
├── App.cs            <- pintu masuk plugin (IExternalApplication)
├── Commands/
└── UI/
```

## Build

1. Buka file `.sln` di Visual Studio 2022.
2. Pastikan referensi `RevitAPI.dll` dan `RevitAPIUI.dll`
   mengarah ke folder instalasi Revit, dengan Copy Local = False.
3. Build, lalu salin file `.addin` ke folder Addins Revit
   dan sesuaikan path DLL di dalamnya.
