---
title: "Class LinearGradientBrush"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Aspose.Drawing.Drawing2D.LinearGradientBrush class. Mengenkapsulasi Brush dengan gradien linear. Kelas ini tidak dapat diwarisi"
type: docs
weight: 310
url: /id/net/aspose.drawing.drawing2d/lineargradientbrush/
---
## LinearGradientBrush class

Mengkapsulkan Brush dengan gradien linier. Kelas ini tidak dapat diwariskan.

```csharp
public sealed class LinearGradientBrush : Brush
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [LinearGradientBrush](lineargradientbrush/#constructor)(Point, Point, Color, Color) | Menginisialisasi instance baru dari kelas `LinearGradientBrush` dengan titik dan warna yang ditentukan. |
| [LinearGradientBrush](lineargradientbrush/#constructor_1)(PointF, PointF, Color, Color) | Menginisialisasi instance baru dari kelas `LinearGradientBrush` dengan titik dan warna yang ditentukan. |
| [LinearGradientBrush](lineargradientbrush/#constructor_3)(Rectangle, Color, Color, float) | Menginisialisasi instance baru dari kelas `LinearGradientBrush` berdasarkan persegi panjang, warna awal dan akhir, serta sudut orientasi. |
| [LinearGradientBrush](lineargradientbrush/#constructor_2)(Rectangle, Color, Color, LinearGradientMode) | Menginisialisasi instance baru dari kelas `LinearGradientBrush` berdasarkan persegi panjang, warna awal dan akhir, serta orientasi. |
| [LinearGradientBrush](lineargradientbrush/#constructor_6)(RectangleF, Color, Color, float) | Menginisialisasi instance baru dari kelas `LinearGradientBrush` berdasarkan persegi panjang, warna awal dan akhir, serta sudut orientasi. |
| [LinearGradientBrush](lineargradientbrush/#constructor_5)(RectangleF, Color, Color, LinearGradientMode) | Menginisialisasi instance baru dari kelas `LinearGradientBrush` berdasarkan persegi panjang, warna awal dan akhir, serta mode orientasi. |
| [LinearGradientBrush](lineargradientbrush/#constructor_4)(Rectangle, Color, Color, float, bool) | Menginisialisasi instance baru dari kelas `LinearGradientBrush` berdasarkan persegi panjang, warna awal dan akhir, serta sudut orientasi. |
| [LinearGradientBrush](lineargradientbrush/#constructor_7)(RectangleF, Color, Color, float, bool) | Menginisialisasi instance baru dari kelas `LinearGradientBrush` berdasarkan persegi panjang, warna awal dan akhir, serta sudut orientasi. |

## Properti

| Nama | Description |
| --- | --- |
| [Blend](../../aspose.drawing.drawing2d/lineargradientbrush/blend/) { get; set; } | Mendapatkan atau mengatur Blend yang menentukan posisi dan faktor yang mendefinisikan penurunan khusus untuk gradien. |
| [GammaCorrection](../../aspose.drawing.drawing2d/lineargradientbrush/gammacorrection/) { get; set; } | Mendapatkan atau mengatur nilai yang menunjukkan apakah koreksi gamma diaktifkan untuk LinearGradientBrush ini. |
| [InterpolationColors](../../aspose.drawing.drawing2d/lineargradientbrush/interpolationcolors/) { get; set; } | Mendapatkan atau mengatur ColorBlend yang mendefinisikan gradien linier multiwarna. |
| [LinearColors](../../aspose.drawing.drawing2d/lineargradientbrush/linearcolors/) { get; set; } | Mengambil atau mengatur warna awal dan akhir dari gradien. |
| [Rectangle](../../aspose.drawing.drawing2d/lineargradientbrush/rectangle/) { get; } | Mengambil wilayah persegi panjang yang mendefinisikan titik awal dan akhir dari gradien. |
| [Transform](../../aspose.drawing.drawing2d/lineargradientbrush/transform/) { get; set; } | Mendapatkan atau mengatur salinan Matrix yang mendefinisikan transformasi geometrik lokal untuk LinearGradientBrush ini. |
| [WrapMode](../../aspose.drawing.drawing2d/lineargradientbrush/wrapmode/) { get; set; } | Mendapatkan atau mengatur enumerasi WrapMode yang menunjukkan mode pembungkus untuk LinearGradientBrush ini. |

## Metode

| Nama | Description |
| --- | --- |
| override [Clone](../../aspose.drawing.drawing2d/lineargradientbrush/clone/)() | Membuat salinan persis dari LinearGradientBrush ini. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | Melepaskan semua sumber daya yang digunakan oleh objek Brush ini. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform)(Matrix) | Mengalikan Matrix yang mewakili transformasi geometrik lokal dari LinearGradientBrush ini dengan Matrix yang ditentukan dengan menambahkan Matrix yang ditentukan di depan. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Mengalikan Matrix yang mewakili transformasi geometrik lokal dari LinearGradientBrush ini dengan Matrix yang ditentukan dalam urutan yang ditentukan. |
| [ResetTransform](../../aspose.drawing.drawing2d/lineargradientbrush/resettransform/)() | Mengatur ulang properti Transform ke identitas. |
| [RotateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform)(float) | Memutar transformasi geometris lokal dengan jumlah yang ditentukan. Metode ini menambahkan rotasi ke depan transformasi. |
| [RotateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Memutar transformasi geometrik lokal dengan jumlah yang ditentukan dalam urutan yang ditentukan. |
| [ScaleTransform](../../aspose.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform)(float, float) | Menskala transformasi geometris lokal dengan jumlah yang ditentukan. Metode ini menambahkan matriks skala ke depan transformasi. |
| [ScaleTransform](../../aspose.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Menskalakan transformasi geometrik lokal dengan jumlah yang ditentukan dalam urutan yang ditentukan. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | Membuat gradien linear dengan warna tengah dan penurunan linear ke satu warna di kedua ujung. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | Membuat gradien linear dengan warna tengah dan penurunan linear ke satu warna di kedua ujung. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape)(float) | Membuat penurunan gradien berdasarkan kurva berbentuk lonceng. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | Membuat penurunan gradien berdasarkan kurva berbentuk lonceng. |
| [TranslateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform)(float, float) | Menerjemahkan transformasi geometrik lokal dengan dimensi yang ditentukan. Metode ini menambahkan translasi ke depan transformasi. |
| [TranslateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Menerjemahkan transformasi geometrik lokal dengan dimensi yang ditentukan dalam urutan yang ditentukan. |

### Lihat Juga

* class [Brush](../../aspose.drawing/brush/)
* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


