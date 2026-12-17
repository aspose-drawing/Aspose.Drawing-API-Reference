---
title: "GraphicsPath.Widen"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "طريقة GraphicsPath. تضيف حدودًا إضافية إلى المسار"
type: docs
weight: 360
url: /ar/net/aspose.drawing.drawing2d/graphicspath/widen/
---
## Widen(Pen) {#widen}

يضيف مخططًا إضافيًا إلى المسار.

```csharp
public void Widen(Pen pen)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| قلم | Pen | قلم يحدد العرض بين الحدود الأصلية للمسار والحدود الجديدة التي تنشئها هذه الطريقة. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| NotImplementedException | الطريقة غير مُنفذة. |

### انظر أيضًا

* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix) {#widen_1}

يضيف مخططًا إضافيًا إلى GraphicsPath.

```csharp
public void Widen(Pen pen, Matrix matrix)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| قلم | Pen | قلم يحدد العرض بين الحدود الأصلية للمسار والحدود الجديدة التي تنشئها هذه الطريقة. |
| matrix | Matrix | مصفوفة تحدد تحويلًا لتطبيقه على المسار قبل توسيعه. |

### انظر أيضًا

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix, float) {#widen_2}

يستبدل هذا GraphicsPath بمنحنيات تحيط بالمنطقة التي تُملأ عندما يُرسم هذا المسار بالقلم المحدد.

```csharp
public void Widen(Pen pen, Matrix matrix, float flatness)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| قلم | Pen | قلم يحدد العرض بين الحدود الأصلية للمسار والحدود الجديدة التي تنشئها هذه الطريقة. |
| matrix | Matrix | مصفوفة تحدد تحويلًا لتطبيقه على المسار قبل توسيعه. |
| flatness | Single | قيمة تحدد السطحية للمنحنيات. |

## ملاحظات

تنفيذ MS System.Drawing يستدعي Flatten() داخل Widen() أو يستخدم نفس الخوارزمية. تنفيذ Aspose.Drawing يستخدم خوارزمية Skia دون استبدال المنحنيات بمقاطع خطية. يتجاهل معامل `flatness`.

### انظر أيضًا

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


