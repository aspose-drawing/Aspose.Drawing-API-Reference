---
title: "क्लास StringFormat"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Aspose.Drawing.StringFormat क्लास. यह टेक्स्ट लेआउट जानकारी को समाहित करती है जैसे संरेखण अभिविन्यास, टैब स्टॉप्स, एलिप्सिस सम्मिलन, राष्ट्रीय अंक प्रतिस्थापन और OpenType सुविधाएँ। इस क्लास को विरासत में नहीं लिया जा सकता"
type: docs
weight: 1090
url: /hi/net/aspose.drawing/stringformat/
---
## StringFormat class

पाठ लेआउट जानकारी (जैसे संरेखण, अभिविन्यास और टैब स्टॉप्स) को संलग्न करता है, डिस्प्ले हेरफेर (जैसे एलिप्सिस डालना और राष्ट्रीय अंक प्रतिस्थापन) और OpenType सुविधाएँ। यह क्लास विरासत में नहीं ली जा सकती।

```csharp
public sealed class StringFormat : IDisposable
```

## निर्माता

| नाम | विवरण |
| --- | --- |
| [StringFormat](stringformat/#constructor)() | `StringFormat` क्लास का एक नया उदाहरण प्रारंभ करता है। |
| [StringFormat](stringformat/#constructor_1)(StringFormat) | निर्दिष्ट मौजूदा StringFormat ऑब्जेक्ट से `StringFormat` क्लास का एक नया उदाहरण प्रारंभ करता है। |
| [StringFormat](stringformat/#constructor_2)(StringFormatFlags) | निर्दिष्ट StringFormatFlags एनम के साथ `StringFormat` क्लास का एक नया उदाहरण प्रारंभ करता है। |
| [StringFormat](stringformat/#constructor_3)(StringFormatFlags, int) | निर्दिष्ट [`StringFormatFlags`](../stringformatflags/) एनम और भाषा के साथ `StringFormat` क्लास का एक नया उदाहरण प्रारंभ करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| static [GenericDefault](../../aspose.drawing/stringformat/genericdefault/) { get; } | एक सामान्य डिफ़ॉल्ट StringFormat ऑब्जेक्ट प्राप्त करता है। |
| static [GenericTypographic](../../aspose.drawing/stringformat/generictypographic/) { get; } | एक सामान्य टाइपोग्राफिक StringFormat ऑब्जेक्ट प्राप्त करता है। |
| [Alignment](../../aspose.drawing/stringformat/alignment/) { get; set; } | ऊर्ध्वाधर तल पर पाठ संरेखण जानकारी प्राप्त करता है या सेट करता है। |
| [DigitSubstitutionLanguage](../../aspose.drawing/stringformat/digitsubstitutionlanguage/) { get; } | स्थानीय अंकों को पश्चिमी अंकों से बदलते समय उपयोग की जाने वाली भाषा को प्राप्त करता है। |
| [DigitSubstitutionMethod](../../aspose.drawing/stringformat/digitsubstitutionmethod/) { get; } | अंक प्रतिस्थापन के लिए उपयोग की जाने वाली विधि को प्राप्त करता है। |
| [FormatFlags](../../aspose.drawing/stringformat/formatflags/) { get; set; } | फ़ॉर्मेटिंग जानकारी वाले StringFormatFlags एनम को प्राप्त करता है या सेट करता है। |
| [HotkeyPrefix](../../aspose.drawing/stringformat/hotkeyprefix/) { get; set; } | इस StringFormat ऑब्जेक्ट के लिए HotkeyPrefix ऑब्जेक्ट को प्राप्त करता है या सेट करता है। |
| [LineAlignment](../../aspose.drawing/stringformat/linealignment/) { get; set; } | क्षैतिज तल पर पंक्ति संरेखण प्राप्त करता है या सेट करता है। |
| [Trimming](../../aspose.drawing/stringformat/trimming/) { get; set; } | इस StringFormat ऑब्जेक्ट के लिए StringTrimming एनम को प्राप्त करता है या सेट करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [Clone](../../aspose.drawing/stringformat/clone/)() | इस `StringFormat` ऑब्जेक्ट की एक सटीक प्रति बनाता है। |
| [Dispose](../../aspose.drawing/stringformat/dispose/)() | इस StringFormat ऑब्जेक्ट द्वारा उपयोग किए गए सभी संसाधनों को मुक्त करता है। |
| [GetTabStops](../../aspose.drawing/stringformat/gettabstops/)(out float) | इस StringFormat ऑब्जेक्ट के टैब स्टॉप्स प्राप्त करता है। |
| [SetDigitSubstitution](../../aspose.drawing/stringformat/setdigitsubstitution/)(int, StringDigitSubstitute) | स्थानीय अंकों को पश्चिमी अंकों से बदलते समय उपयोग की जाने वाली भाषा और विधि को निर्दिष्ट करता है। |
| [SetMeasurableCharacterRanges](../../aspose.drawing/stringformat/setmeasurablecharacterranges/)(CharacterRange[]) | एक एरे CharacterRange संरचनाओं को निर्दिष्ट करता है जो उन अक्षर रेंजों का प्रतिनिधित्व करती हैं जिन्हें MeasureCharacterRanges मेथड के कॉल द्वारा मापा जाता है। |
| [SetTabStops](../../aspose.drawing/stringformat/settabstops/)(float, float[]) | इस StringFormat ऑब्जेक्ट के लिए टैब स्टॉप्स सेट करता है। |

### संबंधित देखें

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


