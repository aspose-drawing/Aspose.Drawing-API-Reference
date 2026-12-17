---
title: "GraphicsPathIterator.NextSubpath"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "GraphicsPathIterator method. تحرك الـ GraphicsPathIterator إلى المسار الفرعي التالي في المسار. يتم تضمين فهرس البداية وفهرس النهاية للمسار الفرعي التالي في معلمات الإخراج."
type: docs
weight: 100
url: /ar/net/aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/
---
## NextSubpath(out int, out int, out bool) {#nextsubpath_1}

تحرك الـ [`GraphicsPathIterator`](../) إلى المسار الفرعي التالي في المسار. يتم تضمين فهرس البداية وفهرس النهاية للمسار الفرعي التالي في معلمات [out].

```csharp
public int NextSubpath(out int startIndex, out int endIndex, out bool isClosed)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| startIndex | Int32& | [out] يتلقى فهرس البداية للمسار الفرعي التالي. |
| endIndex | Int32& | [out] يتلقى فهرس النهاية للمسار الفرعي التالي. |
| isClosed | Boolean& | [out] يوضح ما إذا كان المسار الفرعي مغلقًا. |

### قيمة الإرجاع

عدد نقاط البيانات في الشكل المسترجع (المسار الفرعي). إذا لم يتبقَ أي أشكال للاسترجاع، يتم إرجاع الصفر.

### انظر أيضًا

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextSubpath(GraphicsPath, out bool) {#nextsubpath}

يحصل على الشكل (المسار الفرعي) التالي من المسار المرتبط بهذا [`GraphicsPathIterator`](../).

```csharp
public int NextSubpath(GraphicsPath path, out bool isClosed)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| path | GraphicsPath | كائن [`GraphicsPath`](../../graphicspath/) الذي يجب ضبط نقاط بياناته لتطابق نقاط بيانات الشكل المسترجع (المسار الفرعي) لهذا المتكرر. |
| isClosed | Boolean& | [out] يوضح ما إذا كان المسار الفرعي الحالي مغلقًا. يكون صحيحًا إذا كان الشكل مغلقًا، وإلا يكون خطأ. |

### قيمة الإرجاع

عدد نقاط البيانات في الشكل المسترجع (المسار الفرعي). إذا لم يتبقَ أي أشكال للاسترجاع، يتم إرجاع الصفر.

### انظر أيضًا

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


