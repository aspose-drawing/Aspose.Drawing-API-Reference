---
title: "الفئة FontFamily"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "System.Drawing.FontFamily class. يعرّف مجموعة من الخطوط ذات تصميم أساسي مشابه وبعض الاختلافات في الأنماط. لا يمكن توريث هذه الفئة"
type: docs
weight: 500
url: /ar/net/system.drawing/fontfamily/
---
## FontFamily class

يعرّف مجموعة من الخطوط ذات تصميم أساسي مشابه وبعض الاختلافات في الأنماط. لا يمكن وراثة هذه الفئة.

```csharp
public sealed class FontFamily : IDisposable
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [FontFamily](fontfamily/#constructor)(string) | يُنشئ مثيلاً جديداً من الفئة `FontFamily` بالاسم المحدد. |
| [FontFamily](fontfamily/#constructor_1)(string, FontCollection) | يُنشئ مثيلاً جديداً من الفئة `FontFamily`. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| static [GenericMonospace](../../system.drawing/fontfamily/genericmonospace/) { get; } | يحصل على FontFamily أحادي العرض عام. |
| static [GenericSansSerif](../../system.drawing/fontfamily/genericsansserif/) { get; } | يحصل على كائن FontFamily بدون خطوط سرف عام. |
| static [GenericSerif](../../system.drawing/fontfamily/genericserif/) { get; } | يحصل على FontFamily سرف عام. |
| [Name](../../system.drawing/fontfamily/name/) { get; } | يحصل على اسم هذا FontFamily. |
| static [Families](../../system.drawing/fontfamily/families/) { get; } | يحصل على مصفوفة تحتوي على جميع كائنات FontFamily المرتبطة بسياق الرسومات الحالي. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [Dispose](../../system.drawing/fontfamily/dispose/)() | يطلق جميع الموارد المستخدمة من قبل هذا FontFamily. |
| override [Equals](../../system.drawing/fontfamily/equals/)(object) | يُشير إلى ما إذا كان الكائن المحدد هو FontFamily ومطابق لهذا FontFamily. |
| [GetCellAscent](../../system.drawing/fontfamily/getcellascent/)(FontStyle) | يرجع ارتفاع الخلية (ascent) بوحدات التصميم لـ FontFamily للنمط المحدد. |
| [GetCellDescent](../../system.drawing/fontfamily/getcelldescent/)(FontStyle) | يرجع انخفاض الخلية (descent) بوحدات التصميم لـ FontFamily للنمط المحدد. |
| [GetEmHeight](../../system.drawing/fontfamily/getemheight/)(FontStyle) | يحصل على الارتفاع، بوحدات تصميم الخط، لمربع EM للنمط المحدد. |
| override [GetHashCode](../../system.drawing/fontfamily/gethashcode/)() | يحصل على قيمة تجزئة لهذا FontFamily. |
| [GetLineSpacing](../../system.drawing/fontfamily/getlinespacing/)(FontStyle) | يرجع تباعد السطر، بوحدات التصميم، لـ FontFamily للنمط المحدد. تباعد السطر هو المسافة العمودية بين خطوط القاعدة لسطرين متتاليين من النص. |
| [GetName](../../system.drawing/fontfamily/getname/)(int) | يرجع اسم هذا FontFamily باللغة المحددة. |
| [IsStyleAvailable](../../system.drawing/fontfamily/isstyleavailable/)(FontStyle) | يُشير إلى ما إذا كان تعداد FontStyle المحدد متاحاً. |

### انظر أيضًا

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


