---
title: "الهيكل RectangleF"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "System.Drawing.RectangleF struct. يخزن مجموعة من أربعة أعداد عائمة تمثل موقع وحجم المستطيل. لاستخدام وظائف المنطقة المتقدمة استخدم كائن Region"
type: docs
weight: 1010
url: /ar/net/system.drawing/rectanglef/
---
## RectangleF structure

يخزن مجموعة من أربعة أعداد عائمة تمثل موقع وحجم المستطيل. للوظائف المتقدمة للمنطقة، استخدم كائن Region.

```csharp
public struct RectangleF : IEquatable<RectangleF>
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [RectangleF](rectanglef/#constructor_1)(PointF, SizeF) | يُنشئ مثيلاً جديدًا لهياكل RectangleF بالموقع والحجم المحددين. |
| [RectangleF](rectanglef/#constructor)(float, float, float, float) | يُنشئ مثيلاً جديدًا لهياكل RectangleF بالموقع والحجم المحددين. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Bottom](../../system.drawing/rectanglef/bottom/) { get; } | يحصل على إحداثي y الذي هو مجموع Y و Height لهذا الهيكل RectangleF. |
| [Height](../../system.drawing/rectanglef/height/) { get; set; } | يحصل أو يعيّن ارتفاع هذا الهيكل RectangleF. |
| [IsEmpty](../../system.drawing/rectanglef/isempty/) { get; } | يحصل على قيمة تشير إلى ما إذا كانت خاصية Width أو Height لهذا الهيكل RectangleF تساوي صفر. |
| [Left](../../system.drawing/rectanglef/left/) { get; } | يحصل على إحداثي x للحافة اليسرى لهذا الهيكل RectangleF. |
| [Location](../../system.drawing/rectanglef/location/) { get; set; } | يحصل أو يعيّن إحداثيات الزاوية العلوية اليسرى لهذا الهيكل RectangleF. |
| [Right](../../system.drawing/rectanglef/right/) { get; } | يحصل على إحداثي x الذي هو مجموع X و Width لهذا الهيكل RectangleF. |
| [Size](../../system.drawing/rectanglef/size/) { get; set; } | يحصل أو يعيّن حجم هذا RectangleF. |
| [Top](../../system.drawing/rectanglef/top/) { get; } | يحصل على إحداثي y للحافة العلوية لهذا الهيكل RectangleF. |
| [Width](../../system.drawing/rectanglef/width/) { get; set; } | يحصل أو يعيّن عرض هذا الهيكل RectangleF. |
| [X](../../system.drawing/rectanglef/x/) { get; set; } | يحصل أو يعيّن إحداثي x للزاوية العلوية اليسرى لهذا الهيكل RectangleF. |
| [Y](../../system.drawing/rectanglef/y/) { get; set; } | يحصل أو يعيّن إحداثي x للزاوية العلوية اليسرى لهذا الهيكل RectangleF. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| static [FromLTRB](../../system.drawing/rectanglef/fromltrb/)(float, float, float, float) | ينشئ هيكل RectangleF بزاوية علوية يسرى وزاوية سفلية يمنى في المواقع المحددة. |
| static [Inflate](../../system.drawing/rectanglef/inflate/)(RectangleF, float, float) | ينشئ ويعيد نسخة موسعة من هيكل RectangleF المحدد. تُوسّع النسخة بالمقدار المحدد. يظل المستطيل الأصلي غير معدل. |
| static [Intersect](../../system.drawing/rectanglef/intersect/)(RectangleF, RectangleF) | يعيد هيكل RectangleF يمثل تقاطع مستطيلين. إذا لم يكن هناك تقاطع، يتم إرجاع RectangleF فارغ. |
| static [Union](../../system.drawing/rectanglef/union/)(RectangleF, RectangleF) | ينشئ أصغر مستطيل ثالث ممكن يمكنه احتواء المستطيلين الذين يشكلان اتحادًا. |
| [Contains](../../system.drawing/rectanglef/contains/#contains_1)(PointF) | يحدد ما إذا كانت النقطة المحددة موجودة داخل هيكل RectangleF هذا. |
| [Contains](../../system.drawing/rectanglef/contains/#contains_2)(RectangleF) | يحدد ما إذا كانت المنطقة المستطيلة التي يمثلها *rect* موجودة بالكامل داخل هيكل RectangleF هذا. |
| [Contains](../../system.drawing/rectanglef/contains/#contains)(float, float) | يحدد ما إذا كانت النقطة المحددة موجودة داخل هيكل RectangleF هذا. |
| override [Equals](../../system.drawing/rectanglef/equals/#equals_1)(object) | يحدد ما إذا كان الكائن المحدد Object يساوي هذه المثيلة. |
| [Equals](../../system.drawing/rectanglef/equals/#equals)(RectangleF) | يفحص ما إذا كان هيكل `RectangleF` الآخر يملك نفس الموقع والحجم لهذا الهيكل `RectangleF`. |
| override [GetHashCode](../../system.drawing/rectanglef/gethashcode/)() | يعيد رمز تجزئة لهذه المثيلة. |
| [Inflate](../../system.drawing/rectanglef/inflate/#inflate_1)(SizeF) | يوسّع هذا RectangleF بالمقدار المحدد. |
| [Inflate](../../system.drawing/rectanglef/inflate/#inflate)(float, float) | يوسّع هيكل RectangleF هذا بالمقدار المحدد. |
| [Intersect](../../system.drawing/rectanglef/intersect/)(RectangleF) | يستبدل هيكل RectangleF هذا بتقاطع نفسه مع هيكل RectangleF المحدد. |
| [IntersectsWith](../../system.drawing/rectanglef/intersectswith/)(RectangleF) | يحدد ما إذا كان هذا المستطيل يتقاطع مع *rect*. |
| [Offset](../../system.drawing/rectanglef/offset/#offset_1)(PointF) | يضبط موقع هذا المستطيل بالمقدار المحدد. |
| [Offset](../../system.drawing/rectanglef/offset/#offset)(float, float) | يضبط موقع هذا المستطيل بالمقدار المحدد. |
| override [ToString](../../system.drawing/rectanglef/tostring/)() | يقوم بتحويل خصائص هذا [`Rectangle`](../rectangle/) إلى سلسلة قابلة للقراءة البشرية. |
| [operator ==](../../system.drawing/rectanglef/op_equality/) | يفحص ما إذا كان هيكلا RectangleF اثنان لهما موقع وحجم متساويين. |
| [implicit operator](../../system.drawing/rectanglef/op_implicit/) | يقوم بتحويل هيكل Rectangle المحدد إلى هيكل RectangleF. |
| [operator !=](../../system.drawing/rectanglef/op_inequality/) | يفحص ما إذا كان هيكلا RectangleF اثنان يختلفان في الموقع أو الحجم. |

## الحقول

| الاسم | الوصف |
| --- | --- |
| static readonly [Empty](../../system.drawing/rectanglef/empty/) | يمثل مثيلاً لفئة RectangleF مع الأعضاء غير مهيئين. |

### انظر أيضًا

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


