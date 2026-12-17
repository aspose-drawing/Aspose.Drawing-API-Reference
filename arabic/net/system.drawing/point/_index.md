---
title: "بنية Point"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "الهيكل System.Drawing.Point. يمثل زوجًا مرتبًا من إحداثيات x و y صحيحة يحدد نقطة في مستوى ثنائي الأبعاد"
type: docs
weight: 900
url: /ar/net/system.drawing/point/
---
## Point structure

تمثل زوجًا مرتبًا من إحداثيات x و y الصحيحة يحدد نقطة في مستوى ثنائي الأبعاد.

```csharp
public struct Point : IEquatable<Point>
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [Point](point/#constructor)(int) | ينشئ مثيلًا جديدًا من بنية `Point` باستخدام إحداثيات محددة بقيمة صحيحة. |
| [Point](point/#constructor_2)(Size) | ينشئ مثيلًا جديدًا من بنية `Point` من [`Size`](../size/) . |
| [Point](point/#constructor_1)(int, int) | ينشئ مثيلًا جديدًا من بنية `Point` بالإحداثيات المحددة. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [IsEmpty](../../system.drawing/point/isempty/) { get; } | يحصل على قيمة تشير إلى ما إذا كانت هذه النقطة Point فارغة. |
| [X](../../system.drawing/point/x/) { get; set; } | يحصل أو يضبط إحداثية x لهذه النقطة Point. |
| [Y](../../system.drawing/point/y/) { get; set; } | يحصل أو يضبط إحداثية y لهذه النقطة Point. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| static [Add](../../system.drawing/point/add/)(Point, Size) | يضيف الـ Size المحدد إلى الـ Point المحدد. |
| static [Ceiling](../../system.drawing/point/ceiling/)(PointF) | يحوّل [`PointF`](../pointf/) إلى `Point` عن طريق تطبيق عملية التقريب إلى الأعلى على جميع الإحداثيات. |
| static [Round](../../system.drawing/point/round/)(PointF) | يحوّل الـ PointF المحدد إلى كائن Point عن طريق تقريب قيم Point إلى أقرب عدد صحيح. |
| static [Subtract](../../system.drawing/point/subtract/)(Point, Size) | ينقل `Point` بالسالب للـ [`Size`](../size/) المعطى . |
| static [Truncate](../../system.drawing/point/truncate/)(PointF) | يقوم بتحويل PointF إلى Point عن طريق تنفيذ عملية تقليم على جميع الإحداثيات. |
| override [Equals](../../system.drawing/point/equals/#equals_1)(object) | يحدد ما إذا كان هذا Point يحتوي على نفس الإحداثيات مثل الكائن المحدد. |
| [Equals](../../system.drawing/point/equals/#equals)(Point) | يفحص ما إذا كان هيكل `Point` الآخر يمتلك نفس موقع هيكل `Point` هذا. |
| override [GetHashCode](../../system.drawing/point/gethashcode/)() | يعيد رمز تجزئة لهذا Point. |
| [Offset](../../system.drawing/point/offset/#offset_1)(Point) | ينقل هذا Point بواسطة Point المحدد. |
| [Offset](../../system.drawing/point/offset/#offset)(int, int) | ينقل هذا Point بالمقدار المحدد. |
| override [ToString](../../system.drawing/point/tostring/)() | يقوم بتحويل خصائص هذا `Point` إلى سلسلة قابلة للقراءة البشرية. |
| [operator +](../../system.drawing/point/op_addition/) | ينقل `Point` بمقدار [`Size`](../size/) معين . |
| [operator ==](../../system.drawing/point/op_equality/) | يقارن كائنين من نوع Point. النتيجة تحدد ما إذا كانت قيم خصائص X و Y لكائنَي Point متساوية. |
| [explicit operator](../../system.drawing/point/op_explicit/) | ينشئ [`Size`](../size/) بالإحداثيات الخاصة بـ `Point` المحدد. |
| [implicit operator](../../system.drawing/point/op_implicit/) | يقوم بتحويل هيكل Point المحدد إلى هيكل PointF. |
| [operator !=](../../system.drawing/point/op_inequality/) | يقارن كائنين من نوع Point. النتيجة تحدد ما إذا كانت قيم خصائص X أو Y لكائنَي Point غير متساوية. |
| [operator -](../../system.drawing/point/op_subtraction/) | ينقل `Point` بالسالب للـ [`Size`](../size/) المعطى . |

## الحقول

| الاسم | الوصف |
| --- | --- |
| static readonly [Empty](../../system.drawing/point/empty/) | يمثل Point قيم X و Y فيهما صفر. |

### انظر أيضًا

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


