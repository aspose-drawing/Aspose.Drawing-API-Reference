---
title: "هيكل SizeF"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "System.Drawing.SizeF struct. يخزن زوجًا مرتبًا من الأعداد العائمة عادةً العرض والارتفاع لمستطيل"
type: docs
weight: 1050
url: /ar/net/system.drawing/sizef/
---
## SizeF structure

يخزن زوجًا مرتبًا من الأعداد العشرية، عادةً العرض والارتفاع لمستطيل.

```csharp
public struct SizeF : IEquatable<SizeF>
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [SizeF](sizef/#constructor_1)(PointF) | ينشئ نسخة جديدة من هيكل `SizeF`. |
| [SizeF](sizef/#constructor_2)(SizeF) | ينشئ نسخة جديدة من هيكل `SizeF`. |
| [SizeF](sizef/#constructor)(float, float) | ينشئ نسخة جديدة من بنية SizeF من الأبعاد المحددة. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Height](../../system.drawing/sizef/height/) { get; set; } | يحصل أو يضبط المكوّن العمودي لهذه البنية SizeF. |
| [IsEmpty](../../system.drawing/sizef/isempty/) { get; } | يحصل على قيمة تشير إلى ما إذا كانت بنية SizeF هذه ذات عرض وارتفاع صفر. |
| [Width](../../system.drawing/sizef/width/) { get; set; } | يحصل أو يعيّن المكوّن الأفقي لهذا الهيكل SizeF. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| static [Add](../../system.drawing/sizef/add/)(SizeF, SizeF) | يضيف العرض والارتفاع لهيكل SizeF واحد إلى العرض والارتفاع لهيكل SizeF آخر. |
| static [Subtract](../../system.drawing/sizef/subtract/)(SizeF, SizeF) | يطرح العرض والارتفاع لهيكل SizeF واحد من العرض والارتفاع لهيكل SizeF آخر. |
| override [Equals](../../system.drawing/sizef/equals/#equals_1)(object) | يفحص ما إذا كان الكائن المحدد هو هيكل SizeF بأبعاد مماثلة لهذا الهيكل SizeF. |
| [Equals](../../system.drawing/sizef/equals/#equals)(SizeF) | يفحص ما إذا كان هيكل `SizeF` الآخر له نفس حجم هذا الهيكل `SizeF`. |
| override [GetHashCode](../../system.drawing/sizef/gethashcode/)() | يعيد رمز تجزئة لهذا الهيكل SizeF. |
| [ToPointF](../../system.drawing/sizef/topointf/)() | يحوّل هيكل SizeF إلى هيكل PointF. |
| [ToSize](../../system.drawing/sizef/tosize/)() | يحوّل هيكل SizeF إلى هيكل Size. |
| override [ToString](../../system.drawing/sizef/tostring/)() | يحوّل خصائص هذا `SizeF` إلى سلسلة قابلة للقراءة البشرية. |
| [operator +](../../system.drawing/sizef/op_addition/) | يضيف العرض والارتفاع لهيكل SizeF واحد إلى العرض والارتفاع لهيكل SizeF آخر. |
| [operator /](../../system.drawing/sizef/op_division/) | يقسم `SizeF` على قيمة من نوع Single منتجًا `SizeF`. |
| [operator ==](../../system.drawing/sizef/op_equality/) | يفحص ما إذا كان هيكلا SizeF متساويين. |
| [explicit operator](../../system.drawing/sizef/op_explicit/) | يحوّل الـ `SizeF` المحدد إلى [`PointF`](../pointf/). |
| [operator !=](../../system.drawing/sizef/op_inequality/) | يفحص ما إذا كان هيكلا SizeF مختلفين. |
| [operator *](../../system.drawing/sizef/op_multiply/#op_multiply) | يضرب `SizeF` في قيمة من نوع Single منتجًا `SizeF`. (2 عمليات) |
| [operator -](../../system.drawing/sizef/op_subtraction/) | يطرح العرض والارتفاع لهيكل SizeF واحد من العرض والارتفاع لهيكل SizeF آخر. |

## الحقول

| الاسم | الوصف |
| --- | --- |
| static readonly [Empty](../../system.drawing/sizef/empty/) | يحصل على هيكل SizeF له قيم ارتفاع وعرض تساوي 0. |

### انظر أيضًا

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


