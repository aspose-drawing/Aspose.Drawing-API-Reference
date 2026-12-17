---
title: "Kelas Font"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Aspose.Drawing.Font class. Mendefinisikan format khusus untuk teks termasuk jenis huruf, ukuran, dan atribut gaya. Kelas ini tidak dapat diwarisi"
type: docs
weight: 470
url: /id/net/aspose.drawing/font/
---
## Font class

Mendefinisikan format khusus untuk teks, termasuk jenis huruf, ukuran, dan atribut gaya. Kelas ini tidak dapat diwarisi.

```csharp
public sealed class Font : IDisposable
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [Font](font/#constructor)(Font, FontStyle) | Menginisialisasi instance baru dari kelas `Font` menggunakan Font yang ada dan enumerasi FontStyle yang ditentukan.. |
| [Font](font/#constructor_1)(FontFamily, float) | Menginisialisasi instance baru dari kelas `Font`. |
| [Font](font/#constructor_7)(string, float) | Menginisialisasi instance baru dari kelas `Font` menggunakan ukuran yang ditentukan. |
| [Font](font/#constructor_2)(FontFamily, float, FontStyle) | Menginisialisasi instance baru dari kelas `Font` menggunakan ukuran dan gaya yang ditentukan.. |
| [Font](font/#constructor_6)(FontFamily, float, GraphicsUnit) | Menginisialisasi sebuah instance baru dari kelas `Font` menggunakan ukuran dan satuan yang ditentukan. Mengatur gaya menjadi Regular. |
| [Font](font/#constructor_8)(string, float, FontStyle) | Menginisialisasi sebuah instance baru dari kelas `Font` menggunakan ukuran dan gaya yang ditentukan. |
| [Font](font/#constructor_12)(string, float, GraphicsUnit) | Menginisialisasi sebuah instance baru dari kelas `Font` menggunakan ukuran dan satuan yang ditentukan. Gaya diatur menjadi Regular. |
| [Font](font/#constructor_3)(FontFamily, float, FontStyle, GraphicsUnit) | Menginisialisasi sebuah instance baru dari kelas `Font` menggunakan ukuran, gaya, dan satuan yang ditentukan. |
| [Font](font/#constructor_9)(string, float, FontStyle, GraphicsUnit) | Menginisialisasi sebuah instance baru dari kelas `Font` menggunakan ukuran, gaya, dan satuan yang ditentukan. |
| [Font](font/#constructor_4)(FontFamily, float, FontStyle, GraphicsUnit, byte) | Menginisialisasi sebuah instance baru dari kelas `Font` menggunakan ukuran, gaya, satuan, dan set karakter yang ditentukan.. |
| [Font](font/#constructor_10)(string, float, FontStyle, GraphicsUnit, byte) | Menginisialisasi sebuah instance baru dari kelas `Font` menggunakan ukuran, gaya, satuan, dan set karakter yang ditentukan. |
| [Font](font/#constructor_5)(FontFamily, float, FontStyle, GraphicsUnit, byte, bool) | Menginisialisasi sebuah instance baru dari kelas `Font` menggunakan ukuran, gaya, satuan, dan set karakter yang ditentukan.. |
| [Font](font/#constructor_11)(string, float, FontStyle, GraphicsUnit, byte, bool) | Menginisialisasi sebuah instance baru dari kelas `Font` menggunakan ukuran, gaya, satuan, dan set karakter yang ditentukan. |

## Properti

| Nama | Description |
| --- | --- |
| [Bold](../../aspose.drawing/font/bold/) { get; } | Mendapatkan nilai yang menunjukkan apakah Font ini tebal. |
| [FontFamily](../../aspose.drawing/font/fontfamily/) { get; } | Mendapatkan FontFamily yang terkait dengan Font ini. |
| [GdiCharSet](../../aspose.drawing/font/gdicharset/) { get; } | Mendapatkan nilai byte yang menentukan set karakter GDI yang digunakan Font ini. |
| [GdiVerticalFont](../../aspose.drawing/font/gdiverticalfont/) { get; } | Mendapatkan nilai yang menunjukkan apakah Font ini diturunkan dari font vertikal GDI.. |
| [Height](../../aspose.drawing/font/height/) { get; } | Mendapatkan jarak baris dari font ini. |
| [IsSystemFont](../../aspose.drawing/font/issystemfont/) { get; } | Mendapatkan nilai yang menunjukkan apakah font ini merupakan anggota SystemFonts. |
| [Italic](../../aspose.drawing/font/italic/) { get; } | Mendapatkan nilai yang menunjukkan apakah Font ini miring. |
| [Name](../../aspose.drawing/font/name/) { get; } | Mendapatkan nama wajah dari Font ini. |
| [OriginalFontName](../../aspose.drawing/font/originalfontname/) { get; } | Mendapatkan nama font yang awalnya ditentukan. |
| [Size](../../aspose.drawing/font/size/) { get; } | Mendapatkan ukuran em dari Font ini yang diukur dalam satuan yang ditentukan oleh properti Unit. |
| [SizeInPoints](../../aspose.drawing/font/sizeinpoints/) { get; } | Mendapatkan ukuran em, dalam poin, dari Font ini. |
| [Strikeout](../../aspose.drawing/font/strikeout/) { get; } | Mendapatkan nilai yang menunjukkan apakah Font ini menentukan garis horizontal melalui font. |
| [Style](../../aspose.drawing/font/style/) { get; } | Mendapatkan informasi gaya untuk Font ini. |
| [SystemFontName](../../aspose.drawing/font/systemfontname/) { get; } | Mendapatkan nama font sistem jika properti IsSystemFont mengembalikan true. |
| [Underline](../../aspose.drawing/font/underline/) { get; } | Mendapatkan nilai yang menunjukkan apakah Font ini bergaris bawah. |
| [Unit](../../aspose.drawing/font/unit/) { get; } | Mendapatkan satuan ukuran untuk Font ini. |

## Metode

| Nama | Description |
| --- | --- |
| [Clone](../../aspose.drawing/font/clone/)() | Membuat salinan persis dari Font ini. |
| [Dispose](../../aspose.drawing/font/dispose/)() | Membebaskan semua sumber daya yang digunakan oleh Font ini. |
| override [Equals](../../aspose.drawing/font/equals/)(object) | Menunjukkan apakah objek yang ditentukan adalah Font dan memiliki nilai properti FontFamily, GdiVerticalFont, GdiCharSet, Style, Size, dan Unit yang sama dengan Font ini. |
| override [GetHashCode](../../aspose.drawing/font/gethashcode/)() | Mendapatkan kode hash untuk Font ini. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight)() | Mengembalikan jarak baris, dalam piksel, dari font ini. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight_2)(float) | Mengembalikan tinggi, dalam piksel, dari Font ini ketika digambar pada perangkat dengan resolusi vertikal yang ditentukan. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight_1)(Graphics) | Mengembalikan jarak baris, dalam satuan saat ini dari Graphics yang ditentukan, dari font ini. |
| override [ToString](../../aspose.drawing/font/tostring/)() | Mengembalikan representasi string yang dapat dibaca manusia dari Font ini. |

### Lihat Juga

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


