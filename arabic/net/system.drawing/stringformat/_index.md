---
title: "فئة StringFormat"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "System.Drawing.StringFormat class. يغلف معلومات تخطيط النص مثل المحاذاة والاتجاه وإيقافات الجدولة وتعديلات العرض مثل إدراج الحذف والاستبدال الرقمي الوطني وميزات OpenType. لا يمكن توريث هذه الفئة"
type: docs
weight: 1090
url: /ar/net/system.drawing/stringformat/
---
## StringFormat class

يغلف معلومات تخطيط النص (مثل المحاذاة، الاتجاه وإيقافات التبويب) وتعديلات العرض (مثل إدراج النقاط الثلاثية واستبدال الأرقام الوطنية) وميزات OpenType. لا يمكن وراثة هذه الفئة.

```csharp
public sealed class StringFormat : IDisposable
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [StringFormat](stringformat/#constructor)() | يُنشئ مثيلاً جديدًا لفئة `StringFormat`. |
| [StringFormat](stringformat/#constructor_1)(StringFormat) | يُنشئ مثيلاً جديدًا لفئة `StringFormat` من كائن StringFormat الموجود المحدد. |
| [StringFormat](stringformat/#constructor_2)(StringFormatFlags) | يُنشئ مثيلاً جديدًا لفئة `StringFormat` باستخدام تعداد StringFormatFlags المحدد. |
| [StringFormat](stringformat/#constructor_3)(StringFormatFlags, int) | يُنشئ مثيلاً جديدًا لفئة `StringFormat` باستخدام تعداد [`StringFormatFlags`](../stringformatflags/) المحدد واللغة. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| static [GenericDefault](../../system.drawing/stringformat/genericdefault/) { get; } | يحصل على كائن StringFormat افتراضي عام. |
| static [GenericTypographic](../../system.drawing/stringformat/generictypographic/) { get; } | يحصل على كائن StringFormat طباعي عام. |
| [Alignment](../../system.drawing/stringformat/alignment/) { get; set; } | يحصل أو يضبط معلومات محاذاة النص على المستوى العمودي. |
| [DigitSubstitutionLanguage](../../system.drawing/stringformat/digitsubstitutionlanguage/) { get; } | يحصل على اللغة المستخدمة عندما يتم استبدال الأرقام المحلية بالأرقام الغربية. |
| [DigitSubstitutionMethod](../../system.drawing/stringformat/digitsubstitutionmethod/) { get; } | يحصل على الطريقة التي سيتم استخدامها لاستبدال الأرقام. |
| [FormatFlags](../../system.drawing/stringformat/formatflags/) { get; set; } | يحصل على أو يضبط تعداد StringFormatFlags الذي يحتوي على معلومات التنسيق. |
| [HotkeyPrefix](../../system.drawing/stringformat/hotkeyprefix/) { get; set; } | يحصل على أو يضبط كائن HotkeyPrefix لهذا الكائن StringFormat. |
| [LineAlignment](../../system.drawing/stringformat/linealignment/) { get; set; } | يحصل على أو يضبط محاذاة السطر على المستوى الأفقي. |
| [Trimming](../../system.drawing/stringformat/trimming/) { get; set; } | يحصل على أو يضبط تعداد StringTrimming لهذا الكائن StringFormat. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [Clone](../../system.drawing/stringformat/clone/)() | ينشئ نسخة مطابقة تمامًا من هذا الكائن `StringFormat`. |
| [Dispose](../../system.drawing/stringformat/dispose/)() | يطلق جميع الموارد المستخدمة بواسطة هذا الكائن StringFormat. |
| [GetTabStops](../../system.drawing/stringformat/gettabstops/)(out float) | يحصل على نقاط التبويب لهذا الكائن StringFormat. |
| [SetDigitSubstitution](../../system.drawing/stringformat/setdigitsubstitution/)(int, StringDigitSubstitute) | يحدد اللغة والطريقة التي سيتم استخدامها عندما يتم استبدال الأرقام المحلية بالأرقام الغربية. |
| [SetMeasurableCharacterRanges](../../system.drawing/stringformat/setmeasurablecharacterranges/)(CharacterRange[]) | يحدد مصفوفة من هياكل CharacterRange التي تمثل نطاقات الأحرف التي تم قياسها بواسطة استدعاء طريقة MeasureCharacterRanges. |
| [SetTabStops](../../system.drawing/stringformat/settabstops/)(float, float[]) | يضبط نقاط التبويب لهذا الكائن StringFormat. |

### انظر أيضًا

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


