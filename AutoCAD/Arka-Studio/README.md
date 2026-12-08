# Arka Studio (AutoCAD)

Plugin bantu gambar arsitektur untuk AutoCAD 2026.
Dibangun dengan C# / .NET di Visual Studio 2022.

## Isi Folder Ini

Taruh proyek Arka Studio di folder ini, contoh:

```text
Arka-Studio/
├── ArkaStudio.sln
├── ArkaStudio.csproj   <- referensi AcMgd, AcDbMgd, AcCoreMgd
├── PackageContents.xml <- pendaftaran bundle ke AutoCAD
├── Core/
├── Commands/
├── Geometry/
└── UI/
```

Jangan salin folder `bin/`, `obj/`, dan `.vs/` ke repository —
itu hasil build dan sudah diabaikan oleh `.gitignore` utama.

## Build

1. Buka `ArkaStudio.sln` di Visual Studio 2022.
2. Pastikan referensi `AcMgd.dll`, `AcDbMgd.dll`, dan
   `AcCoreMgd.dll` mengarah ke folder instalasi AutoCAD 2026,
   dengan Copy Local = False.
3. Build Solution, lalu muat DLL hasil build di AutoCAD
   (mis. lewat `NETLOAD`) atau pasang sebagai bundle
   `PackageContents.xml`.
