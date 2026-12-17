---
title: "Struktur Rectangle"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Struktur Aspose.Drawing.Rectangle. Menyimpan sekumpulan empat bilangan bulat yang mewakili lokasi dan ukuran sebuah persegi panjang."
type: docs
weight: 1000
url: /id/net/aspose.drawing/rectangle/
---
## Rectangle structure

Menyimpan sekumpulan empat integer yang mewakili lokasi dan ukuran sebuah persegi panjang.

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [Rectangle](rectangle/#constructor)(Point, Size) | Menginisialisasi sebuah instance baru dari struktur `Rectangle` dengan lokasi dan ukuran yang ditentukan. |
| [Rectangle](rectangle/#constructor_1)(int, int, int, int) | Menginisialisasi instance baru dari struktur Rectangle dengan lokasi dan ukuran yang ditentukan. |

## Properti

| Nama | Description |
| --- | --- |
| [Bottom](../../aspose.drawing/rectangle/bottom/) { get; } | Mendapatkan koordinat y yang merupakan hasil penjumlahan nilai properti Y dan Height dari struktur Rectangle ini. |
| [Height](../../aspose.drawing/rectangle/height/) { get; set; } | Mendapatkan atau mengatur tinggi dari struktur Rectangle ini. |
| [IsEmpty](../../aspose.drawing/rectangle/isempty/) { get; } | Mendapatkan nilai yang menunjukkan apakah semua properti numerik dari `Rectangle` ini memiliki nilai nol. |
| [Left](../../aspose.drawing/rectangle/left/) { get; } | Mendapatkan koordinat x dari tepi kiri struktur Rectangle ini. |
| [Location](../../aspose.drawing/rectangle/location/) { get; set; } | Menampilkan atau mengatur koordinat sudut kiri atas dari struktur Rectangle ini. |
| [Right](../../aspose.drawing/rectangle/right/) { get; } | Mendapatkan koordinat x yang merupakan hasil penjumlahan nilai properti X dan Width dari struktur Rectangle ini. |
| [Size](../../aspose.drawing/rectangle/size/) { get; set; } | Menampilkan atau mengatur ukuran Rectangle ini. |
| [Top](../../aspose.drawing/rectangle/top/) { get; } | Mendapatkan koordinat y dari tepi atas struktur Rectangle ini. |
| [Width](../../aspose.drawing/rectangle/width/) { get; set; } | Menampilkan atau mengatur lebar struktur Rectangle ini. |
| [X](../../aspose.drawing/rectangle/x/) { get; set; } | Menampilkan atau mengatur koordinat x dari sudut kiri atas struktur Rectangle ini. |
| [Y](../../aspose.drawing/rectangle/y/) { get; set; } | Menampilkan atau mengatur koordinat y dari sudut kiri atas struktur Rectangle ini. |

## Metode

| Nama | Description |
| --- | --- |
| static [Ceiling](../../aspose.drawing/rectangle/ceiling/)(RectangleF) | Mengonversi struktur RectangleF yang ditentukan menjadi struktur Rectangle dengan membulatkan nilai RectangleF ke nilai integer berikutnya yang lebih tinggi. |
| static [FromLTRB](../../aspose.drawing/rectangle/fromltrb/)(int, int, int, int) | Membuat struktur Rectangle dengan lokasi tepi yang ditentukan. |
| static [Inflate](../../aspose.drawing/rectangle/inflate/)(Rectangle, int, int) | Membuat `Rectangle` yang diperbesar sebesar jumlah yang ditentukan. |
| static [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle, Rectangle) | Mengembalikan struktur Rectangle ketiga yang mewakili irisan dari dua struktur Rectangle lainnya. Jika tidak ada irisan, Rectangle kosong dikembalikan. |
| static [Round](../../aspose.drawing/rectangle/round/)(RectangleF) | Mengonversi RectangleF yang ditentukan menjadi Rectangle dengan membulatkan nilai RectangleF ke nilai integer terdekat. |
| static [Truncate](../../aspose.drawing/rectangle/truncate/)(RectangleF) | Mengonversi RectangleF yang ditentukan menjadi Rectangle dengan memotong nilai RectangleF. |
| static [Union](../../aspose.drawing/rectangle/union/)(Rectangle, Rectangle) | Mendapatkan struktur Rectangle yang berisi gabungan dari dua struktur Rectangle. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains)(Point) | Menentukan apakah titik yang ditentukan berada di dalam struktur Rectangle ini. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_1)(Rectangle) | Menentukan apakah wilayah persegi panjang yang direpresentasikan oleh *rect* sepenuhnya berada di dalam wilayah persegi panjang yang direpresentasikan oleh `Rectangle` ini. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_2)(int, int) | Menentukan apakah titik yang ditentukan berada di dalam struktur Rectangle ini. |
| override [Equals](../../aspose.drawing/rectangle/equals/#equals_1)(object) | Menguji apakah obj adalah struktur Rectangle dengan lokasi dan ukuran yang sama dengan struktur Rectangle ini. |
| [Equals](../../aspose.drawing/rectangle/equals/#equals)(Rectangle) | Menguji apakah struktur `Rectangle` lain memiliki lokasi dan ukuran yang sama dengan struktur `Rectangle` ini. |
| override [GetHashCode](../../aspose.drawing/rectangle/gethashcode/)() | Mengembalikan kode hash untuk struktur Rectangle ini. Untuk informasi tentang penggunaan kode hash, lihat GetHashCode . |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate)(Size) | Memperbesar Rectangle ini sebesar jumlah yang ditentukan. |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate_1)(int, int) | Memperbesar Rectangle ini sebesar jumlah yang ditentukan. |
| [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle) | Mengganti Rectangle ini dengan irisan antara dirinya sendiri dan Rectangle yang ditentukan. |
| [IntersectsWith](../../aspose.drawing/rectangle/intersectswith/)(Rectangle) | Menentukan apakah persegi panjang ini berpotongan dengan *rect*. |
| [Offset](../../aspose.drawing/rectangle/offset/#offset)(Point) | Menyesuaikan lokasi persegi panjang ini sebesar jumlah yang ditentukan. |
| [Offset](../../aspose.drawing/rectangle/offset/#offset_1)(int, int) | Menyesuaikan lokasi persegi panjang ini sebesar jumlah yang ditentukan. |
| override [ToString](../../aspose.drawing/rectangle/tostring/)() | Mengonversi atribut `Rectangle` ini menjadi string yang dapat dibaca manusia. |
| [operator ==](../../aspose.drawing/rectangle/op_equality/) | Menguji apakah dua struktur Rectangle memiliki lokasi dan ukuran yang sama. |
| [operator !=](../../aspose.drawing/rectangle/op_inequality/) | Menguji apakah dua struktur Rectangle berbeda dalam lokasi atau ukuran. |

## Bidang

| Nama | Description |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectangle/empty/) | Merepresentasikan struktur Rectangle dengan propertinya yang tidak diinisialisasi. |

### Lihat Juga

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


