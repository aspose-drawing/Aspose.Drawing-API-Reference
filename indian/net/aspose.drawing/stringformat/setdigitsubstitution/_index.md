---
title: "StringFormat.SetDigitSubstitution"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "StringFormat मेथड। जब स्थानीय अंकों को पश्चिमी अंकों से बदल दिया जाता है, तब उपयोग की जाने वाली भाषा और विधि निर्दिष्ट करता है"
type: docs
weight: 140
url: /hi/net/aspose.drawing/stringformat/setdigitsubstitution/
---
## StringFormat.SetDigitSubstitution method

स्थानीय अंकों को पश्चिमी अंकों से बदलते समय उपयोग की जाने वाली भाषा और विधि को निर्दिष्ट करता है।

```csharp
public void SetDigitSubstitution(int language, StringDigitSubstitute substitute)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| भाषा | Int32 | एक नेशनल लैंग्वेज सपोर्ट (NLS) भाषा पहचानकर्ता जो उस भाषा को पहचानता है जिसका उपयोग स्थानीय अंकों को पश्चिमी अंकों से बदलने पर किया जाएगा। आप CultureInfo ऑब्जेक्ट की LCID प्रॉपर्टी को NLS भाषा पहचानकर्ता के रूप में पास कर सकते हैं। उदाहरण के लिए, मान लीजिए आप एक CultureInfo ऑब्जेक्ट बनाते हैं और स्ट्रिंग `"ar-EG"` को CultureInfo कंस्ट्रक्टर में पास करते हैं। यदि आप उस CultureInfo ऑब्जेक्ट की LCID प्रॉपर्टी को Traditional के साथ Int32,StringDigitSubstitute) मेथड में पास करते हैं, तो डिस्प्ले समय पर अरबी-इंडिक अंक पश्चिमी अंकों के स्थान पर बदल दिए जाएंगे। |
| प्रतिस्थापन | StringDigitSubstitute | StringDigitSubstitute एनेमरेशन का एक तत्व जो यह निर्दिष्ट करता है कि अंकों को कैसे प्रदर्शित किया जाता है। |

### संबंधित देखें

* enum [StringDigitSubstitute](../../stringdigitsubstitute/)
* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


