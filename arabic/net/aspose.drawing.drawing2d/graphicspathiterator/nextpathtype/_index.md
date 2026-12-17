---
title: "GraphicsPathIterator.NextPathType"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "طريقة GraphicsPathIterator. تُرجع الفهرس الابتدائي والفهرس النهائي للمجموعة التالية من نقاط البيانات التي لها نفس النوع"
type: docs
weight: 90
url: /ar/net/aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/
---
## GraphicsPathIterator.NextPathType method

يحصل على فهرس البداية وفهرس النهاية للمجموعة التالية من نقاط البيانات التي جميعها من نفس النوع.

```csharp
public int NextPathType(out byte pathType, out int startIndex, out int endIndex)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| pathType | Byte& | [out] يتلقى نوع النقطة المشترك لجميع النقاط في المجموعة. يمكن استرجاع الأنواع الممكنة من تعداد PathPointType. |
| startIndex | Int32& | [out] يتلقى الفهرس الابتدائي لمجموعة النقاط. |
| endIndex | Int32& | [out] يتلقى الفهرس النهائي لمجموعة النقاط. |

### قيمة الإرجاع

هذه الطريقة تُعيد عدد نقاط البيانات في المجموعة. إذا لم تعد هناك مجموعات أخرى في المسار، تُعيد هذه الطريقة 0.

### انظر أيضًا

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


