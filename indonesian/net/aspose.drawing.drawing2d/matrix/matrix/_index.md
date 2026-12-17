---
title: "Matrix.Matrix"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Konstruktor Matrix. Menginisialisasi sebuah instance baru dari kelas Matrix sebagai matrix identitas."
type: docs
weight: 10
url: /id/net/aspose.drawing.drawing2d/matrix/matrix/
---
## Matrix() {#constructor}

Menginisialisasi instance baru dari kelas Matrix sebagai matriks identitas.

```csharp
public Matrix()
```

### Lihat Juga

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(float, float, float, float, float, float) {#constructor_3}

Menginisialisasi instance baru dari kelas Matrix dengan elemen yang ditentukan.

```csharp
public Matrix(float m11, float m12, float m21, float m22, float dx, float dy)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| m11 | Single | Nilai pada baris pertama dan kolom pertama dari Matrix baru. |
| m12 | Single | Nilai pada baris pertama dan kolom kedua dari Matrix baru. |
| m21 | Single | Nilai pada baris kedua dan kolom pertama dari Matriks baru. |
| m22 | Single | Nilai pada baris kedua dan kolom kedua dari Matriks baru. |
| dx | Single | Nilai pada baris ketiga dan kolom pertama dari Matriks baru. |
| dy | Single | Nilai pada baris ketiga dan kolom kedua dari Matriks baru. |

### Lihat Juga

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(Rectangle, Point[]) {#constructor_1}

Menginisialisasi sebuah instance baru dari kelas [`Matrix`](../) ke transformasi geometrik yang didefinisikan oleh persegi panjang yang ditentukan dan array titik.

```csharp
public Matrix(Rectangle rect, Point[] plgpts)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| rect | Rectangle | Sebuah struktur Rectangle yang mewakili persegi panjang yang akan diubah. |
| plgpts | Point[] | Sebuah array tiga struktur Point yang mewakili titik‑titik paralelogram yang akan menjadi tujuan transformasi sudut kiri‑atas, kanan‑atas, dan kiri‑bawah persegi panjang. Sudut kanan‑bawah paralelogram diimplikasikan oleh tiga sudut pertama. |

### Lihat Juga

* struct [Rectangle](../../../aspose.drawing/rectangle/)
* struct [Point](../../../aspose.drawing/point/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(RectangleF, PointF[]) {#constructor_2}

Menginisialisasi sebuah instance baru dari kelas [`Matrix`](../) ke transformasi geometrik yang didefinisikan oleh persegi panjang yang ditentukan dan array titik.

```csharp
public Matrix(RectangleF rect, PointF[] plgpts)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| rect | RectangleF | Sebuah struktur RectangleF yang mewakili persegi panjang yang akan diubah. |
| plgpts | PointF[] | Array yang berisi tiga struktur PointF yang mewakili titik-titik sebuah paralelogram ke mana sudut kiri-atas, kanan-atas, dan kiri-bawah dari persegi panjang akan diubah. Sudut kanan-bawah dari paralelogram diimplikasikan oleh tiga sudut pertama. |

### Lihat Juga

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* struct [PointF](../../../aspose.drawing/pointf/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)


