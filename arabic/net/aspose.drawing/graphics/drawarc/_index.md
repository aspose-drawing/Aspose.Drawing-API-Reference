---
title: "Graphics.DrawArc"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "طريقة Graphics. ترسم قوسًا يمثل جزءًا من قطع ناقص محدد بواسطة بنية RectangleF."
type: docs
weight: 260
url: /ar/net/aspose.drawing/graphics/drawarc/
---
## DrawArc(Pen, RectangleF, float, float) {#drawarc}

يرسم قوسًا يمثل جزءًا من إهليلج محدد بواسطة بنية RectangleF.

```csharp
public void DrawArc(Pen pen, RectangleF rect, float startAngle, float sweepAngle)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| قلم | Pen | Pen التي تحدد اللون والعرض والنمط للقوس. |
| rect | RectangleF | هيكل RectangleF الذي يحدد حدود الإهليلج. |
| startAngle | Single | الزاوية بالدرجات مقاسة باتجاه عقارب الساعة من محور x إلى نقطة بدء القوس. |
| sweepAngle | Single | الزاوية بالدرجات مقاسة باتجاه عقارب الساعة من معامل startAngle إلى نقطة النهاية للقوس. |

### انظر أيضًا

* class [Pen](../../pen/)
* struct [RectangleF](../../rectanglef/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## DrawArc(Pen, float, float, float, float, float, float) {#drawarc_1}

يرسم قوسًا يمثل جزءًا من إهليلج محدد بواسطة زوج من الإحداثيات وعرض وارتفاع.

```csharp
public void DrawArc(Pen pen, float x, float y, float width, float height, float startAngle, 
    float sweepAngle)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| قلم | Pen | Pen التي تحدد اللون والعرض والنمط للقوس. |
| x | Single | الإحداثي السيني للزاوية العلوية اليسرى للمستطيل الذي يحدد القطع الناقص. |
| y | Single | الإحداثي الصادي للزاوية العلوية اليسرى للمستطيل الذي يحدد القطع الناقص. |
| العرض | Single | عرض المستطيل الذي يحدد القطع الناقص. |
| الارتفاع | Single | ارتفاع المستطيل الذي يحدد القطع الناقص. |
| startAngle | Single | الزاوية بالدرجات مقاسة باتجاه عقارب الساعة من محور x إلى نقطة بدء القوس. |
| sweepAngle | Single | الزاوية بالدرجات مقاسة باتجاه عقارب الساعة من معامل startAngle إلى نقطة النهاية للقوس. |

### انظر أيضًا

* class [Pen](../../pen/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


