---
title: "GraphicsPath.AddCurve"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "طريقة GraphicsPath. تضيف منحنى سبلين إلى الشكل الحالي. يتم استخدام منحنى سبلين كاردينال لأن المنحنى يمر عبر كل نقطة في المصفوفة"
type: docs
weight: 110
url: /ar/net/system.drawing.drawing2d/graphicspath/addcurve/
---
## AddCurve(Point[]) {#addcurve_3}

يضيف منحنى سبلين إلى الشكل الحالي. يُستخدم منحنى سبلين كاردينال لأن المنحنى يمر عبر كل نقطة في المصفوفة.

```csharp
public void AddCurve(Point[] points)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| نقاط | Point[] | مصفوفة من هياكل Point تمثل النقاط التي تحدد المنحنى. |

### انظر أيضًا

* struct [Point](../../../system.drawing/point/)
* class [GraphicsPath](../)
* namespace [System.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing](../../../)

---

## AddCurve(PointF[]) {#addcurve}

يضيف منحنى سبلين إلى الشكل الحالي. يُستخدم منحنى سبلين كاردينال لأن المنحنى يمر عبر كل نقطة في المصفوفة.

```csharp
public void AddCurve(PointF[] points)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| نقاط | PointF[] | مصفوفة من هياكل PointF تمثل النقاط التي تحدد المنحنى. |

### انظر أيضًا

* struct [PointF](../../../system.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [System.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing](../../../)

---

## AddCurve(PointF[], float) {#addcurve_2}

يضيف منحنى سبلين إلى الشكل الحالي.

```csharp
public void AddCurve(PointF[] points, float tension)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| نقاط | PointF[] | مصفوفة من هياكل PointF تمثل النقاط التي تحدد المنحنى. |
| tension | Single | قيمة تحدد مقدار انحناء المنحنى بين نقاط التحكم. القيم الأكبر من 1 تنتج نتائج غير متوقعة. |

### انظر أيضًا

* struct [PointF](../../../system.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [System.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing](../../../)

---

## AddCurve(PointF[], int, int, float) {#addcurve_1}

يضيف منحنى سبلين إلى الشكل الحالي.

```csharp
public void AddCurve(PointF[] points, int offset, int numberOfSegments, float tension)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| نقاط | PointF[] | مصفوفة من هياكل PointF تمثل النقاط التي تحدد المنحنى. |
| offset | Int32 | فهرس العنصر في مصفوفة *points* الذي يُستخدم كنقطة أولى في المنحنى. |
| numberOfSegments | Int32 | عدد القطع المستخدمة لرسم المنحنى. يمكن اعتبار القطعة كخط يربط نقطتين. |
| tension | Single | قيمة تحدد مقدار انحناء المنحنى بين نقاط التحكم. القيم الأكبر من 1 تنتج نتائج غير متوقعة. |

### انظر أيضًا

* struct [PointF](../../../system.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [System.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing](../../../)


