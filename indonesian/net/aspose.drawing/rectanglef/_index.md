---
title: "Struktur RectangleF"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Aspose.Drawing.RectangleF struct. Menyimpan sekumpulan empat angka floating-point yang mewakili lokasi dan ukuran sebuah persegi panjang. Untuk fungsi wilayah yang lebih canggih gunakan objek Region"
type: docs
weight: 1010
url: /id/net/aspose.drawing/rectanglef/
---
## RectangleF structure

Menyimpan sekumpulan empat angka floating-point yang mewakili lokasi dan ukuran sebuah persegi panjang. Untuk fungsi region yang lebih lanjutan, gunakan objek Region.

```csharp
public struct RectangleF : IEquatable<RectangleF>
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [RectangleF](rectanglef/#constructor)(PointF, SizeF) | Menginisialisasi instance baru dari struktur RectangleF dengan lokasi dan ukuran yang ditentukan. |
| [RectangleF](rectanglef/#constructor_1)(float, float, float, float) | Menginisialisasi instance baru dari struktur RectangleF dengan lokasi dan ukuran yang ditentukan. |

## Properti

| Nama | Description |
| --- | --- |
| [Bottom](../../aspose.drawing/rectanglef/bottom/) { get; } | Mendapatkan koordinat y yang merupakan hasil penjumlahan Y dan Tinggi dari struktur RectangleF ini. |
| [Height](../../aspose.drawing/rectanglef/height/) { get; set; } | Mendapatkan atau mengatur tinggi dari struktur RectangleF ini. |
| [IsEmpty](../../aspose.drawing/rectanglef/isempty/) { get; } | Mendapatkan nilai yang menunjukkan apakah properti Lebar atau Tinggi dari RectangleF ini memiliki nilai nol. |
| [Left](../../aspose.drawing/rectanglef/left/) { get; } | Mendapatkan koordinat x dari tepi kiri struktur RectangleF ini. |
| [Location](../../aspose.drawing/rectanglef/location/) { get; set; } | Mendapatkan atau mengatur koordinat sudut kiri atas dari struktur RectangleF ini. |
| [Right](../../aspose.drawing/rectanglef/right/) { get; } | Mendapatkan koordinat x yang merupakan hasil penjumlahan X dan Lebar dari struktur RectangleF ini. |
| [Size](../../aspose.drawing/rectanglef/size/) { get; set; } | Mendapatkan atau mengatur ukuran RectangleF ini. |
| [Top](../../aspose.drawing/rectanglef/top/) { get; } | Mendapatkan koordinat y dari tepi atas struktur RectangleF ini. |
| [Width](../../aspose.drawing/rectanglef/width/) { get; set; } | Mendapatkan atau mengatur lebar dari struktur RectangleF ini. |
| [X](../../aspose.drawing/rectanglef/x/) { get; set; } | Mendapatkan atau mengatur koordinat x sudut kiri atas dari struktur RectangleF ini. |
| [Y](../../aspose.drawing/rectanglef/y/) { get; set; } | Mendapatkan atau mengatur koordinat x sudut kiri atas dari struktur RectangleF ini. |

## Metode

| Nama | Description |
| --- | --- |
| static [FromLTRB](../../aspose.drawing/rectanglef/fromltrb/)(float, float, float, float) | Membuat struktur RectangleF dengan sudut kiri atas dan sudut kanan bawah pada lokasi yang ditentukan. |
| static [Inflate](../../aspose.drawing/rectanglef/inflate/)(RectangleF, float, float) | Membuat dan mengembalikan salinan yang diperbesar dari struktur RectangleF yang ditentukan. Salinan tersebut diperbesar sebesar jumlah yang ditentukan. Persegi panjang asli tetap tidak berubah. |
| static [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF, RectangleF) | Mengembalikan struktur RectangleF yang mewakili irisan dua persegi panjang. Jika tidak ada irisan, RectangleF kosong dikembalikan. |
| static [Union](../../aspose.drawing/rectanglef/union/)(RectangleF, RectangleF) | Membuat persegi panjang ketiga terkecil yang dapat menampung kedua persegi panjang yang membentuk sebuah union. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains)(PointF) | Menentukan apakah titik yang ditentukan berada di dalam struktur RectangleF ini. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_1)(RectangleF) | Menentukan apakah wilayah persegi panjang yang direpresentasikan oleh *rect* sepenuhnya berada di dalam struktur RectangleF ini. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_2)(float, float) | Menentukan apakah titik yang ditentukan berada di dalam struktur RectangleF ini. |
| override [Equals](../../aspose.drawing/rectanglef/equals/#equals_1)(object) | Menentukan apakah Objek yang ditentukan, sama dengan instance ini. |
| [Equals](../../aspose.drawing/rectanglef/equals/#equals)(RectangleF) | Menguji apakah struktur `RectangleF` lain memiliki lokasi dan ukuran yang sama dengan struktur `RectangleF` ini. |
| override [GetHashCode](../../aspose.drawing/rectanglef/gethashcode/)() | Mengembalikan kode hash untuk instance ini. |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate)(SizeF) | Melebarkan RectangleF ini dengan jumlah yang ditentukan. |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate_1)(float, float) | Melebarkan struktur RectangleF ini dengan jumlah yang ditentukan. |
| [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF) | Mengganti struktur RectangleF ini dengan irisan antara dirinya sendiri dan struktur RectangleF yang ditentukan. |
| [IntersectsWith](../../aspose.drawing/rectanglef/intersectswith/)(RectangleF) | Menentukan apakah persegi panjang ini berpotongan dengan *rect*. |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset)(PointF) | Menyesuaikan lokasi persegi panjang ini sebesar jumlah yang ditentukan. |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset_1)(float, float) | Menyesuaikan lokasi persegi panjang ini sebesar jumlah yang ditentukan. |
| override [ToString](../../aspose.drawing/rectanglef/tostring/)() | Mengonversi atribut dari [`Rectangle`](../rectangle/) ini menjadi string yang dapat dibaca manusia. |
| [operator ==](../../aspose.drawing/rectanglef/op_equality/) | Menguji apakah dua struktur RectangleF memiliki lokasi dan ukuran yang sama. |
| [implicit operator](../../aspose.drawing/rectanglef/op_implicit/) | Mengonversi struktur Rectangle yang ditentukan menjadi struktur RectangleF. |
| [operator !=](../../aspose.drawing/rectanglef/op_inequality/) | Menguji apakah dua struktur RectangleF berbeda dalam lokasi atau ukuran. |

## Bidang

| Nama | Description |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectanglef/empty/) | Mewakili sebuah instance dari kelas RectangleF dengan anggotanya belum diinisialisasi. |

### Lihat Juga

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


