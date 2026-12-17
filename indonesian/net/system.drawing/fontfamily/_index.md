---
title: "Kelas FontFamily"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Kelas System.Drawing.FontFamily. Mendefinisikan sekumpulan jenis huruf yang memiliki desain dasar serupa dan variasi tertentu dalam gaya. Kelas ini tidak dapat diwarisi."
type: docs
weight: 500
url: /id/net/system.drawing/fontfamily/
---
## FontFamily class

Mendefinisikan sekelompok tipe huruf yang memiliki desain dasar serupa dan variasi tertentu dalam gaya. Kelas ini tidak dapat diwarisi.

```csharp
public sealed class FontFamily : IDisposable
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [FontFamily](fontfamily/#constructor)(string) | Menginisialisasi instance baru dari kelas `FontFamily` dengan nama yang ditentukan. |
| [FontFamily](fontfamily/#constructor_1)(string, FontCollection) | Menginisialisasi instance baru dari kelas `FontFamily`. |

## Properti

| Nama | Description |
| --- | --- |
| static [GenericMonospace](../../system.drawing/fontfamily/genericmonospace/) { get; } | Mendapatkan FontFamily monospasi generik. |
| static [GenericSansSerif](../../system.drawing/fontfamily/genericsansserif/) { get; } | Mendapatkan objek FontFamily sans serif generik. |
| static [GenericSerif](../../system.drawing/fontfamily/genericserif/) { get; } | Mendapatkan FontFamily serif generik. |
| [Name](../../system.drawing/fontfamily/name/) { get; } | Mendapatkan nama FontFamily ini. |
| static [Families](../../system.drawing/fontfamily/families/) { get; } | Mendapatkan array yang berisi semua objek FontFamily yang terkait dengan konteks grafis saat ini. |

## Metode

| Nama | Description |
| --- | --- |
| [Dispose](../../system.drawing/fontfamily/dispose/)() | Melepaskan semua sumber daya yang digunakan oleh FontFamily ini. |
| override [Equals](../../system.drawing/fontfamily/equals/)(object) | Menunjukkan apakah objek yang ditentukan adalah FontFamily dan identik dengan FontFamily ini. |
| [GetCellAscent](../../system.drawing/fontfamily/getcellascent/)(FontStyle) | Mengembalikan kenaikan sel, dalam satuan desain, dari FontFamily gaya yang ditentukan. |
| [GetCellDescent](../../system.drawing/fontfamily/getcelldescent/)(FontStyle) | Mengembalikan penurunan sel, dalam satuan desain, dari FontFamily gaya yang ditentukan. |
| [GetEmHeight](../../system.drawing/fontfamily/getemheight/)(FontStyle) | Mendapatkan tinggi, dalam satuan desain font, dari kotak EM untuk gaya yang ditentukan. |
| override [GetHashCode](../../system.drawing/fontfamily/gethashcode/)() | Mendapatkan kode hash untuk FontFamily ini. |
| [GetLineSpacing](../../system.drawing/fontfamily/getlinespacing/)(FontStyle) | Mengembalikan jarak baris, dalam satuan desain, dari FontFamily gaya yang ditentukan. Jarak baris adalah jarak vertikal antara garis dasar dua baris teks yang berurutan. |
| [GetName](../../system.drawing/fontfamily/getname/)(int) | Mengembalikan nama, dalam bahasa yang ditentukan, dari FontFamily ini. |
| [IsStyleAvailable](../../system.drawing/fontfamily/isstyleavailable/)(FontStyle) | Menunjukkan apakah enumerasi FontStyle yang ditentukan tersedia. |

### Lihat Juga

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


