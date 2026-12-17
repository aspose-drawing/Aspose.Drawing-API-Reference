---
title: "فئة Region"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "فئة Aspose.Drawing.Region. تصف الجزء الداخلي لشكل رسومي مكوّن من مستطيلات ومسارات. لا يمكن وراثة هذه الفئة."
type: docs
weight: 1020
url: /ar/net/aspose.drawing/region/
---
## Region class

تصف الجزء الداخلي لشكل رسومي مكوّن من مستطيلات ومسارات. لا يمكن وراثة هذه الفئة.

```csharp
public sealed class Region : IDisposable
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [Region](region/#constructor)() | يُنشئ نسخة جديدة من فئة `Region`. |
| [Region](region/#constructor_1)(GraphicsPath) | يُنشئ نسخة جديدة من فئة `Region` باستخدام GraphicsPath المحدد. |
| [Region](region/#constructor_3)(Rectangle) | يُنشئ نسخة جديدة من فئة `Region` من بنية Rectangle المحددة. |
| [Region](region/#constructor_4)(RectangleF) | يُنشئ نسخة جديدة من فئة `Region` من بنية RectangleF المحددة. |
| [Region](region/#constructor_2)(RegionData) | يُنشئ نسخة جديدة من فئة `Region` من البيانات المحددة. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [Clone](../../aspose.drawing/region/clone/)() | ينشئ نسخة مطابقة تمامًا من هذه الـ Region. |
| [Complement](../../aspose.drawing/region/complement/#complement)(GraphicsPath) | يُحدّث هذه الـ Region لتحتوي على الجزء من GraphicsPath المحدد الذي لا يتقاطع مع هذه الـ Region. |
| [Complement](../../aspose.drawing/region/complement/#complement_1)(Rectangle) | يُحدّث هذه الـ Region لتحتوي على الجزء من بنية Rectangle المحددة الذي لا يتقاطع مع هذه الـ Region. |
| [Complement](../../aspose.drawing/region/complement/#complement_2)(RectangleF) | يُحدّث هذه الـ Region لتحتوي على الجزء من بنية RectangleF المحددة الذي لا يتقاطع مع هذه الـ Region. |
| [Complement](../../aspose.drawing/region/complement/#complement_3)(Region) | يُحدّث هذه الـ Region لتحتوي على الجزء من الـ Region المحددة الذي لا يتقاطع مع هذه الـ Region. |
| [Dispose](../../aspose.drawing/region/dispose/)() | يطلق جميع الموارد المستخدمة من قبل هذه الـ Region. |
| [Equals](../../aspose.drawing/region/equals/#equals)(Region, Graphics) | يفحص ما إذا كانت الـ Region المحددة مطابقة لهذه الـ Region على سطح الرسم المحدد. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude)(GraphicsPath) | يُحدّث هذه الـ Region لتحتوي فقط على الجزء الداخلي منها الذي لا يتقاطع مع GraphicsPath المحدد. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_1)(Rectangle) | يقوم بتحديث هذه المنطقة لتحتوي فقط على الجزء الداخلي منها الذي لا يتقاطع مع بنية المستطيل المحددة. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_2)(RectangleF) | يقوم بتحديث هذه المنطقة لتحتوي فقط على الجزء الداخلي منها الذي لا يتقاطع مع بنية RectangleF المحددة. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_3)(Region) | يقوم بتحديث هذه المنطقة لتحتوي فقط على الجزء الداخلي منها الذي لا يتقاطع مع المنطقة المحددة. |
| [GetBounds](../../aspose.drawing/region/getbounds/)(Graphics) | يحصل على بنية RectangleF تمثل مستطيلًا يحد هذه المنطقة على سطح الرسم لكائن Graphics. |
| [GetRegionData](../../aspose.drawing/region/getregiondata/)() | يعيد كائن RegionData الذي يمثل المعلومات التي تصف هذه المنطقة. |
| [GetRegionScans](../../aspose.drawing/region/getregionscans/)(Matrix) | يعيد مصفوفة من بنى RectangleF التي تقرب هذه المنطقة بعد تطبيق تحويل المصفوفة المحدد. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect)(GraphicsPath) | يقوم بتحديث هذه المنطقة إلى تقاطعها مع GraphicsPath المحدد. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_1)(Rectangle) | يقوم بتحديث هذه المنطقة إلى تقاطعها مع بنية المستطيل المحددة. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_2)(RectangleF) | يقوم بتحديث هذه المنطقة إلى تقاطعها مع بنية RectangleF المحددة. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_3)(Region) | يقوم بتحديث هذه المنطقة إلى تقاطعها مع المنطقة المحددة. |
| [IsEmpty](../../aspose.drawing/region/isempty/)(Graphics) | يفحص ما إذا كانت هذه المنطقة ذات داخلية فارغة على سطح الرسم المحدد. |
| [IsInfinite](../../aspose.drawing/region/isinfinite/)(Graphics) | يفحص ما إذا كانت هذه المنطقة ذات داخلية لا نهائية على سطح الرسم المحدد. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible)(Point) | يفحص ما إذا كانت بنية Point المحددة موجودة داخل هذه المنطقة. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_2)(PointF) | يفحص ما إذا كانت بنية PointF المحددة موجودة داخل هذه المنطقة. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_4)(Rectangle) | يفحص ما إذا كان أي جزء من بنية المستطيل المحددة موجودًا داخل هذه المنطقة. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_6)(RectangleF) | يفحص ما إذا كان أي جزء من بنية RectangleF المحددة موجودًا داخل هذه المنطقة. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_11)(float, float) | يفحص ما إذا كانت النقطة المحددة موجودة داخل هذه المنطقة. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_1)(Point, Graphics) | يفحص ما إذا كانت بنية Point المحددة موجودة داخل هذه المنطقة عند رسمها باستخدام Graphics المحدد. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_3)(PointF, Graphics) | يفحص ما إذا كانت بنية PointF المحددة موجودة داخل هذه المنطقة عند رسمها باستخدام Graphics المحدد. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_5)(Rectangle, Graphics) | يفحص ما إذا كان أي جزء من بنية المستطيل المحددة موجودًا داخل هذه المنطقة عند رسمها باستخدام Graphics المحدد. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_7)(RectangleF, Graphics) | يفحص ما إذا كان أي جزء من بنية RectangleF المحددة موجودًا داخل هذه المنطقة عند رسمها باستخدام Graphics المحدد. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_12)(float, float, Graphics) | يفحص ما إذا كانت النقطة المحددة موجودة داخل هذه المنطقة عند رسمها باستخدام Graphics المحدد. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_8)(int, int, Graphics) | يفحص ما إذا كانت النقطة المحددة موجودة داخل كائن Region هذا عند رسمه باستخدام كائن Graphics المحدد. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_13)(float, float, float, float) | يفحص ما إذا كان أي جزء من المستطيل المحدد موجودًا داخل هذه المنطقة. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_9)(int, int, int, int) | يفحص ما إذا كان أي جزء من المستطيل المحدد موجودًا داخل هذه المنطقة. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_14)(float, float, float, float, Graphics) | يفحص ما إذا كان أي جزء من المستطيل المحدد موجودًا داخل هذه المنطقة عند رسمها باستخدام Graphics المحدد. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_10)(int, int, int, int, Graphics) | يفحص ما إذا كان أي جزء من المستطيل المحدد موجودًا داخل هذه المنطقة عند رسمها باستخدام Graphics المحدد. |
| [MakeEmpty](../../aspose.drawing/region/makeempty/)() | يقوم بتهيئة هذا Region إلى داخل فارغ. |
| [MakeInfinite](../../aspose.drawing/region/makeinfinite/)() | يقوم بتهيئة كائن Region هذا إلى داخل لا نهائي. |
| [Transform](../../aspose.drawing/region/transform/)(Matrix) | يحوّل هذا Region باستخدام الـMatrix المحدد. |
| [Translate](../../aspose.drawing/region/translate/#translate_1)(float, float) | يُزاح إحداثيات هذا Region بالمقدار المحدد. |
| [Translate](../../aspose.drawing/region/translate/#translate)(int, int) | يُزاح إحداثيات هذا Region بالمقدار المحدد. |
| [Union](../../aspose.drawing/region/union/#union)(GraphicsPath) | يحدّث هذا Region إلى الاتحاد بين نفسه وGraphicsPath المحدد. |
| [Union](../../aspose.drawing/region/union/#union_1)(Rectangle) | يحدّث هذا Region إلى الاتحاد بين نفسه وبنية Rectangle المحددة. |
| [Union](../../aspose.drawing/region/union/#union_2)(RectangleF) | يحدّث هذا Region إلى الاتحاد بين نفسه وبنية RectangleF المحددة. |
| [Union](../../aspose.drawing/region/union/#union_3)(Region) | يحدّث هذا Region إلى الاتحاد بين نفسه وRegion المحدد. |
| [Xor](../../aspose.drawing/region/xor/#xor)(GraphicsPath) | يحدّث هذا Region إلى الاتحاد مطروحًا منه تقاطع نفسه مع GraphicsPath المحدد. |
| [Xor](../../aspose.drawing/region/xor/#xor_1)(Rectangle) | يحدّث هذا Region إلى الاتحاد مطروحًا منه تقاطع نفسه مع بنية Rectangle المحددة. |
| [Xor](../../aspose.drawing/region/xor/#xor_2)(RectangleF) | يحدّث هذا Region إلى الاتحاد مطروحًا منه تقاطع نفسه مع بنية RectangleF المحددة. |
| [Xor](../../aspose.drawing/region/xor/#xor_3)(Region) | يحدّث هذا Region إلى الاتحاد مطروحًا منه تقاطع نفسه مع Region المحدد. |

### انظر أيضًا

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


