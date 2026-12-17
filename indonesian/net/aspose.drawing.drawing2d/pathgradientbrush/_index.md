---
title: "Class PathGradientBrush"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Kelas Aspose.Drawing.Drawing2D.PathGradientBrush. Mengenkapsulasi objek Brush yang mengisi interior objek GraphicsPath dengan gradien. Kelas ini tidak dapat diwariskan."
type: docs
weight: 360
url: /id/net/aspose.drawing.drawing2d/pathgradientbrush/
---
## PathGradientBrush class

Mengkapsulkan objek Brush yang mengisi interior objek GraphicsPath dengan gradien. Kelas ini tidak dapat diwariskan.

```csharp
public sealed class PathGradientBrush : Brush
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [PathGradientBrush](pathgradientbrush/#constructor)(GraphicsPath) | Menginisialisasi instance baru dari kelas `PathGradientBrush` dengan jalur yang ditentukan. |
| [PathGradientBrush](pathgradientbrush/#constructor_1)(PointF[]) | Menginisialisasi instance baru dari kelas `PathGradientBrush` dengan titik-titik yang ditentukan. |
| [PathGradientBrush](pathgradientbrush/#constructor_3)(Point[]) | Menginisialisasi instance baru dari kelas `PathGradientBrush` dengan titik-titik yang ditentukan. |
| [PathGradientBrush](pathgradientbrush/#constructor_2)(PointF[], WrapMode) | Menginisialisasi instance baru dari kelas `PathGradientBrush` dengan titik-titik yang ditentukan dan mode pembungkus. |
| [PathGradientBrush](pathgradientbrush/#constructor_4)(Point[], WrapMode) | Menginisialisasi instance baru dari kelas `PathGradientBrush` dengan titik-titik yang ditentukan dan mode pembungkus. |

## Properti

| Nama | Description |
| --- | --- |
| [Blend](../../aspose.drawing.drawing2d/pathgradientbrush/blend/) { get; set; } | Mendapatkan atau mengatur Blend yang menentukan posisi dan faktor yang mendefinisikan penurunan khusus untuk gradien. |
| [CenterColor](../../aspose.drawing.drawing2d/pathgradientbrush/centercolor/) { get; set; } | Mendapatkan atau mengatur warna di pusat gradien jalur. |
| [CenterPoint](../../aspose.drawing.drawing2d/pathgradientbrush/centerpoint/) { get; set; } | Mendapatkan atau mengatur titik pusat gradien jalur. |
| [FocusScales](../../aspose.drawing.drawing2d/pathgradientbrush/focusscales/) { get; set; } | Mendapatkan atau mengatur titik fokus untuk penurunan gradien. |
| [InterpolationColors](../../aspose.drawing.drawing2d/pathgradientbrush/interpolationcolors/) { get; set; } | Mendapatkan atau mengatur ColorBlend yang mendefinisikan gradien linier multiwarna. |
| [Rectangle](../../aspose.drawing.drawing2d/pathgradientbrush/rectangle/) { get; } | Mendapatkan persegi panjang pembatas untuk PathGradientBrush ini. |
| [SurroundColors](../../aspose.drawing.drawing2d/pathgradientbrush/surroundcolors/) { get; set; } | Mendapatkan atau mengatur array warna yang sesuai dengan titik-titik dalam jalur yang diisi oleh PathGradientBrush ini. |
| [Transform](../../aspose.drawing.drawing2d/pathgradientbrush/transform/) { get; set; } | Mendapatkan atau mengatur salinan Matrix yang mendefinisikan transformasi geometrik lokal untuk PathGradientBrush ini. |
| [WrapMode](../../aspose.drawing.drawing2d/pathgradientbrush/wrapmode/) { get; set; } | Mendapatkan atau mengatur WrapMode yang menunjukkan mode pembungkus untuk PathGradientBrush ini. |

## Metode

| Nama | Description |
| --- | --- |
| override [Clone](../../aspose.drawing.drawing2d/pathgradientbrush/clone/)() | Membuat salinan persis dari PathGradientBrush ini. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | Melepaskan semua sumber daya yang digunakan oleh objek Brush ini. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform)(Matrix) | Memperbarui matriks transformasi kuas dengan hasil perkalian matriks transformasi kuas dengan matriks lain. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Memperbarui matriks transformasi kuas dengan hasil perkalian matriks transformasi kuas dengan matriks lain. |
| [ResetTransform](../../aspose.drawing.drawing2d/pathgradientbrush/resettransform/)() | Mengatur ulang properti Transform ke identitas. |
| [RotateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform)(float) | Memutar transformasi geometris lokal dengan jumlah yang ditentukan. Metode ini menambahkan rotasi ke depan transformasi. |
| [RotateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Memutar transformasi geometrik lokal dengan jumlah yang ditentukan dalam urutan yang ditentukan. |
| [ScaleTransform](../../aspose.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform)(float, float) | Menskala transformasi geometris lokal dengan jumlah yang ditentukan. Metode ini menambahkan matriks skala ke depan transformasi. |
| [ScaleTransform](../../aspose.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Menskalakan transformasi geometrik lokal dengan jumlah yang ditentukan dalam urutan yang ditentukan. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | Membuat gradien dengan warna pusat dan penurunan linear ke satu warna di sekitarnya. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | Membuat gradien dengan warna pusat dan penurunan linear ke setiap warna di sekitarnya. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape)(float) | Membuat kuas gradien yang mengubah warna mulai dari pusat jalur ke luar hingga batas jalur. Transisi dari satu warna ke warna lain didasarkan pada kurva berbentuk lonceng. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | Membuat kuas gradien yang mengubah warna mulai dari pusat jalur ke luar hingga batas jalur. Transisi dari satu warna ke warna lain didasarkan pada kurva berbentuk lonceng. |
| [TranslateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform)(float, float) | Menerapkan translasi yang ditentukan ke transformasi geometrik lokal. Metode ini menambahkan translasi di depan transformasi. |
| [TranslateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Menerapkan translasi yang ditentukan ke transformasi geometrik lokal dalam urutan yang ditentukan. |

### Lihat Juga

* class [Brush](../../aspose.drawing/brush/)
* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


