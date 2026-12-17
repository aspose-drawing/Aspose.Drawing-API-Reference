---
title: "الهيكل Size"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "System.Drawing.Size struct. يخزن زوجًا مرتبًا من الأعداد الصحيحة عادةً العرض والارتفاع لمستطيل"
type: docs
weight: 1040
url: /ar/net/system.drawing/size/
---
## Size structure

يخزن زوجًا مرتبًا من الأعداد الصحيحة، عادةً العرض والارتفاع لمستطيل.

```csharp
public struct Size : IEquatable<Size>
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [Size](size/#constructor_1)(Point) | ينشئ مثيلًا جديدًا للهيكل `Size` من النقطة المحددة. |
| [Size](size/#constructor)(int, int) | ينشئ مثيلًا جديدًا للهيكل `Size` من الأبعاد المحددة. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Height](../../system.drawing/size/height/) { get; set; } | يحصل أو يضبط المكوّن العمودي لهذا الـ Size. |
| [IsEmpty](../../system.drawing/size/isempty/) { get; } | يحصل على قيمة تشير إلى ما إذا كان هذا الـ Size له عرض وارتفاع يساويان 0. |
| [Width](../../system.drawing/size/width/) { get; set; } | يحصل أو يضبط المكوّن الأفقي لهذا الـ Size. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| static [Add](../../system.drawing/size/add/)(Size, Size) | يضيف العرض والارتفاع لهيكل Size واحد إلى العرض والارتفاع لهيكل Size آخر. |
| static [Ceiling](../../system.drawing/size/ceiling/)(SizeF) | يقوم بتحويل بنية SizeF المحددة إلى بنية Size عن طريق تقريب قيم بنية Size إلى القيم الصحيحة الأعلى التالية. |
| static [Round](../../system.drawing/size/round/)(SizeF) | يقوم بتحويل بنية SizeF المحددة إلى بنية Size عن طريق تقريب قيم بنية SizeF إلى أقرب قيم صحيحة. |
| static [Subtract](../../system.drawing/size/subtract/)(Size, Size) | يطرح عرض وارتفاع بنية Size واحدة من عرض وارتفاع بنية Size أخرى. |
| static [Truncate](../../system.drawing/size/truncate/)(SizeF) | يقوم بتحويل بنية SizeF المحددة إلى بنية Size عن طريق قطع قيم بنية SizeF إلى القيم الصحيحة الأدنى التالية. |
| override [Equals](../../system.drawing/size/equals/#equals_1)(object) | يفحص ما إذا كان الكائن المحدد هو Size له نفس الأبعاد مثل هذا Size. |
| [Equals](../../system.drawing/size/equals/#equals)(Size) | يفحص ما إذا كانت بنية `Size` الأخرى لها نفس حجم بنية `Size` هذه. |
| override [GetHashCode](../../system.drawing/size/gethashcode/)() | يعيد رمز تجزئة (hash code) لهذه البنية Size. |
| override [ToString](../../system.drawing/size/tostring/)() | يقوم بتحويل خصائص هذا `Size` إلى سلسلة قابلة للقراءة البشرية. |
| [operator +](../../system.drawing/size/op_addition/) | يضيف العرض والارتفاع لهيكل Size واحد إلى العرض والارتفاع لهيكل Size آخر. |
| [operator /](../../system.drawing/size/op_division/#op_division) | يقسم `Size` على Int32 منتجًا `Size`. (عاملان) |
| [operator ==](../../system.drawing/size/op_equality/) | يفحص ما إذا كانت بنية Size اثنتين متساويتين. |
| [explicit operator](../../system.drawing/size/op_explicit/) | يقوم بتحويل Size المحدد إلى Point. |
| [implicit operator](../../system.drawing/size/op_implicit/) | يقوم بتحويل Size المحدد إلى SizeF. |
| [operator !=](../../system.drawing/size/op_inequality/) | يفحص ما إذا كانت بنية Size اثنتين مختلفة. |
| [operator *](../../system.drawing/size/op_multiply/#op_multiply) | يضرب `Size` في Int32 منتجًا `Size`. (أربعة عوامل) |
| [operator -](../../system.drawing/size/op_subtraction/) | يطرح عرض وارتفاع بنية Size واحدة من عرض وارتفاع بنية Size أخرى. |

## الحقول

| الاسم | الوصف |
| --- | --- |
| static readonly [Empty](../../system.drawing/size/empty/) | يحصل على بنية Size لها قيمة الارتفاع والعرض 0. |

### انظر أيضًا

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


