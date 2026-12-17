---
title: "GraphicsPath.Flatten"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "طريقة GraphicsPath. تحول كل منحنى في هذا المسار إلى سلسلة من القطع الخطية المتصلة."
type: docs
weight: 250
url: /ar/net/aspose.drawing.drawing2d/graphicspath/flatten/
---
## Flatten() {#flatten}

يحوّل كل منحنى في هذا المسار إلى سلسلة من مقاطع الخط المتصلة.

```csharp
public void Flatten()
```

### انظر أيضًا

* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix) {#flatten_1}

يطبق التحويل المحدد ثم يحوّل كل منحنى في هذا `GraphicsPath`.

```csharp
public void Flatten(Matrix matrix)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| matrix | Matrix | مصفوفة Matrix تُستخدم لتحويل هذا GraphicsPath قبل التسوية. |

### انظر أيضًا

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix, float) {#flatten_2}

يحوّل كل منحنى في هذا `GraphicsPath` إلى سلسلة من مقاطع الخط المتصلة.

```csharp
public void Flatten(Matrix matrix, float flatness)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| matrix | Matrix | مصفوفة Matrix تُستخدم لتحويل هذا GraphicsPath قبل التسوية. |
| flatness | Single | تحدد الحد الأقصى للخطأ المسموح بين المنحنى وتقريبه المسطح. القيمة الافتراضية هي 0.25. تقليل قيمة السطحية سيزيد عدد القطع الخطية في التقريب. |

### انظر أيضًا

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


