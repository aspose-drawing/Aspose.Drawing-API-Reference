---
title: "Matrix.Matrix"
second_title: "Aspose.Drawing .NET API Referansı"
description: "Matrix yapıcı. Matrix sınıfının yeni bir örneğini birim matris olarak başlatır."
type: docs
weight: 10
url: /tr/net/aspose.drawing.drawing2d/matrix/matrix/
---
## Matrix() {#constructor}

Matrix sınıfının yeni bir örneğini birim matris olarak başlatır.

```csharp
public Matrix()
```

### Ayrıca Bakınız

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(float, float, float, float, float, float) {#constructor_3}

Matrix sınıfının yeni bir örneğini belirtilen öğelerle başlatır.

```csharp
public Matrix(float m11, float m12, float m21, float m22, float dx, float dy)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| m11 | Single | Yeni Matrix'in birinci satır ve birinci sütunundaki değer. |
| m12 | Single | Yeni Matrix'in birinci satır ve ikinci sütunundaki değer. |
| m21 | Single | Yeni Matrisin ikinci satır ve birinci sütunundaki değer. |
| m22 | Single | Yeni Matrisin ikinci satır ve ikinci sütunundaki değer. |
| dx | Single | Yeni Matrisin üçüncü satır ve birinci sütunundaki değer. |
| dy | Single | Yeni Matrisin üçüncü satır ve ikinci sütunundaki değer. |

### Ayrıca Bakınız

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(Rectangle, Point[]) {#constructor_1}

Belirtilen dikdörtgen ve nokta dizisi tarafından tanımlanan geometrik dönüşümle [`Matrix`](../) sınıfının yeni bir örneğini başlatır.

```csharp
public Matrix(Rectangle rect, Point[] plgpts)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| rect | Dikdörtgen | Dönüştürülecek dikdörtgeni temsil eden bir Rectangle yapısı. |
| plgpts | Point[] | Dikdörtgenin sol üst, sağ üst ve sol alt köşelerinin dönüştürüleceği paralelkenarın noktalarını temsil eden üç Point yapısından oluşan bir dizi. Paralelkenarın sağ alt köşesi ilk üç köşe tarafından belirlenir. |

### Ayrıca Bakınız

* struct [Rectangle](../../../aspose.drawing/rectangle/)
* struct [Point](../../../aspose.drawing/point/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(RectangleF, PointF[]) {#constructor_2}

Belirtilen dikdörtgen ve nokta dizisi tarafından tanımlanan geometrik dönüşümle [`Matrix`](../) sınıfının yeni bir örneğini başlatır.

```csharp
public Matrix(RectangleF rect, PointF[] plgpts)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| rect | RectangleF | Dönüştürülecek dikdörtgeni temsil eden bir RectangleF yapısı. |
| plgpts | PointF[] | Üst sol, üst sağ ve alt sol köşeleri dönüştürülecek dikdörtgenin bir paralelkenarın noktalarını temsil eden üç PointF yapısından oluşan bir dizi. Paralelkenarın alt sağ köşesi ilk üç köşe tarafından varsayılır. |

### Ayrıca Bakınız

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* struct [PointF](../../../aspose.drawing/pointf/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)


