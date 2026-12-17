---
title: "فئة StringFormat"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "فئة Aspose.Drawing.StringFormat. تغلف معلومات تخطيط النص مثل محاذاة الاتجاه وإيقافات التبويب وتعديلات العرض مثل إدراج النقاط الثلاثية واستبدال الأرقام الوطنية وميزات OpenType. لا يمكن وراثة هذه الفئة."
type: docs
weight: 1090
url: /ar/net/aspose.drawing/stringformat/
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
| static [GenericDefault](../../aspose.drawing/stringformat/genericdefault/) { get; } | يحصل على كائن StringFormat افتراضي عام. |
| static [GenericTypographic](../../aspose.drawing/stringformat/generictypographic/) { get; } | يحصل على كائن StringFormat طباعي عام. |
| [Alignment](../../aspose.drawing/stringformat/alignment/) { get; set; } | يحصل أو يضبط معلومات محاذاة النص على المستوى العمودي. |
| [DigitSubstitutionLanguage](../../aspose.drawing/stringformat/digitsubstitutionlanguage/) { get; } | يحصل على اللغة المستخدمة عندما يتم استبدال الأرقام المحلية بالأرقام الغربية. |
| [DigitSubstitutionMethod](../../aspose.drawing/stringformat/digitsubstitutionmethod/) { get; } | يحصل على الطريقة التي سيتم استخدامها لاستبدال الأرقام. |
| [FormatFlags](../../aspose.drawing/stringformat/formatflags/) { get; set; } | يحصل على أو يضبط تعداد StringFormatFlags الذي يحتوي على معلومات التنسيق. |
| [HotkeyPrefix](../../aspose.drawing/stringformat/hotkeyprefix/) { get; set; } | يحصل على أو يضبط كائن HotkeyPrefix لهذا الكائن StringFormat. |
| [LineAlignment](../../aspose.drawing/stringformat/linealignment/) { get; set; } | يحصل على أو يضبط محاذاة السطر على المستوى الأفقي. |
| [Trimming](../../aspose.drawing/stringformat/trimming/) { get; set; } | يحصل على أو يضبط تعداد StringTrimming لهذا الكائن StringFormat. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [Clone](../../aspose.drawing/stringformat/clone/)() | ينشئ نسخة مطابقة تمامًا من هذا الكائن `StringFormat`. |
| [Dispose](../../aspose.drawing/stringformat/dispose/)() | يطلق جميع الموارد المستخدمة بواسطة هذا الكائن StringFormat. |
| [GetTabStops](../../aspose.drawing/stringformat/gettabstops/)(out float) | يحصل على نقاط التبويب لهذا الكائن StringFormat. |
| [SetDigitSubstitution](../../aspose.drawing/stringformat/setdigitsubstitution/)(int, StringDigitSubstitute) | يحدد اللغة والطريقة التي سيتم استخدامها عندما يتم استبدال الأرقام المحلية بالأرقام الغربية. |
| [SetMeasurableCharacterRanges](../../aspose.drawing/stringformat/setmeasurablecharacterranges/)(CharacterRange[]) | يحدد مصفوفة من هياكل CharacterRange التي تمثل نطاقات الأحرف التي تم قياسها بواسطة استدعاء طريقة MeasureCharacterRanges. |
| [SetTabStops](../../aspose.drawing/stringformat/settabstops/)(float, float[]) | يضبط نقاط التبويب لهذا الكائن StringFormat. |

### انظر أيضًا

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


