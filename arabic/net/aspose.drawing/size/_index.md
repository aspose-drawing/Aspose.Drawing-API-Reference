---
title: "الهيكل Size"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "الهيكل Aspose.Drawing.Size. يخزن زوجًا مرتبًا من الأعداد الصحيحة عادةً العرض والارتفاع لمستطيل"
type: docs
weight: 1040
url: /ar/net/aspose.drawing/size/
---
## Size structure

يخزن زوجًا مرتبًا من الأعداد الصحيحة، عادةً العرض والارتفاع لمستطيل.

```csharp
public struct Size : IEquatable<Size>
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [Size](size/#constructor)(Point) | ينشئ مثيلًا جديدًا للهيكل `Size` من النقطة المحددة. |
| [Size](size/#constructor_1)(int, int) | ينشئ مثيلًا جديدًا للهيكل `Size` من الأبعاد المحددة. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Height](../../aspose.drawing/size/height/) { get; set; } | يحصل أو يضبط المكوّن العمودي لهذا الـ Size. |
| [IsEmpty](../../aspose.drawing/size/isempty/) { get; } | يحصل على قيمة تشير إلى ما إذا كان هذا الـ Size له عرض وارتفاع يساويان 0. |
| [Width](../../aspose.drawing/size/width/) { get; set; } | يحصل أو يضبط المكوّن الأفقي لهذا الـ Size. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| static [Add](../../aspose.drawing/size/add/)(Size, Size) | يضيف العرض والارتفاع لهيكل Size واحد إلى العرض والارتفاع لهيكل Size آخر. |
| static [Ceiling](../../aspose.drawing/size/ceiling/)(SizeF) | يقوم بتحويل بنية SizeF المحددة إلى بنية Size عن طريق تقريب قيم بنية Size إلى القيم الصحيحة الأعلى التالية. |
| static [Round](../../aspose.drawing/size/round/)(SizeF) | يقوم بتحويل بنية SizeF المحددة إلى بنية Size عن طريق تقريب قيم بنية SizeF إلى أقرب قيم صحيحة. |
| static [Subtract](../../aspose.drawing/size/subtract/)(Size, Size) | يطرح عرض وارتفاع بنية Size واحدة من عرض وارتفاع بنية Size أخرى. |
| static [Truncate](../../aspose.drawing/size/truncate/)(SizeF) | يقوم بتحويل بنية SizeF المحددة إلى بنية Size عن طريق قطع قيم بنية SizeF إلى القيم الصحيحة الأدنى التالية. |
| override [Equals](../../aspose.drawing/size/equals/#equals_1)(object) | يفحص ما إذا كان الكائن المحدد هو Size له نفس الأبعاد مثل هذا Size. |
| [Equals](../../aspose.drawing/size/equals/#equals)(Size) | يفحص ما إذا كانت بنية `Size` الأخرى لها نفس حجم بنية `Size` هذه. |
| override [GetHashCode](../../aspose.drawing/size/gethashcode/)() | يعيد رمز تجزئة (hash code) لهذه البنية Size. |
| override [ToString](../../aspose.drawing/size/tostring/)() | يقوم بتحويل خصائص هذا `Size` إلى سلسلة قابلة للقراءة البشرية. |
| [operator +](../../aspose.drawing/size/op_addition/) | يضيف العرض والارتفاع لهيكل Size واحد إلى العرض والارتفاع لهيكل Size آخر. |
| [operator /](../../aspose.drawing/size/op_division/#op_division) | يقسم `Size` على Int32 منتجًا `Size`. (عاملان) |
| [operator ==](../../aspose.drawing/size/op_equality/) | يفحص ما إذا كانت بنية Size اثنتين متساويتين. |
| [explicit operator](../../aspose.drawing/size/op_explicit/) | يقوم بتحويل Size المحدد إلى Point. |
| [implicit operator](../../aspose.drawing/size/op_implicit/) | يقوم بتحويل Size المحدد إلى SizeF. |
| [operator !=](../../aspose.drawing/size/op_inequality/) | يفحص ما إذا كانت بنية Size اثنتين مختلفة. |
| [operator *](../../aspose.drawing/size/op_multiply/#op_multiply_1) | يضرب `Size` في Int32 منتجًا `Size`. (أربعة عوامل) |
| [operator -](../../aspose.drawing/size/op_subtraction/) | يطرح عرض وارتفاع بنية Size واحدة من عرض وارتفاع بنية Size أخرى. |

## الحقول

| الاسم | الوصف |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/size/empty/) | يحصل على بنية Size لها قيمة الارتفاع والعرض 0. |

### انظر أيضًا

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


