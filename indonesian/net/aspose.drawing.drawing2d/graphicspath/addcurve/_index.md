---
title: "GraphicsPath.AddCurve"
second_title: "Referensi API Aspose.Drawing untuk .NET"
description: "Metode GraphicsPath. Menambahkan kurva spline ke gambar saat ini. Kurva spline kardinal digunakan karena kurva melewati setiap titik dalam array."
type: docs
weight: 110
url: /id/net/aspose.drawing.drawing2d/graphicspath/addcurve/
---
## AddCurve(Point[]) {#addcurve_3}

Menambahkan kurva spline ke figure saat ini. Kurva spline kardinal digunakan karena kurva melewati setiap titik dalam array.

```csharp
public void AddCurve(Point[] points)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| titik | Point[] | Array dari struktur Point yang mewakili titik-titik yang mendefinisikan kurva. |

### Lihat Juga

* struct [Point](../../../aspose.drawing/point/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[]) {#addcurve}

Menambahkan kurva spline ke figure saat ini. Kurva spline kardinal digunakan karena kurva melewati setiap titik dalam array.

```csharp
public void AddCurve(PointF[] points)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| titik | PointF[] | Array dari struktur PointF yang mewakili titik-titik yang mendefinisikan kurva. |

### Lihat Juga

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], float) {#addcurve_2}

Menambahkan kurva spline ke figure saat ini.

```csharp
public void AddCurve(PointF[] points, float tension)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| titik | PointF[] | Array dari struktur PointF yang mewakili titik-titik yang mendefinisikan kurva. |
| tension | Single | Nilai yang menentukan seberapa banyak kurva melengkung antara titik kontrol. Nilai lebih dari 1 menghasilkan hasil yang tidak dapat diprediksi. |

### Lihat Juga

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], int, int, float) {#addcurve_1}

Menambahkan kurva spline ke figure saat ini.

```csharp
public void AddCurve(PointF[] points, int offset, int numberOfSegments, float tension)
```

| Parameter | Tipe | Description |
| --- | --- | --- |
| titik | PointF[] | Array dari struktur PointF yang mewakili titik-titik yang mendefinisikan kurva. |
| offset | Int32 | Indeks elemen dalam array *points* yang digunakan sebagai titik pertama dalam kurva. |
| numberOfSegments | Int32 | Jumlah segmen yang digunakan untuk menggambar kurva. Sebuah segmen dapat dianggap sebagai garis yang menghubungkan dua titik. |
| tension | Single | Nilai yang menentukan seberapa banyak kurva melengkung antara titik kontrol. Nilai lebih dari 1 menghasilkan hasil yang tidak dapat diprediksi. |

### Lihat Juga

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


