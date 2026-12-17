---
title: "Kelas Pen"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Aspose.Drawing.Pen class. Mendefinisikan objek yang digunakan untuk menggambar garis dan kurva"
type: docs
weight: 880
url: /id/net/aspose.drawing/pen/
---
## Pen class

Mendefinisikan objek yang digunakan untuk menggambar garis dan kurva.

```csharp
public class Pen : IDisposable
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [Pen](pen/#constructor)(Brush) | Menginisialisasi instance baru dari kelas `Pen` dengan Brush yang ditentukan. |
| [Pen](pen/#constructor_2)(Color) | Menginisialisasi instance baru dari kelas `Pen` dengan Color yang ditentukan. |
| [Pen](pen/#constructor_1)(Brush, float) | Menginisialisasi instance baru dari kelas Pen dengan Brush dan Width yang ditentukan. |
| [Pen](pen/#constructor_3)(Color, float) | Menginisialisasi instance baru dari kelas Pen dengan properti Color dan Width yang ditentukan. |

## Properti

| Nama | Description |
| --- | --- |
| [Alignment](../../aspose.drawing/pen/alignment/) { get; set; } | Mendapatkan atau mengatur perataan untuk Pen ini. |
| [Brush](../../aspose.drawing/pen/brush/) { get; set; } | Mendapatkan atau mengatur Brush yang menentukan atribut Pen ini. |
| [Color](../../aspose.drawing/pen/color/) { get; set; } | Mendapatkan atau mengatur warna Pen ini. |
| [CompoundArray](../../aspose.drawing/pen/compoundarray/) { get; set; } | Mendapatkan atau mengatur array nilai yang menentukan pen komposit. Pen komposit menggambar garis komposit yang terdiri dari garis paralel dan ruang. |
| [CustomEndCap](../../aspose.drawing/pen/customendcap/) { get; set; } | Mendapatkan atau mengatur cap khusus yang digunakan di akhir garis yang digambar dengan Pen ini. |
| [CustomStartCap](../../aspose.drawing/pen/customstartcap/) { get; set; } | Mendapatkan atau mengatur cap khusus yang digunakan di awal garis yang digambar dengan Pen ini. |
| [DashCap](../../aspose.drawing/pen/dashcap/) { get; set; } | Mendapatkan atau mengatur gaya cap yang digunakan di akhir garis putus-putus yang membentuk garis putus-putus yang digambar dengan Pen ini. |
| [DashOffset](../../aspose.drawing/pen/dashoffset/) { get; set; } | Mendapatkan atau mengatur jarak dari awal sebuah garis ke permulaan pola dash. |
| [DashPattern](../../aspose.drawing/pen/dashpattern/) { get; set; } | Mendapatkan atau mengatur array dash dan spasi khusus. |
| [DashStyle](../../aspose.drawing/pen/dashstyle/) { get; set; } | Mendapatkan atau mengatur gaya yang digunakan untuk garis putus-putus yang digambar dengan Pen ini. |
| [EndCap](../../aspose.drawing/pen/endcap/) { get; set; } | Mendapatkan atau mengatur gaya cap yang digunakan di akhir garis yang digambar dengan Pen ini. |
| [LineJoin](../../aspose.drawing/pen/linejoin/) { get; set; } | Mendapatkan atau mengatur gaya sambungan untuk ujung dua garis berurutan yang digambar dengan Pen ini. |
| [MiterLimit](../../aspose.drawing/pen/miterlimit/) { get; set; } | Mendapatkan atau mengatur batas ketebalan sambungan pada sudut miter. |
| [PenType](../../aspose.drawing/pen/pentype/) { get; } | Mendapatkan gaya garis yang digambar dengan Pen ini. |
| [StartCap](../../aspose.drawing/pen/startcap/) { get; set; } | Mendapatkan atau mengatur gaya cap yang digunakan di awal garis yang digambar dengan Pen ini. |
| [Transform](../../aspose.drawing/pen/transform/) { get; set; } | Mendapatkan atau mengatur salinan transformasi geometrik untuk Pen ini. |
| [Width](../../aspose.drawing/pen/width/) { get; set; } | Mendapatkan atau mengatur lebar Pen ini, dalam satuan objek Graphics yang digunakan untuk menggambar. |

## Metode

| Nama | Description |
| --- | --- |
| [Clone](../../aspose.drawing/pen/clone/)() | Membuat salinan persis dari Pen ini. |
| [Dispose](../../aspose.drawing/pen/dispose/)() | Melepaskan semua sumber daya yang digunakan oleh Pen ini. |
| [MultiplyTransform](../../aspose.drawing/pen/multiplytransform/#multiplytransform)(Matrix) | Mengalikan matriks transformasi untuk Pen ini dengan Matrix yang ditentukan. |
| [MultiplyTransform](../../aspose.drawing/pen/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Mengalikan matriks transformasi untuk Pen ini dengan Matrix yang ditentukan dalam urutan yang ditentukan. |
| [ResetTransform](../../aspose.drawing/pen/resettransform/)() | Mengatur ulang matriks transformasi geometrik untuk Pen ini menjadi identitas. |
| [RotateTransform](../../aspose.drawing/pen/rotatetransform/#rotatetransform)(float) | Memutar transformasi geometrik lokal sebesar sudut yang ditentukan. Metode ini menambahkan rotasi ke depan pada transformasi. |
| [RotateTransform](../../aspose.drawing/pen/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Memutar transformasi geometrik lokal sebesar sudut yang ditentukan dalam urutan yang ditentukan. |
| [ScaleTransform](../../aspose.drawing/pen/scaletransform/#scaletransform)(float, float) | Menskalakan transformasi geometrik lokal dengan faktor yang ditentukan. Metode ini menambahkan matriks skala ke depan pada transformasi. |
| [ScaleTransform](../../aspose.drawing/pen/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Menskalakan transformasi geometrik lokal dengan faktor yang ditentukan dalam urutan yang ditentukan. |
| [SetLineCap](../../aspose.drawing/pen/setlinecap/)(LineCap, LineCap, DashCap) | Mengatur nilai yang menentukan gaya cap yang digunakan untuk mengakhiri garis yang digambar oleh `Pen` ini. |
| [TranslateTransform](../../aspose.drawing/pen/translatetransform/#translatetransform)(float, float) | Menerjemahkan transformasi geometrik lokal dengan dimensi yang ditentukan. Metode ini menambahkan translasi ke depan pada transformasi. |
| [TranslateTransform](../../aspose.drawing/pen/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Menerjemahkan transformasi geometrik lokal dengan dimensi yang ditentukan dalam urutan yang ditentukan. |

### Lihat Juga

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


