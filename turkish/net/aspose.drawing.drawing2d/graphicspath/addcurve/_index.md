---
title: "GraphicsPath.AddCurve"
second_title: "Aspose.Drawing .NET API Referansı"
description: "GraphicsPath yöntemi. Mevcut şekle bir spline eğrisi ekler. Dizi içindeki her noktadan geçen bir kardinal spline eğrisi kullanılır."
type: docs
weight: 110
url: /tr/net/aspose.drawing.drawing2d/graphicspath/addcurve/
---
## AddCurve(Point[]) {#addcurve_3}

Geçerli şekle spline eğrisi ekler. Eğri, dizi içindeki her noktadan geçtiği için kardinal spline eğrisi kullanılır.

```csharp
public void AddCurve(Point[] points)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| noktalar | Point[] | Eğriyi tanımlayan noktaları temsil eden Point yapılarının bir dizisi. |

### Ayrıca Bakınız

* struct [Point](../../../aspose.drawing/point/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[]) {#addcurve}

Geçerli şekle spline eğrisi ekler. Eğri, dizi içindeki her noktadan geçtiği için kardinal spline eğrisi kullanılır.

```csharp
public void AddCurve(PointF[] points)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| noktalar | PointF[] | Eğriyi tanımlayan noktaları temsil eden PointF yapılarının bir dizisi. |

### Ayrıca Bakınız

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], float) {#addcurve_2}

Geçerli şekle spline eğrisi ekler.

```csharp
public void AddCurve(PointF[] points, float tension)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| noktalar | PointF[] | Eğriyi tanımlayan noktaları temsil eden PointF yapılarının bir dizisi. |
| tension | Single | Eğrinin kontrol noktaları arasındaki bükülme miktarını belirten bir değer. 1'den büyük değerler öngörülemeyen sonuçlar üretir. |

### Ayrıca Bakınız

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], int, int, float) {#addcurve_1}

Geçerli şekle spline eğrisi ekler.

```csharp
public void AddCurve(PointF[] points, int offset, int numberOfSegments, float tension)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| noktalar | PointF[] | Eğriyi tanımlayan noktaları temsil eden PointF yapılarının bir dizisi. |
| offset | Int32 | *points* dizisindeki öğenin, eğrinin ilk noktası olarak kullanılan indeksi. |
| numberOfSegments | Int32 | Eğriyi çizerken kullanılan segment sayısı. Bir segment, iki noktayı bağlayan bir çizgi olarak düşünülebilir. |
| tension | Single | Eğrinin kontrol noktaları arasındaki bükülme miktarını belirten bir değer. 1'den büyük değerler öngörülemeyen sonuçlar üretir. |

### Ayrıca Bakınız

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


