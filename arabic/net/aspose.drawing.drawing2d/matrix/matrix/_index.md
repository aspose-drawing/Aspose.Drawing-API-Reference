---
title: "Matrix.Matrix"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "منشئ Matrix. يهيئ نسخة جديدة من فئة Matrix كمصفوفة هوية."
type: docs
weight: 10
url: /ar/net/aspose.drawing.drawing2d/matrix/matrix/
---
## Matrix() {#constructor}

يُنشئ مثيلًا جديدًا لفئة Matrix كمصفوفة هوية.

```csharp
public Matrix()
```

### انظر أيضًا

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(float, float, float, float, float, float) {#constructor_3}

يُنشئ مثيلًا جديدًا لفئة Matrix بالعناصر المحددة.

```csharp
public Matrix(float m11, float m12, float m21, float m22, float dx, float dy)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| m11 | Single | القيمة في الصف الأول والعمود الأول من الـ Matrix الجديد. |
| m12 | Single | القيمة في الصف الأول والعمود الثاني من الـ Matrix الجديد. |
| m21 | Single | القيمة في الصف الثاني والعمود الأول من الـ Matrix الجديد. |
| m22 | Single | القيمة في الصف الثاني والعمود الثاني من الـ Matrix الجديد. |
| dx | Single | القيمة في الصف الثالث والعمود الأول من الـ Matrix الجديد. |
| dy | Single | القيمة في الصف الثالث والعمود الثاني من الـ Matrix الجديد. |

### انظر أيضًا

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(Rectangle, Point[]) {#constructor_1}

يهيئ نسخة جديدة من فئة [`Matrix`](../) للتحويل الهندسي المحدد بالمستطيل المحدد ومصفوفة النقاط.

```csharp
public Matrix(Rectangle rect, Point[] plgpts)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | Rectangle | هيكل Rectangle يمثل المستطيل الذي سيتم تحويله. |
| plgpts | Point[] | مصفوفة من ثلاثة هياكل Point تمثل نقاط متوازي أضلاع تُحول إليه الزوايا العليا اليسرى، العليا اليمنى، والسفلى اليسرى للمستطيل. الزاوية السفلى اليمنى للمتوازي أضلاع تُستنتج من الزوايا الثلاث الأولى. |

### انظر أيضًا

* struct [Rectangle](../../../aspose.drawing/rectangle/)
* struct [Point](../../../aspose.drawing/point/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(RectangleF, PointF[]) {#constructor_2}

يهيئ نسخة جديدة من فئة [`Matrix`](../) للتحويل الهندسي المحدد بالمستطيل المحدد ومصفوفة النقاط.

```csharp
public Matrix(RectangleF rect, PointF[] plgpts)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | RectangleF | بنية RectangleF تمثل المستطيل الذي سيتم تحويله. |
| plgpts | PointF[] | مصفوفة من ثلاث بنى PointF تمثل نقاط متوازي أضلاع الذي سيتم تحويل الزوايا العلوية اليسرى والعليا اليمنى والسفلية اليسرى للمستطيل إليه. الزاوية السفلية اليمنى لمتوازي الأضلاع مفترضة بناءً على الزوايا الثلاث الأولى. |

### انظر أيضًا

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* struct [PointF](../../../aspose.drawing/pointf/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)


