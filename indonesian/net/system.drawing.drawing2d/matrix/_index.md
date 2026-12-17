---
title: "Kelas Matrix"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Kelas System.Drawing.Drawing2D.Matrix. Mengenkapsulasi matriks afine 3x3 yang mewakili transformasi geometris. Kelas ini tidak dapat diwariskan"
type: docs
weight: 360
url: /id/net/system.drawing.drawing2d/matrix/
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
| [Matrix](matrix/#constructor_2)(Rectangle, Point[]) | Menginisialisasi sebuah instance baru dari kelas `Matrix` ke transformasi geometris yang didefinisikan oleh persegi panjang dan array titik yang ditentukan. |
| [Matrix](matrix/#constructor_3)(RectangleF, PointF[]) | Menginisialisasi sebuah instance baru dari kelas `Matrix` ke transformasi geometris yang didefinisikan oleh persegi panjang dan array titik yang ditentukan. |
| [Matrix](matrix/#constructor_1)(float, float, float, float, float, float) | Menginisialisasi instance baru dari kelas Matrix dengan elemen yang ditentukan. |

## Properti

| Nama | Description |
| --- | --- |
| [Elements](../../system.drawing.drawing2d/matrix/elements/) { get; } | Mendapatkan array nilai floating-point yang mewakili elemen-elemen Matrix ini. |
| [IsIdentity](../../system.drawing.drawing2d/matrix/isidentity/) { get; } | Mendapatkan nilai yang menunjukkan apakah Matrix ini adalah matriks identitas. |
| [IsInvertible](../../system.drawing.drawing2d/matrix/isinvertible/) { get; } | Mendapatkan nilai yang menunjukkan apakah Matrix ini dapat dibalik. |
| [OffsetX](../../system.drawing.drawing2d/matrix/offsetx/) { get; } | Mendapatkan nilai translasi x (nilai dx, atau elemen pada baris ketiga dan kolom pertama) dari Matrix ini. |
| [OffsetY](../../system.drawing.drawing2d/matrix/offsety/) { get; } | Mendapatkan nilai translasi y (nilai `dy`, atau elemen pada baris ketiga dan kolom kedua) dari Matrix ini. |

## Metode

| Nama | Description |
| --- | --- |
| [Clone](../../system.drawing.drawing2d/matrix/clone/)() | Membuat salinan tepat dari Matrix ini. |
| [Dispose](../../system.drawing.drawing2d/matrix/dispose/)() | Melepaskan semua sumber daya yang digunakan oleh Matrix ini. |
| [Invert](../../system.drawing.drawing2d/matrix/invert/)() | Membalik Matrix ini, jika dapat dibalik. |
| [Multiply](../../system.drawing.drawing2d/matrix/multiply/#multiply)(Matrix) | Mengalikan Matrix ini dengan matriks yang ditentukan dalam parameter *matrix*, dengan menambahkan Matrix yang ditentukan di depan. |
| [Multiply](../../system.drawing.drawing2d/matrix/multiply/#multiply_1)(Matrix, MatrixOrder) | Mengalikan Matrix ini dengan matriks yang ditentukan dalam parameter *matrix*, dan dalam urutan yang ditentukan dalam parameter *order*. |
| [Reset](../../system.drawing.drawing2d/matrix/reset/)() | Mengatur ulang Matrix ini sehingga memiliki elemen-elemen matriks identitas. |
| [Rotate](../../system.drawing.drawing2d/matrix/rotate/#rotate)(float) | Menambahkan rotasi searah jarum jam ke Matrix ini, berpusat pada asal dan dengan sudut yang ditentukan. |
| [Rotate](../../system.drawing.drawing2d/matrix/rotate/#rotate_1)(float, MatrixOrder) | Menerapkan rotasi searah jarum jam dengan jumlah yang ditentukan dalam parameter sudut, berpusat pada asal (koordinat x dan y nol) untuk Matrix ini. |
| [RotateAt](../../system.drawing.drawing2d/matrix/rotateat/#rotateat)(float, PointF) | Menerapkan rotasi searah jarum jam ke Matrix ini sekitar titik yang ditentukan dalam parameter point, dan dengan menambahkan rotasi di depan. |
| [RotateAt](../../system.drawing.drawing2d/matrix/rotateat/#rotateat_1)(float, PointF, MatrixOrder) | Menerapkan rotasi searah jarum jam sekitar titik yang ditentukan ke Matrix ini dalam urutan yang ditentukan. |
| [Scale](../../system.drawing.drawing2d/matrix/scale/#scale)(float, float) | Menerapkan vektor skala yang ditentukan ke Matrix ini dengan menambahkan vektor skala di depan. |
| [Scale](../../system.drawing.drawing2d/matrix/scale/#scale_1)(float, float, MatrixOrder) | Menerapkan vektor skala yang ditentukan (scaleX dan scaleY) ke Matrix ini menggunakan urutan yang ditentukan. |
| [Shear](../../system.drawing.drawing2d/matrix/shear/#shear)(float, float) | Menerapkan vektor shear yang ditentukan ke Matrix ini dengan menambahkan transformasi shear di depan. |
| [Shear](../../system.drawing.drawing2d/matrix/shear/#shear_1)(float, float, MatrixOrder) | Menerapkan vektor shear yang ditentukan ke Matrix ini dalam urutan yang ditentukan. |
| [TransformPoints](../../system.drawing.drawing2d/matrix/transformpoints/#transformpoints)(PointF[]) | Menerapkan transformasi geometris yang diwakili oleh Matrix ini ke array titik yang ditentukan. |
| [TransformPoints](../../system.drawing.drawing2d/matrix/transformpoints/#transformpoints_1)(Point[]) | Menerapkan transformasi geometris yang diwakili oleh Matrix ini ke array titik yang ditentukan. |
| [TransformVectors](../../system.drawing.drawing2d/matrix/transformvectors/)(PointF[]) | Mengalikan setiap vektor dalam array dengan matriks. Elemen translasi dari matriks ini (baris ketiga) diabaikan. |
| [Translate](../../system.drawing.drawing2d/matrix/translate/#translate)(float, float) | Menerapkan vektor translasi yang ditentukan (offsetX dan offsetY) ke Matrix ini dengan menambahkan vektor translasi di depan. |
| [Translate](../../system.drawing.drawing2d/matrix/translate/#translate_1)(float, float, MatrixOrder) | Menerapkan vektor translasi yang ditentukan ke Matrix ini dalam urutan yang ditentukan. |

### Lihat Juga

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


