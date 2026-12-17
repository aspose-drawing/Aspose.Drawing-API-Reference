---
title: "Struktur Rectangle"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "System.Drawing.Rectangle struct. Menyimpan sekumpulan empat integer yang mewakili lokasi dan ukuran sebuah persegi panjang."
type: docs
weight: 1000
url: /id/net/system.drawing/rectangle/
---
## Rectangle structure

Menyimpan sekumpulan empat integer yang mewakili lokasi dan ukuran sebuah persegi panjang.

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [Rectangle](rectangle/#constructor_1)(Point, Size) | Menginisialisasi sebuah instance baru dari struktur `Rectangle` dengan lokasi dan ukuran yang ditentukan. |
| [Rectangle](rectangle/#constructor)(int, int, int, int) | Menginisialisasi instance baru dari struktur Rectangle dengan lokasi dan ukuran yang ditentukan. |

## Properti

| Nama | Description |
| --- | --- |
| [Bottom](../../system.drawing/rectangle/bottom/) { get; } | Mendapatkan koordinat y yang merupakan hasil penjumlahan nilai properti Y dan Height dari struktur Rectangle ini. |
| [Height](../../system.drawing/rectangle/height/) { get; set; } | Mendapatkan atau mengatur tinggi dari struktur Rectangle ini. |
| [IsEmpty](../../system.drawing/rectangle/isempty/) { get; } | Mendapatkan nilai yang menunjukkan apakah semua properti numerik dari `Rectangle` ini memiliki nilai nol. |
| [Left](../../system.drawing/rectangle/left/) { get; } | Mendapatkan koordinat x dari tepi kiri struktur Rectangle ini. |
| [Location](../../system.drawing/rectangle/location/) { get; set; } | Menampilkan atau mengatur koordinat sudut kiri atas dari struktur Rectangle ini. |
| [Right](../../system.drawing/rectangle/right/) { get; } | Mendapatkan koordinat x yang merupakan hasil penjumlahan nilai properti X dan Width dari struktur Rectangle ini. |
| [Size](../../system.drawing/rectangle/size/) { get; set; } | Menampilkan atau mengatur ukuran Rectangle ini. |
| [Top](../../system.drawing/rectangle/top/) { get; } | Mendapatkan koordinat y dari tepi atas struktur Rectangle ini. |
| [Width](../../system.drawing/rectangle/width/) { get; set; } | Menampilkan atau mengatur lebar struktur Rectangle ini. |
| [X](../../system.drawing/rectangle/x/) { get; set; } | Menampilkan atau mengatur koordinat x dari sudut kiri atas struktur Rectangle ini. |
| [Y](../../system.drawing/rectangle/y/) { get; set; } | Menampilkan atau mengatur koordinat y dari sudut kiri atas struktur Rectangle ini. |

## Metode

| Nama | Description |
| --- | --- |
| static [Ceiling](../../system.drawing/rectangle/ceiling/)(RectangleF) | Mengonversi struktur RectangleF yang ditentukan menjadi struktur Rectangle dengan membulatkan nilai RectangleF ke nilai integer berikutnya yang lebih tinggi. |
| static [FromLTRB](../../system.drawing/rectangle/fromltrb/)(int, int, int, int) | Membuat struktur Rectangle dengan lokasi tepi yang ditentukan. |
| static [Inflate](../../system.drawing/rectangle/inflate/)(Rectangle, int, int) | Membuat `Rectangle` yang diperbesar sebesar jumlah yang ditentukan. |
| static [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle, Rectangle) | Mengembalikan struktur Rectangle ketiga yang mewakili irisan dari dua struktur Rectangle lainnya. Jika tidak ada irisan, Rectangle kosong dikembalikan. |
| static [Round](../../system.drawing/rectangle/round/)(RectangleF) | Mengonversi RectangleF yang ditentukan menjadi Rectangle dengan membulatkan nilai RectangleF ke nilai integer terdekat. |
| static [Truncate](../../system.drawing/rectangle/truncate/)(RectangleF) | Mengonversi RectangleF yang ditentukan menjadi Rectangle dengan memotong nilai RectangleF. |
| static [Union](../../system.drawing/rectangle/union/)(Rectangle, Rectangle) | Mendapatkan struktur Rectangle yang berisi gabungan dari dua struktur Rectangle. |
| [Contains](../../system.drawing/rectangle/contains/#contains_1)(Point) | Menentukan apakah titik yang ditentukan berada di dalam struktur Rectangle ini. |
| [Contains](../../system.drawing/rectangle/contains/#contains_2)(Rectangle) | Menentukan apakah wilayah persegi panjang yang direpresentasikan oleh *rect* sepenuhnya berada di dalam wilayah persegi panjang yang direpresentasikan oleh `Rectangle` ini. |
| [Contains](../../system.drawing/rectangle/contains/#contains)(int, int) | Menentukan apakah titik yang ditentukan berada di dalam struktur Rectangle ini. |
| override [Equals](../../system.drawing/rectangle/equals/#equals_1)(object) | Menguji apakah obj adalah struktur Rectangle dengan lokasi dan ukuran yang sama dengan struktur Rectangle ini. |
| [Equals](../../system.drawing/rectangle/equals/#equals)(Rectangle) | Menguji apakah struktur `Rectangle` lain memiliki lokasi dan ukuran yang sama dengan struktur `Rectangle` ini. |
| override [GetHashCode](../../system.drawing/rectangle/gethashcode/)() | Mengembalikan kode hash untuk struktur Rectangle ini. Untuk informasi tentang penggunaan kode hash, lihat GetHashCode . |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate_1)(Size) | Memperbesar Rectangle ini sebesar jumlah yang ditentukan. |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate)(int, int) | Memperbesar Rectangle ini sebesar jumlah yang ditentukan. |
| [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle) | Mengganti Rectangle ini dengan irisan antara dirinya sendiri dan Rectangle yang ditentukan. |
| [IntersectsWith](../../system.drawing/rectangle/intersectswith/)(Rectangle) | Menentukan apakah persegi panjang ini berpotongan dengan *rect*. |
| [Offset](../../system.drawing/rectangle/offset/#offset_1)(Point) | Menyesuaikan lokasi persegi panjang ini sebesar jumlah yang ditentukan. |
| [Offset](../../system.drawing/rectangle/offset/#offset)(int, int) | Menyesuaikan lokasi persegi panjang ini sebesar jumlah yang ditentukan. |
| override [ToString](../../system.drawing/rectangle/tostring/)() | Mengonversi atribut `Rectangle` ini menjadi string yang dapat dibaca manusia. |
| [operator ==](../../system.drawing/rectangle/op_equality/) | Menguji apakah dua struktur Rectangle memiliki lokasi dan ukuran yang sama. |
| [operator !=](../../system.drawing/rectangle/op_inequality/) | Menguji apakah dua struktur Rectangle berbeda dalam lokasi atau ukuran. |

## Bidang

| Nama | Description |
| --- | --- |
| static readonly [Empty](../../system.drawing/rectangle/empty/) | Merepresentasikan struktur Rectangle dengan propertinya yang tidak diinisialisasi. |

### Lihat Juga

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


