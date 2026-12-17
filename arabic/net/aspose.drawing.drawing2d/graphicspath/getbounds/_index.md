---
title: "GraphicsPath.GetBounds"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "طريقة GraphicsPath. تُرجع مستطيلًا يحد هذا GraphicsPath"
type: docs
weight: 260
url: /ar/net/aspose.drawing.drawing2d/graphicspath/getbounds/
---
## GetBounds() {#getbounds}

يرجع مستطيلًا يحد هذا `GraphicsPath`.

```csharp
public RectangleF GetBounds()
```

### قيمة الإرجاع

مستطيل RectangleF يمثل مستطيلًا يحد هذا GraphicsPath.

### انظر أيضًا

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## GetBounds(Matrix) {#getbounds_1}

يرجع مستطيلًا يحد هذا `GraphicsPath` عندما يتم تحويل هذا المسار بالمصفوفة المحددة `Matrix`.

```csharp
public RectangleF GetBounds(Matrix matrix)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| matrix | Matrix | المصفوفة Matrix التي تحدد تحويلًا يُطبق على هذا المسار قبل حساب المستطيل الحدودي. هذا المسار لا يتحول بشكل دائم؛ يُستخدم التحويل فقط أثناء عملية حساب المستطيل الحدودي. |

### قيمة الإرجاع

مستطيل RectangleF يمثل مستطيلًا يحد هذا GraphicsPath.

### انظر أيضًا

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## GetBounds(Matrix, Pen) {#getbounds_2}

يرجع مستطيلًا يحد هذا `GraphicsPath` عندما يتم تحويل المسار الحالي بالمصفوفة المحددة `Matrix` ورسمه بالقلم المحدد `Pen`.

```csharp
public RectangleF GetBounds(Matrix matrix, Pen pen)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| matrix | Matrix | المصفوفة Matrix التي تحدد تحويلًا يُطبق على هذا المسار قبل حساب المستطيل الحدودي. هذا المسار لا يتحول بشكل دائم؛ يُستخدم التحويل فقط أثناء عملية حساب المستطيل الحدودي. |
| قلم | Pen | القلم Pen المستخدم لرسم GraphicsPath. |

### قيمة الإرجاع

مستطيل RectangleF يمثل مستطيلًا يحد هذا GraphicsPath.

### انظر أيضًا

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


