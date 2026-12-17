---
title: "هيكل Rectangle"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "`Aspose.Drawing.Rectangle` هيكل. يخزن مجموعة من أربعة أعداد صحيحة تمثل الموقع والحجم لمستطيل"
type: docs
weight: 1000
url: /ar/net/aspose.drawing/rectangle/
---
## Rectangle structure

يخزن مجموعة من أربعة أعداد صحيحة تمثل الموقع والحجم لمستطيل.

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [Rectangle](rectangle/#constructor)(Point, Size) | يُنشئ نسخة جديدة من هيكل `Rectangle` بالموقع والحجم المحددين. |
| [Rectangle](rectangle/#constructor_1)(int, int, int, int) | يُنشئ نسخة جديدة من بنية Rectangle بالموقع والحجم المحددين. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Bottom](../../aspose.drawing/rectangle/bottom/) { get; } | يحصل على إحداثي y الذي هو مجموع قيمتي الخاصيتين Y و Height لهذا هيكل Rectangle. |
| [Height](../../aspose.drawing/rectangle/height/) { get; set; } | يحصل أو يعيّن ارتفاع هذا هيكل Rectangle. |
| [IsEmpty](../../aspose.drawing/rectangle/isempty/) { get; } | يحصل على قيمة تشير إلى ما إذا كانت جميع الخصائص الرقمية لهذا `Rectangle` تساوي الصفر. |
| [Left](../../aspose.drawing/rectangle/left/) { get; } | يحصل على إحداثي x للحافة اليسرى لهذا هيكل Rectangle. |
| [Location](../../aspose.drawing/rectangle/location/) { get; set; } | يحصل أو يعيّن إحداثيات الزاوية العليا اليسرى لهذا هيكل Rectangle. |
| [Right](../../aspose.drawing/rectangle/right/) { get; } | يحصل على إحداثي x الذي هو مجموع قيمتي الخاصيتين X و Width لهذا هيكل Rectangle. |
| [Size](../../aspose.drawing/rectangle/size/) { get; set; } | يحصل أو يعيّن حجم هذا Rectangle. |
| [Top](../../aspose.drawing/rectangle/top/) { get; } | يحصل على إحداثي y للحافة العلوية لهذا هيكل Rectangle. |
| [Width](../../aspose.drawing/rectangle/width/) { get; set; } | يحصل أو يعيّن عرض هذا هيكل Rectangle. |
| [X](../../aspose.drawing/rectangle/x/) { get; set; } | يحصل أو يعيّن إحداثي x للزاوية العليا اليسرى لهذا هيكل Rectangle. |
| [Y](../../aspose.drawing/rectangle/y/) { get; set; } | يحصل أو يعيّن إحداثي y للزاوية العليا اليسرى لهذا هيكل Rectangle. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| static [Ceiling](../../aspose.drawing/rectangle/ceiling/)(RectangleF) | يقوم بتحويل بنية RectangleF المحددة إلى بنية Rectangle عن طريق تقريب قيم RectangleF إلى أعلى قيمة صحيحة. |
| static [FromLTRB](../../aspose.drawing/rectangle/fromltrb/)(int, int, int, int) | ينشئ بنية Rectangle مع مواقع الحواف المحددة. |
| static [Inflate](../../aspose.drawing/rectangle/inflate/)(Rectangle, int, int) | ينشئ `Rectangle` يتم توسيعه بالمقدار المحدد. |
| static [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle, Rectangle) | يرجع بنية Rectangle ثالثة تمثل تقاطع بنيتين Rectangle أخريين. إذا لم يكن هناك تقاطع، يتم إرجاع Rectangle فارغ. |
| static [Round](../../aspose.drawing/rectangle/round/)(RectangleF) | يقوم بتحويل RectangleF المحدد إلى Rectangle عن طريق تقريب قيم RectangleF إلى أقرب قيمة صحيحة. |
| static [Truncate](../../aspose.drawing/rectangle/truncate/)(RectangleF) | يقوم بتحويل RectangleF المحدد إلى Rectangle عن طريق قطع قيم RectangleF. |
| static [Union](../../aspose.drawing/rectangle/union/)(Rectangle, Rectangle) | يحصل على بنية Rectangle التي تحتوي على اتحاد بنيتين Rectangle. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains)(Point) | يحدد ما إذا كانت النقطة المحددة موجودة داخل بنية Rectangle هذه. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_1)(Rectangle) | يحدد ما إذا كانت المنطقة المستطيلة التي يمثلها *rect* موجودة بالكامل داخل المنطقة المستطيلة التي يمثلها هذا `Rectangle`. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_2)(int, int) | يحدد ما إذا كانت النقطة المحددة موجودة داخل بنية Rectangle هذه. |
| override [Equals](../../aspose.drawing/rectangle/equals/#equals_1)(object) | يفحص ما إذا كان obj بنية Rectangle ذات الموقع والحجم نفسه لبنية Rectangle هذه. |
| [Equals](../../aspose.drawing/rectangle/equals/#equals)(Rectangle) | يفحص ما إذا كانت بنية `Rectangle` الأخرى لها نفس الموقع والحجم لبنية `Rectangle` هذه. |
| override [GetHashCode](../../aspose.drawing/rectangle/gethashcode/)() | يرجع رمز التجزئة (hash code) لهذه البنية Rectangle. لمزيد من المعلومات حول استخدام رموز التجزئة، راجع GetHashCode. |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate)(Size) | يكبر هذا Rectangle بالمقدار المحدد. |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate_1)(int, int) | يكبر هذا Rectangle بالمقدار المحدد. |
| [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle) | يستبدل هذا Rectangle بالتقاطع بينه وبين Rectangle المحدد. |
| [IntersectsWith](../../aspose.drawing/rectangle/intersectswith/)(Rectangle) | يحدد ما إذا كان هذا المستطيل يتقاطع مع *rect*. |
| [Offset](../../aspose.drawing/rectangle/offset/#offset)(Point) | يضبط موقع هذا المستطيل بالمقدار المحدد. |
| [Offset](../../aspose.drawing/rectangle/offset/#offset_1)(int, int) | يضبط موقع هذا المستطيل بالمقدار المحدد. |
| override [ToString](../../aspose.drawing/rectangle/tostring/)() | يقوم بتحويل خصائص هذا `Rectangle` إلى سلسلة قابلة للقراءة البشرية. |
| [operator ==](../../aspose.drawing/rectangle/op_equality/) | يفحص ما إذا كانت بنيتا Rectangle لهما نفس الموقع والحجم. |
| [operator !=](../../aspose.drawing/rectangle/op_inequality/) | يفحص ما إذا كانت بنيتا Rectangle تختلفان في الموقع أو الحجم. |

## الحقول

| الاسم | الوصف |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectangle/empty/) | يمثل بنية Rectangle مع ترك خصائصها غير مبدئية. |

### انظر أيضًا

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


