---
title: "GraphicsPathIterator.CopyData"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "طريقة GraphicsPathIterator. تنسخ خاصية GraphicsPath.PathPoints ومصفوفات خاصية GraphicsPath.PathTypes للـ GraphicsPath المرتبط إلى المصفوفتين المحددتين."
type: docs
weight: 40
url: /ar/net/aspose.drawing.drawing2d/graphicspathiterator/copydata/
---
## GraphicsPathIterator.CopyData method

تنسخ خاصية GraphicsPath.PathPoints ومصفوفات خاصية GraphicsPath.PathTypes للـ [`GraphicsPath`](../../graphicspath/) المرتبط إلى المصفوفتين المحددتين.

```csharp
public int CopyData(ref PointF[] points, ref byte[] types, int startIndex, int endIndex)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| نقاط | PointF[]& | عند الإرجاع، يحتوي على مصفوفة من هياكل System.Drawing.PointF التي تمثل النقاط في المسار. |
| أنواع | Byte[]& | عند الإرجاع، يحتوي على مصفوفة من البايتات التي تمثل أنواع النقاط في المسار. |
| startIndex | Int32 | يحدد الفهرس الابتدائي للمصفوفات. |
| endIndex | Int32 | يحدد الفهرس النهائي للمصفوفات. |

### قيمة الإرجاع

عدد النقاط المنقولة.

### انظر أيضًا

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


