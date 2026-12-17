---
title: "Kelas Matrix"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Aspose.Drawing.Drawing2D.Matrix class. Mengenkapsulasi matriks afine 3x3 yang mewakili transformasi geometris. Kelas ini tidak dapat diwarisi"
type: docs
weight: 330
url: /id/net/aspose.drawing.drawing2d/matrix/
---
## Matrix class

Mengkapsulkan matriks afine 3x3 yang mewakili transformasi geometris. Kelas ini tidak dapat diwariskan.

```csharp
public sealed class Matrix : IDisposable
```

## Konstruktor

| Nama | Description |
| --- | --- |
| [Matrix](matrix/#constructor)() | Menginisialisasi instance baru dari kelas Matrix sebagai matriks identitas. |
| [Matrix](matrix/#constructor_1)(Rectangle, Point[]) | Menginisialisasi sebuah instance baru dari kelas `Matrix` ke transformasi geometris yang didefinisikan oleh persegi panjang dan array titik yang ditentukan. |
| [Matrix](matrix/#constructor_2)(RectangleF, PointF[]) | Menginisialisasi sebuah instance baru dari kelas `Matrix` ke transformasi geometris yang didefinisikan oleh persegi panjang dan array titik yang ditentukan. |
| [Matrix](matrix/#constructor_3)(float, float, float, float, float, float) | Menginisialisasi instance baru dari kelas Matrix dengan elemen yang ditentukan. |

## Properti

| Nama | Description |
| --- | --- |
| [Elements](../../aspose.drawing.drawing2d/matrix/elements/) { get; } | Mendapatkan array nilai floating-point yang mewakili elemen-elemen Matrix ini. |
| [IsIdentity](../../aspose.drawing.drawing2d/matrix/isidentity/) { get; } | Mendapatkan nilai yang menunjukkan apakah Matrix ini adalah matriks identitas. |
| [IsInvertible](../../aspose.drawing.drawing2d/matrix/isinvertible/) { get; } | Mendapatkan nilai yang menunjukkan apakah Matrix ini dapat dibalik. |
| [OffsetX](../../aspose.drawing.drawing2d/matrix/offsetx/) { get; } | Mendapatkan nilai translasi x (nilai dx, atau elemen pada baris ketiga dan kolom pertama) dari Matrix ini. |
| [OffsetY](../../aspose.drawing.drawing2d/matrix/offsety/) { get; } | Mendapatkan nilai translasi y (nilai `dy`, atau elemen pada baris ketiga dan kolom kedua) dari Matrix ini. |

## Metode

| Nama | Description |
| --- | --- |
| [Clone](../../aspose.drawing.drawing2d/matrix/clone/)() | Membuat salinan tepat dari Matrix ini. |
| [Dispose](../../aspose.drawing.drawing2d/matrix/dispose/)() | Melepaskan semua sumber daya yang digunakan oleh Matrix ini. |
| [Invert](../../aspose.drawing.drawing2d/matrix/invert/)() | Membalik Matrix ini, jika dapat dibalik. |
| [Multiply](../../aspose.drawing.drawing2d/matrix/multiply/#multiply)(Matrix) | Mengalikan Matrix ini dengan matriks yang ditentukan dalam parameter *matrix*, dengan menambahkan Matrix yang ditentukan di depan. |
| [Multiply](../../aspose.drawing.drawing2d/matrix/multiply/#multiply_1)(Matrix, MatrixOrder) | Mengalikan Matrix ini dengan matriks yang ditentukan dalam parameter *matrix*, dan dalam urutan yang ditentukan dalam parameter *order*. |
| [Reset](../../aspose.drawing.drawing2d/matrix/reset/)() | Mengatur ulang Matrix ini sehingga memiliki elemen-elemen matriks identitas. |
| [Rotate](../../aspose.drawing.drawing2d/matrix/rotate/#rotate)(float) | Menambahkan rotasi searah jarum jam ke Matrix ini, berpusat pada asal dan dengan sudut yang ditentukan. |
| [Rotate](../../aspose.drawing.drawing2d/matrix/rotate/#rotate_1)(float, MatrixOrder) | Menerapkan rotasi searah jarum jam dengan jumlah yang ditentukan dalam parameter sudut, berpusat pada asal (koordinat x dan y nol) untuk Matrix ini. |
| [RotateAt](../../aspose.drawing.drawing2d/matrix/rotateat/#rotateat)(float, PointF) | Menerapkan rotasi searah jarum jam ke Matrix ini sekitar titik yang ditentukan dalam parameter point, dan dengan menambahkan rotasi di depan. |
| [RotateAt](../../aspose.drawing.drawing2d/matrix/rotateat/#rotateat_1)(float, PointF, MatrixOrder) | Menerapkan rotasi searah jarum jam sekitar titik yang ditentukan ke Matrix ini dalam urutan yang ditentukan. |
| [Scale](../../aspose.drawing.drawing2d/matrix/scale/#scale)(float, float) | Menerapkan vektor skala yang ditentukan ke Matrix ini dengan menambahkan vektor skala di depan. |
| [Scale](../../aspose.drawing.drawing2d/matrix/scale/#scale_1)(float, float, MatrixOrder) | Menerapkan vektor skala yang ditentukan (scaleX dan scaleY) ke Matrix ini menggunakan urutan yang ditentukan. |
| [Shear](../../aspose.drawing.drawing2d/matrix/shear/#shear)(float, float) | Menerapkan vektor shear yang ditentukan ke Matrix ini dengan menambahkan transformasi shear di depan. |
| [Shear](../../aspose.drawing.drawing2d/matrix/shear/#shear_1)(float, float, MatrixOrder) | Menerapkan vektor shear yang ditentukan ke Matrix ini dalam urutan yang ditentukan. |
| [TransformPoints](../../aspose.drawing.drawing2d/matrix/transformpoints/#transformpoints)(PointF[]) | Menerapkan transformasi geometris yang diwakili oleh Matrix ini ke array titik yang ditentukan. |
| [TransformPoints](../../aspose.drawing.drawing2d/matrix/transformpoints/#transformpoints_1)(Point[]) | Menerapkan transformasi geometris yang diwakili oleh Matrix ini ke array titik yang ditentukan. |
| [TransformVectors](../../aspose.drawing.drawing2d/matrix/transformvectors/)(PointF[]) | Mengalikan setiap vektor dalam array dengan matriks. Elemen translasi dari matriks ini (baris ketiga) diabaikan. |
| [Translate](../../aspose.drawing.drawing2d/matrix/translate/#translate)(float, float) | Menerapkan vektor translasi yang ditentukan (offsetX dan offsetY) ke Matrix ini dengan menambahkan vektor translasi di depan. |
| [Translate](../../aspose.drawing.drawing2d/matrix/translate/#translate_1)(float, float, MatrixOrder) | Menerapkan vektor translasi yang ditentukan ke Matrix ini dalam urutan yang ditentukan. |

### Lihat Juga

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


