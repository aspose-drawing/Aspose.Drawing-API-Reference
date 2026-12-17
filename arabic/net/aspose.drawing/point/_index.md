---
title: "بنية Point"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "بنية Aspose.Drawing.Point. تمثل زوجًا مرتبًا من إحداثيات x و y صحيحة يحدد نقطة في مستوى ثنائي الأبعاد"
type: docs
weight: 900
url: /ar/net/aspose.drawing/point/
---
## Point structure

تمثل زوجًا مرتبًا من إحداثيات x و y الصحيحة يحدد نقطة في مستوى ثنائي الأبعاد.

```csharp
public struct Point : IEquatable<Point>
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [Point](point/#constructor_1)(int) | ينشئ مثيلًا جديدًا من بنية `Point` باستخدام إحداثيات محددة بقيمة صحيحة. |
| [Point](point/#constructor)(Size) | ينشئ مثيلًا جديدًا من بنية `Point` من [`Size`](../size/) . |
| [Point](point/#constructor_2)(int, int) | ينشئ مثيلًا جديدًا من بنية `Point` بالإحداثيات المحددة. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [IsEmpty](../../aspose.drawing/point/isempty/) { get; } | يحصل على قيمة تشير إلى ما إذا كانت هذه النقطة Point فارغة. |
| [X](../../aspose.drawing/point/x/) { get; set; } | يحصل أو يضبط إحداثية x لهذه النقطة Point. |
| [Y](../../aspose.drawing/point/y/) { get; set; } | يحصل أو يضبط إحداثية y لهذه النقطة Point. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| static [Add](../../aspose.drawing/point/add/)(Point, Size) | يضيف الـ Size المحدد إلى الـ Point المحدد. |
| static [Ceiling](../../aspose.drawing/point/ceiling/)(PointF) | يحوّل [`PointF`](../pointf/) إلى `Point` عن طريق تطبيق عملية التقريب إلى الأعلى على جميع الإحداثيات. |
| static [Round](../../aspose.drawing/point/round/)(PointF) | يحوّل الـ PointF المحدد إلى كائن Point عن طريق تقريب قيم Point إلى أقرب عدد صحيح. |
| static [Subtract](../../aspose.drawing/point/subtract/)(Point, Size) | ينقل `Point` بالسالب للـ [`Size`](../size/) المعطى . |
| static [Truncate](../../aspose.drawing/point/truncate/)(PointF) | يقوم بتحويل PointF إلى Point عن طريق تنفيذ عملية تقليم على جميع الإحداثيات. |
| override [Equals](../../aspose.drawing/point/equals/#equals_1)(object) | يحدد ما إذا كان هذا Point يحتوي على نفس الإحداثيات مثل الكائن المحدد. |
| [Equals](../../aspose.drawing/point/equals/#equals)(Point) | يفحص ما إذا كان هيكل `Point` الآخر يمتلك نفس موقع هيكل `Point` هذا. |
| override [GetHashCode](../../aspose.drawing/point/gethashcode/)() | يعيد رمز تجزئة لهذا Point. |
| [Offset](../../aspose.drawing/point/offset/#offset)(Point) | ينقل هذا Point بواسطة Point المحدد. |
| [Offset](../../aspose.drawing/point/offset/#offset_1)(int, int) | ينقل هذا Point بالمقدار المحدد. |
| override [ToString](../../aspose.drawing/point/tostring/)() | يقوم بتحويل خصائص هذا `Point` إلى سلسلة قابلة للقراءة البشرية. |
| [operator +](../../aspose.drawing/point/op_addition/) | ينقل `Point` بمقدار [`Size`](../size/) معين . |
| [operator ==](../../aspose.drawing/point/op_equality/) | يقارن كائنين من نوع Point. النتيجة تحدد ما إذا كانت قيم خصائص X و Y لكائنَي Point متساوية. |
| [explicit operator](../../aspose.drawing/point/op_explicit/) | ينشئ [`Size`](../size/) بالإحداثيات الخاصة بـ `Point` المحدد. |
| [implicit operator](../../aspose.drawing/point/op_implicit/) | يقوم بتحويل هيكل Point المحدد إلى هيكل PointF. |
| [operator !=](../../aspose.drawing/point/op_inequality/) | يقارن كائنين من نوع Point. النتيجة تحدد ما إذا كانت قيم خصائص X أو Y لكائنَي Point غير متساوية. |
| [operator -](../../aspose.drawing/point/op_subtraction/) | ينقل `Point` بالسالب للـ [`Size`](../size/) المعطى . |

## الحقول

| الاسم | الوصف |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/point/empty/) | يمثل Point قيم X و Y فيهما صفر. |

### انظر أيضًا

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


