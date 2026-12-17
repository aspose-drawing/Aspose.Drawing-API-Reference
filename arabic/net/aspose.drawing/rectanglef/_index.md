---
title: "الهيكل RectangleF"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "الهيكل Aspose.Drawing.RectangleF. يخزن مجموعة من أربعة أعداد عائمة تمثل موقع وحجم المستطيل. للوظائف المتقدمة للمنطقة استخدم كائن Region"
type: docs
weight: 1010
url: /ar/net/aspose.drawing/rectanglef/
---
## RectangleF structure

يخزن مجموعة من أربعة أعداد عائمة تمثل موقع وحجم المستطيل. للوظائف المتقدمة للمنطقة، استخدم كائن Region.

```csharp
public struct RectangleF : IEquatable<RectangleF>
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [RectangleF](rectanglef/#constructor)(PointF, SizeF) | يُنشئ مثيلاً جديدًا لهياكل RectangleF بالموقع والحجم المحددين. |
| [RectangleF](rectanglef/#constructor_1)(float, float, float, float) | يُنشئ مثيلاً جديدًا لهياكل RectangleF بالموقع والحجم المحددين. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Bottom](../../aspose.drawing/rectanglef/bottom/) { get; } | يحصل على إحداثي y الذي هو مجموع Y و Height لهذا الهيكل RectangleF. |
| [Height](../../aspose.drawing/rectanglef/height/) { get; set; } | يحصل أو يعيّن ارتفاع هذا الهيكل RectangleF. |
| [IsEmpty](../../aspose.drawing/rectanglef/isempty/) { get; } | يحصل على قيمة تشير إلى ما إذا كانت خاصية Width أو Height لهذا الهيكل RectangleF تساوي صفر. |
| [Left](../../aspose.drawing/rectanglef/left/) { get; } | يحصل على إحداثي x للحافة اليسرى لهذا الهيكل RectangleF. |
| [Location](../../aspose.drawing/rectanglef/location/) { get; set; } | يحصل أو يعيّن إحداثيات الزاوية العلوية اليسرى لهذا الهيكل RectangleF. |
| [Right](../../aspose.drawing/rectanglef/right/) { get; } | يحصل على إحداثي x الذي هو مجموع X و Width لهذا الهيكل RectangleF. |
| [Size](../../aspose.drawing/rectanglef/size/) { get; set; } | يحصل أو يعيّن حجم هذا RectangleF. |
| [Top](../../aspose.drawing/rectanglef/top/) { get; } | يحصل على إحداثي y للحافة العلوية لهذا الهيكل RectangleF. |
| [Width](../../aspose.drawing/rectanglef/width/) { get; set; } | يحصل أو يعيّن عرض هذا الهيكل RectangleF. |
| [X](../../aspose.drawing/rectanglef/x/) { get; set; } | يحصل أو يعيّن إحداثي x للزاوية العلوية اليسرى لهذا الهيكل RectangleF. |
| [Y](../../aspose.drawing/rectanglef/y/) { get; set; } | يحصل أو يعيّن إحداثي x للزاوية العلوية اليسرى لهذا الهيكل RectangleF. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| static [FromLTRB](../../aspose.drawing/rectanglef/fromltrb/)(float, float, float, float) | ينشئ هيكل RectangleF بزاوية علوية يسرى وزاوية سفلية يمنى في المواقع المحددة. |
| static [Inflate](../../aspose.drawing/rectanglef/inflate/)(RectangleF, float, float) | ينشئ ويعيد نسخة موسعة من هيكل RectangleF المحدد. تُوسّع النسخة بالمقدار المحدد. يظل المستطيل الأصلي غير معدل. |
| static [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF, RectangleF) | يعيد هيكل RectangleF يمثل تقاطع مستطيلين. إذا لم يكن هناك تقاطع، يتم إرجاع RectangleF فارغ. |
| static [Union](../../aspose.drawing/rectanglef/union/)(RectangleF, RectangleF) | ينشئ أصغر مستطيل ثالث ممكن يمكنه احتواء المستطيلين الذين يشكلان اتحادًا. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains)(PointF) | يحدد ما إذا كانت النقطة المحددة موجودة داخل هيكل RectangleF هذا. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_1)(RectangleF) | يحدد ما إذا كانت المنطقة المستطيلة التي يمثلها *rect* موجودة بالكامل داخل هيكل RectangleF هذا. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_2)(float, float) | يحدد ما إذا كانت النقطة المحددة موجودة داخل هيكل RectangleF هذا. |
| override [Equals](../../aspose.drawing/rectanglef/equals/#equals_1)(object) | يحدد ما إذا كان الكائن المحدد Object يساوي هذه المثيلة. |
| [Equals](../../aspose.drawing/rectanglef/equals/#equals)(RectangleF) | يفحص ما إذا كان هيكل `RectangleF` الآخر يملك نفس الموقع والحجم لهذا الهيكل `RectangleF`. |
| override [GetHashCode](../../aspose.drawing/rectanglef/gethashcode/)() | يعيد رمز تجزئة لهذه المثيلة. |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate)(SizeF) | يوسّع هذا RectangleF بالمقدار المحدد. |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate_1)(float, float) | يوسّع هيكل RectangleF هذا بالمقدار المحدد. |
| [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF) | يستبدل هيكل RectangleF هذا بتقاطع نفسه مع هيكل RectangleF المحدد. |
| [IntersectsWith](../../aspose.drawing/rectanglef/intersectswith/)(RectangleF) | يحدد ما إذا كان هذا المستطيل يتقاطع مع *rect*. |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset)(PointF) | يضبط موقع هذا المستطيل بالمقدار المحدد. |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset_1)(float, float) | يضبط موقع هذا المستطيل بالمقدار المحدد. |
| override [ToString](../../aspose.drawing/rectanglef/tostring/)() | يقوم بتحويل خصائص هذا [`Rectangle`](../rectangle/) إلى سلسلة قابلة للقراءة البشرية. |
| [operator ==](../../aspose.drawing/rectanglef/op_equality/) | يفحص ما إذا كان هيكلا RectangleF اثنان لهما موقع وحجم متساويين. |
| [implicit operator](../../aspose.drawing/rectanglef/op_implicit/) | يقوم بتحويل هيكل Rectangle المحدد إلى هيكل RectangleF. |
| [operator !=](../../aspose.drawing/rectanglef/op_inequality/) | يفحص ما إذا كان هيكلا RectangleF اثنان يختلفان في الموقع أو الحجم. |

## الحقول

| الاسم | الوصف |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectanglef/empty/) | يمثل مثيلاً لفئة RectangleF مع الأعضاء غير مهيئين. |

### انظر أيضًا

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


