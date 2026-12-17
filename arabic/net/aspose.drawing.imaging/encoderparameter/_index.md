---
title: "الفئة EncoderParameter"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "الفئة Aspose.Drawing.Imaging.EncoderParameter. تُستخدم لتمرير قيمة أو مصفوفة من القيم إلى مشفر الصورة."
type: docs
weight: 670
url: /ar/net/aspose.drawing.imaging/encoderparameter/
---
## EncoderParameter class

يُستخدم لتمرير قيمة أو مصفوفة من القيم إلى مشفر الصورة.

```csharp
public sealed class EncoderParameter : IDisposable
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [EncoderParameter](encoderparameter/#constructor)(Encoder, byte) | ينشئ مثيلاً جديدًا للفئة `EncoderParameter` باستخدام كائن Encoder المحدد وقيمة صحيحة غير موقعة 8‑بت واحدة. يضبط خاصية ValueType إلى ValueTypeByte، ويضبط خاصية NumberOfValues إلى 1. |
| [EncoderParameter](encoderparameter/#constructor_2)(Encoder, byte[]) | ينشئ مثيلاً جديدًا للفئة `EncoderParameter` باستخدام كائن Encoder المحدد ومصفوفة من القيم الصحيحة غير الموقعة 8‑بت. يضبط خاصية ValueType إلى ValueTypeByte، ويضبط خاصية NumberOfValues إلى عدد العناصر في المصفوفة. |
| [EncoderParameter](encoderparameter/#constructor_11)(Encoder, long) | ينشئ مثيلاً جديدًا للفئة `EncoderParameter` باستخدام كائن Encoder المحدد وقيمة صحيحة 64‑بت واحدة. يضبط خاصية ValueType إلى ValueTypeLong (32 بت)، ويضبط خاصية NumberOfValues إلى 1. |
| [EncoderParameter](encoderparameter/#constructor_13)(Encoder, long[]) | ينشئ مثيلاً جديدًا للفئة `EncoderParameter` باستخدام كائن Encoder المحدد ومصفوفة من القيم الصحيحة 64‑بت. يضبط خاصية ValueType إلى ValueTypeLong (32‑بت)، ويضبط خاصية NumberOfValues إلى عدد العناصر في المصفوفة. |
| [EncoderParameter](encoderparameter/#constructor_4)(Encoder, short) | ينشئ مثيلاً جديدًا للفئة `EncoderParameter` باستخدام كائن Encoder المحدد وقيمة صحيحة 16‑بت واحدة. يضبط خاصية ValueType إلى ValueTypeShort، ويضبط خاصية NumberOfValues إلى 1. |
| [EncoderParameter](encoderparameter/#constructor_5)(Encoder, short[]) | ينشئ مثيلاً جديدًا للفئة `EncoderParameter` باستخدام كائن Encoder المحدد ومصفوفة من القيم الصحيحة 16‑بت. يضبط خاصية ValueType إلى ValueTypeShort، ويضبط خاصية NumberOfValues إلى عدد العناصر في المصفوفة. |
| [EncoderParameter](encoderparameter/#constructor_15)(Encoder, string) | ينشئ مثيلاً جديدًا للفئة `EncoderParameter` باستخدام كائن Encoder المحدد وسلسلة أحرف. يتم تحويل السلسلة إلى سلسلة ASCII منتهية بـ NULL قبل تخزينها في كائن EncoderParameter. يضبط خاصية ValueType إلى ValueTypeAscii، ويضبط خاصية NumberOfValues إلى طول سلسلة ASCII بما في ذلك الفاصل NULL. |
| [EncoderParameter](encoderparameter/#constructor_1)(Encoder, byte, bool) | ينشئ مثيلاً جديدًا للفئة `EncoderParameter` باستخدام كائن Encoder المحدد وقيمة 8‑بت واحدة. يضبط خاصية ValueType إلى ValueTypeUndefined أو ValueTypeByte، ويضبط خاصية NumberOfValues إلى 1. |
| [EncoderParameter](encoderparameter/#constructor_3)(Encoder, byte[], bool) | ينشئ مثيلاً جديدًا للفئة `EncoderParameter` باستخدام كائن Encoder المحدد ومصفوفة من البايتات. يضبط خاصية ValueType إلى ValueTypeUndefined أو ValueTypeByte، ويضبط خاصية NumberOfValues إلى عدد العناصر في المصفوفة. |
| [EncoderParameter](encoderparameter/#constructor_6)(Encoder, int, int) | ينشئ مثيلاً جديدًا للفئة `EncoderParameter` باستخدام كائن Encoder المحدد وزوج من الأعداد الصحيحة 32‑بت. يمثل الزوج كسرًا، حيث العدد الأول هو البسط والعدد الثاني هو المقام. يضبط خاصية ValueType إلى ValueTypeRational، ويضبط خاصية NumberOfValues إلى 1. |
| [EncoderParameter](encoderparameter/#constructor_9)(Encoder, int[], int[]) | ينشئ مثيلاً جديدًا للفئة `EncoderParameter` باستخدام كائن Encoder المحدد ومصفوفتين من الأعداد الصحيحة 32‑بت. تمثل المصفوفتان مجموعة من الكسور. يضبط خاصية ValueType إلى ValueTypeRational، ويضبط خاصية NumberOfValues إلى عدد العناصر في مصفوفة *البسط*، والتي يجب أن تكون مساوية لعدد العناصر في مصفوفة *المقام*. |
| [EncoderParameter](encoderparameter/#constructor_12)(Encoder, long, long) | يقوم بتهيئة نسخة جديدة من الفئة `EncoderParameter` مع كائن Encoder المحدد وزوج من الأعداد الصحيحة 64‑بت. يمثل زوج الأعداد نطاقًا من الأعداد الصحيحة، حيث يكون العدد الأول هو أصغر رقم في النطاق، والعدد الثاني هو أكبر رقم في النطاق. يضبط خاصية ValueType إلى ValueTypeLongRange، ويضبط خاصية NumberOfValues إلى 1. |
| [EncoderParameter](encoderparameter/#constructor_14)(Encoder, long[], long[]) | يقوم بتهيئة نسخة جديدة من الفئة `EncoderParameter` مع كائن Encoder المحدد ومصفوفتين من الأعداد الصحيحة 64‑بت. تمثل المصفوفتان نطاقات أعداد صحيحة. يضبط خاصية ValueType إلى ValueTypeLongRange، ويضبط خاصية NumberOfValues إلى عدد العناصر في مصفوفة *rangebegin*، ويجب أن يكون عدد العناصر في مصفوفة *rangeend* هو نفسه. |
| [EncoderParameter](encoderparameter/#constructor_7)(Encoder, int, int, int) | يقوم بتهيئة نسخة جديدة من الفئة `EncoderParameter` مع كائن Encoder المحدد وثلاثة أعداد صحيحة تحدد عدد القيم، ونوع البيانات للقيم، ومؤشر إلى القيم المخزنة في كائن EncoderParameter. |
| [EncoderParameter](encoderparameter/#constructor_8)(Encoder, int, int, int, int) | يقوم بتهيئة نسخة جديدة من الفئة `EncoderParameter` مع كائن Encoder المحدد وأربعة أعداد صحيحة 32‑بت. تمثل الأعداد الأربعة نطاقًا من الكسور. تمثل أول عددين أصغر كسر في النطاق، والعددين المتبقيين أكبر كسر في النطاق. يضبط خاصية ValueType إلى ValueTypeRationalRange، ويضبط خاصية NumberOfValues إلى 1. |
| [EncoderParameter](encoderparameter/#constructor_10)(Encoder, int[], int[], int[], int[]) | يقوم بتهيئة نسخة جديدة من الفئة `EncoderParameter` مع كائن Encoder المحدد وأربع مصفوفات من الأعداد الصحيحة 32‑بت. تمثل المصفوفات الأربعة نطاقات كسرية. النطاق الكسرى هو مجموعة جميع الكسور من القيمة الكسرية الدنيا إلى القيمة الكسرية العليا. يضبط خاصية ValueType إلى ValueTypeRationalRange، ويضبط خاصية NumberOfValues إلى عدد العناصر في مصفوفة *numerator1*، ويجب أن يكون عدد العناصر في المصفوفات الثلاث الأخرى هو نفسه. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Encoder](../../aspose.drawing.imaging/encoderparameter/encoder/) { get; set; } | يحصل أو يعيّن كائن Encoder المرتبط بهذا الكائن EncoderParameter. يضمّن كائن Encoder المعرف الفريد عالميًا (GUID) الذي يحدد الفئة (مثل الجودة، عمق اللون، أو الضغط) للمعامل المخزن في هذا الكائن EncoderParameter. |
| [NumberOfValues](../../aspose.drawing.imaging/encoderparameter/numberofvalues/) { get; } | يحصل على عدد العناصر في مصفوفة القيم المخزنة في هذا الكائن EncoderParameter. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [Dispose](../../aspose.drawing.imaging/encoderparameter/dispose/)() | يطلق جميع الموارد المستخدمة بواسطة هذا الكائن EncoderParameter. |

### انظر أيضًا

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


