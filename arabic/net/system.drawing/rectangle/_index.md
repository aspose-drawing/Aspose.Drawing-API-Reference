---
title: "هيكل Rectangle"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "System.Drawing.Rectangle struct. يخزن مجموعة من أربعة أعداد صحيحة تمثل موقع وحجم المستطيل"
type: docs
weight: 1000
url: /ar/net/system.drawing/rectangle/
---
## Rectangle structure

يخزن مجموعة من أربعة أعداد صحيحة تمثل الموقع والحجم لمستطيل.

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [Rectangle](rectangle/#constructor_1)(Point, Size) | يُنشئ نسخة جديدة من هيكل `Rectangle` بالموقع والحجم المحددين. |
| [Rectangle](rectangle/#constructor)(int, int, int, int) | يُنشئ نسخة جديدة من بنية Rectangle بالموقع والحجم المحددين. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Bottom](../../system.drawing/rectangle/bottom/) { get; } | يحصل على إحداثي y الذي هو مجموع قيمتي الخاصيتين Y و Height لهذا هيكل Rectangle. |
| [Height](../../system.drawing/rectangle/height/) { get; set; } | يحصل أو يعيّن ارتفاع هذا هيكل Rectangle. |
| [IsEmpty](../../system.drawing/rectangle/isempty/) { get; } | يحصل على قيمة تشير إلى ما إذا كانت جميع الخصائص الرقمية لهذا `Rectangle` تساوي الصفر. |
| [Left](../../system.drawing/rectangle/left/) { get; } | يحصل على إحداثي x للحافة اليسرى لهذا هيكل Rectangle. |
| [Location](../../system.drawing/rectangle/location/) { get; set; } | يحصل أو يعيّن إحداثيات الزاوية العليا اليسرى لهذا هيكل Rectangle. |
| [Right](../../system.drawing/rectangle/right/) { get; } | يحصل على إحداثي x الذي هو مجموع قيمتي الخاصيتين X و Width لهذا هيكل Rectangle. |
| [Size](../../system.drawing/rectangle/size/) { get; set; } | يحصل أو يعيّن حجم هذا Rectangle. |
| [Top](../../system.drawing/rectangle/top/) { get; } | يحصل على إحداثي y للحافة العلوية لهذا هيكل Rectangle. |
| [Width](../../system.drawing/rectangle/width/) { get; set; } | يحصل أو يعيّن عرض هذا هيكل Rectangle. |
| [X](../../system.drawing/rectangle/x/) { get; set; } | يحصل أو يعيّن إحداثي x للزاوية العليا اليسرى لهذا هيكل Rectangle. |
| [Y](../../system.drawing/rectangle/y/) { get; set; } | يحصل أو يعيّن إحداثي y للزاوية العليا اليسرى لهذا هيكل Rectangle. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| static [Ceiling](../../system.drawing/rectangle/ceiling/)(RectangleF) | يقوم بتحويل بنية RectangleF المحددة إلى بنية Rectangle عن طريق تقريب قيم RectangleF إلى أعلى قيمة صحيحة. |
| static [FromLTRB](../../system.drawing/rectangle/fromltrb/)(int, int, int, int) | ينشئ بنية Rectangle مع مواقع الحواف المحددة. |
| static [Inflate](../../system.drawing/rectangle/inflate/)(Rectangle, int, int) | ينشئ `Rectangle` يتم توسيعه بالمقدار المحدد. |
| static [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle, Rectangle) | يرجع بنية Rectangle ثالثة تمثل تقاطع بنيتين Rectangle أخريين. إذا لم يكن هناك تقاطع، يتم إرجاع Rectangle فارغ. |
| static [Round](../../system.drawing/rectangle/round/)(RectangleF) | يقوم بتحويل RectangleF المحدد إلى Rectangle عن طريق تقريب قيم RectangleF إلى أقرب قيمة صحيحة. |
| static [Truncate](../../system.drawing/rectangle/truncate/)(RectangleF) | يقوم بتحويل RectangleF المحدد إلى Rectangle عن طريق قطع قيم RectangleF. |
| static [Union](../../system.drawing/rectangle/union/)(Rectangle, Rectangle) | يحصل على بنية Rectangle التي تحتوي على اتحاد بنيتين Rectangle. |
| [Contains](../../system.drawing/rectangle/contains/#contains_1)(Point) | يحدد ما إذا كانت النقطة المحددة موجودة داخل بنية Rectangle هذه. |
| [Contains](../../system.drawing/rectangle/contains/#contains_2)(Rectangle) | يحدد ما إذا كانت المنطقة المستطيلة التي يمثلها *rect* موجودة بالكامل داخل المنطقة المستطيلة التي يمثلها هذا `Rectangle`. |
| [Contains](../../system.drawing/rectangle/contains/#contains)(int, int) | يحدد ما إذا كانت النقطة المحددة موجودة داخل بنية Rectangle هذه. |
| override [Equals](../../system.drawing/rectangle/equals/#equals_1)(object) | يفحص ما إذا كان obj بنية Rectangle ذات الموقع والحجم نفسه لبنية Rectangle هذه. |
| [Equals](../../system.drawing/rectangle/equals/#equals)(Rectangle) | يفحص ما إذا كانت بنية `Rectangle` الأخرى لها نفس الموقع والحجم لبنية `Rectangle` هذه. |
| override [GetHashCode](../../system.drawing/rectangle/gethashcode/)() | يرجع رمز التجزئة (hash code) لهذه البنية Rectangle. لمزيد من المعلومات حول استخدام رموز التجزئة، راجع GetHashCode. |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate_1)(Size) | يكبر هذا Rectangle بالمقدار المحدد. |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate)(int, int) | يكبر هذا Rectangle بالمقدار المحدد. |
| [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle) | يستبدل هذا Rectangle بالتقاطع بينه وبين Rectangle المحدد. |
| [IntersectsWith](../../system.drawing/rectangle/intersectswith/)(Rectangle) | يحدد ما إذا كان هذا المستطيل يتقاطع مع *rect*. |
| [Offset](../../system.drawing/rectangle/offset/#offset_1)(Point) | يضبط موقع هذا المستطيل بالمقدار المحدد. |
| [Offset](../../system.drawing/rectangle/offset/#offset)(int, int) | يضبط موقع هذا المستطيل بالمقدار المحدد. |
| override [ToString](../../system.drawing/rectangle/tostring/)() | يقوم بتحويل خصائص هذا `Rectangle` إلى سلسلة قابلة للقراءة البشرية. |
| [operator ==](../../system.drawing/rectangle/op_equality/) | يفحص ما إذا كانت بنيتا Rectangle لهما نفس الموقع والحجم. |
| [operator !=](../../system.drawing/rectangle/op_inequality/) | يفحص ما إذا كانت بنيتا Rectangle تختلفان في الموقع أو الحجم. |

## الحقول

| الاسم | الوصف |
| --- | --- |
| static readonly [Empty](../../system.drawing/rectangle/empty/) | يمثل بنية Rectangle مع ترك خصائصها غير مبدئية. |

### انظر أيضًا

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


