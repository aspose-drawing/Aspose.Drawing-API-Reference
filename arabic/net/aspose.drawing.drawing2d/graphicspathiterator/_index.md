---
title: "فئة GraphicsPathIterator"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "Aspose.Drawing.Drawing2D.GraphicsPathIterator class. يوفر القدرة على التنقل عبر المسارات الفرعية في GraphicsPath واختبار أنواع الأشكال الموجودة في كل مسار فرعي. لا يمكن توريث هذه الفئة"
type: docs
weight: 240
url: /ar/net/aspose.drawing.drawing2d/graphicspathiterator/
---
## GraphicsPathIterator class

يوفر القدرة على التنقل عبر المسارات الفرعية في GraphicsPath واختبار أنواع الأشكال الموجودة في كل مسار فرعي. لا يمكن وراثة هذه الفئة.

```csharp
public sealed class GraphicsPathIterator : IDisposable
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [GraphicsPathIterator](graphicspathiterator/)(GraphicsPath) | ينشئ مثيلًا جديدًا من الفئة `GraphicsPathIterator`. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Count](../../aspose.drawing.drawing2d/graphicspathiterator/count/) { get; } | يحصل على عدد النقاط في المسار. |
| [SubpathCount](../../aspose.drawing.drawing2d/graphicspathiterator/subpathcount/) { get; } | يحصل على عدد المسارات الفرعية في المسار. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [CopyData](../../aspose.drawing.drawing2d/graphicspathiterator/copydata/)(ref PointF[], ref byte[], int, int) | ينسخ مصفوفات الخاصيتين GraphicsPath.PathPoints و GraphicsPath.PathTypes من الـ [`GraphicsPath`](../graphicspath/) المرتبط إلى المصفوفتين المحددتين. |
| [Dispose](../../aspose.drawing.drawing2d/graphicspathiterator/dispose/)() | ينفّذ مهامًا معرفة من قبل التطبيق مرتبطة بتحرير أو إلغاء أو إعادة ضبط الموارد غير المُدارة. |
| [Enumerate](../../aspose.drawing.drawing2d/graphicspathiterator/enumerate/)(ref PointF[], ref byte[]) | ينسخ مصفوفات الخاصيتين GraphicsPath.PathPoints و GraphicsPath.PathTypes من الـ [`GraphicsPath`](../graphicspath/) المرتبط إلى المصفوفتين المحددتين. |
| [HasCurve](../../aspose.drawing.drawing2d/graphicspathiterator/hascurve/)() | يشير إلى ما إذا كان المسار المرتبط بهذا `GraphicsPathIterator` يحتوي على منحنى. |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker)(GraphicsPath) | هذا الكائن `GraphicsPathIterator` يحتوي على كائن [`GraphicsPath`](../graphicspath/) مرتبط به. تقوم هذه الطريقة بزيادة الـ [`GraphicsPath`](../graphicspath/) المرتبط إلى العلامة التالية في مساره وتنسخ جميع النقاط الموجودة بين العلامة الحالية والعلامة التالية (أو نهاية المسار) إلى كائن [`GraphicsPath`](../graphicspath/) ثانٍ يتم تمريره كمعامل. |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker_1)(out int, out int) | يزيد `GraphicsPathIterator` إلى العلامة التالية في المسار ويعيد فهارس البداية والنهاية عبر معاملات [out]. |
| [NextPathType](../../aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/)(out byte, out int, out int) | يحصل على فهرس البداية وفهرس النهاية للمجموعة التالية من نقاط البيانات التي جميعها من نفس النوع. |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath)(GraphicsPath, out bool) | يحصل على الشكل التالي (المسار الفرعي) من المسار المرتبط بهذا `GraphicsPathIterator`. |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath_1)(out int, out int, out bool) | ينقل `GraphicsPathIterator` إلى المسار الفرعي التالي في المسار. فهارسا البداية والنهاية للمسار الفرعي التالي موجودان في معاملات [out]. |
| [Rewind](../../aspose.drawing.drawing2d/graphicspathiterator/rewind/)() | يعيد هذا `GraphicsPathIterator` إلى بداية مساره المرتبط. |

### انظر أيضًا

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


