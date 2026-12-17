---
title: "GraphicsPathIterator.NextMarker"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "طريقة GraphicsPathIterator. تزيد الـ GraphicsPathIterator إلى العلامة التالية في المسار وتعيد فهارس البداية والنهاية عبر معلمات الإخراج."
type: docs
weight: 80
url: /ar/net/aspose.drawing.drawing2d/graphicspathiterator/nextmarker/
---
## NextMarker(out int, out int) {#nextmarker_1}

يزيد الـ [`GraphicsPathIterator`](../) إلى العلامة التالية في المسار ويعيد فهارس البداية والنهاية عبر معلمات [out].

```csharp
public int NextMarker(out int startIndex, out int endIndex)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| startIndex | Int32& | [out] المرجع الصحيح المقدم لهذا المعامل يتلقى فهرس النقطة التي تبدأ مسارًا فرعيًا. |
| endIndex | Int32& | [out] المرجع الصحيح المقدم لهذا المعامل يتلقى فهرس النقطة التي تنهي المسار الفرعي الذي يشير إليه startIndex. |

### قيمة الإرجاع

عدد النقاط بين هذه العلامة والعلامة التالية.

### انظر أيضًا

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextMarker(GraphicsPath) {#nextmarker}

هذا الكائن [`GraphicsPathIterator`](../) لديه كائن [`GraphicsPath`](../../graphicspath/) مرتبط به. هذه الطريقة تزيد الـ [`GraphicsPath`](../../graphicspath/) المرتبط إلى العلامة التالية في مساره وتنسخ جميع النقاط الموجودة بين العلامة الحالية والعلامة التالية (أو نهاية المسار) إلى كائن [`GraphicsPath`](../../graphicspath/) ثانٍ يُمرَّر كمعامل.

```csharp
public int NextMarker(GraphicsPath path)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| path | GraphicsPath | كائن [`GraphicsPath`](../../graphicspath/) الذي ستُنسخ إليه النقاط. |

### قيمة الإرجاع

عدد النقاط بين هذه العلامة والعلامة التالية.

### انظر أيضًا

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


