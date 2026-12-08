# Nano (Revit)

TODO: tulis fungsi plugin Nano di sini.

## Isi Folder Ini

Taruh proyek plugin Revit di folder ini, contoh:

```text
Nano/
├── Nano.sln
├── Nano.csproj
├── Nano.addin      <- pendaftaran plugin ke Revit
├── App.cs          <- pintu masuk plugin (IExternalApplication)
├── Commands/       <- perintah-perintah plugin
└── UI/             <- tampilan (WPF)
```

## Build

1. Buka `Nano.sln` di Visual Studio 2022.
2. Pastikan referensi `RevitAPI.dll` dan `RevitAPIUI.dll`
   mengarah ke folder instalasi Revit, dengan Copy Local = False.
3. Build, lalu salin `Nano.addin` ke folder Addins Revit
   dan sesuaikan path DLL di dalamnya.
