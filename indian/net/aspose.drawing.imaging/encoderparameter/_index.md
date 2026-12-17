---
title: "क्लास EncoderParameter"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Aspose.Drawing.Imaging.EncoderParameter class. एक इमेज एन्कोडर को मान या मानों की सरणी पास करने के लिए उपयोग किया जाता है।"
type: docs
weight: 670
url: /hi/net/aspose.drawing.imaging/encoderparameter/
---
## EncoderParameter class

इमेज एन्कोडर को मान या मानों की एरे पास करने के लिए उपयोग किया जाता है।

```csharp
public sealed class EncoderParameter : IDisposable
```

## निर्माता

| नाम | विवरण |
| --- | --- |
| [EncoderParameter](encoderparameter/#constructor)(Encoder, byte) | `EncoderParameter` क्लास का नया इंस्टेंस निर्दिष्ट Encoder ऑब्जेक्ट और एक अनसाइनड 8-बिट इन्टेजर के साथ इनिशियलाइज़ करता है। ValueType प्रॉपर्टी को ValueTypeByte सेट करता है, और NumberOfValues प्रॉपर्टी को 1 सेट करता है। |
| [EncoderParameter](encoderparameter/#constructor_2)(Encoder, byte[]) | `EncoderParameter` क्लास का नया इंस्टेंस निर्दिष्ट Encoder ऑब्जेक्ट और अनसाइनड 8-बिट इन्टेजर्स की एरे के साथ इनिशियलाइज़ करता है। ValueType प्रॉपर्टी को ValueTypeByte सेट करता है, और NumberOfValues प्रॉपर्टी को एरे में तत्वों की संख्या के बराबर सेट करता है। |
| [EncoderParameter](encoderparameter/#constructor_11)(Encoder, long) | `EncoderParameter` क्लास का नया इंस्टेंस निर्दिष्ट Encoder ऑब्जेक्ट और एक 64-बिट इन्टेजर के साथ इनिशियलाइज़ करता है। ValueType प्रॉपर्टी को ValueTypeLong (32 बिट) सेट करता है, और NumberOfValues प्रॉपर्टी को 1 सेट करता है। |
| [EncoderParameter](encoderparameter/#constructor_13)(Encoder, long[]) | निर्दिष्ट Encoder ऑब्जेक्ट और 64-बिट पूर्णांक की एक सरणी के साथ `EncoderParameter` क्लास की नई इंस्टेंस को आरंभ करता है। ValueType प्रॉपर्टी को ValueTypeLong (32-बिट) पर सेट करता है, और NumberOfValues प्रॉपर्टी को सरणी में तत्वों की संख्या पर सेट करता है। |
| [EncoderParameter](encoderparameter/#constructor_4)(Encoder, short) | निर्दिष्ट Encoder ऑब्जेक्ट और एक 16-बिट पूर्णांक के साथ `EncoderParameter` क्लास की नई इंस्टेंस को आरंभ करता है। ValueType प्रॉपर्टी को ValueTypeShort पर सेट करता है, और NumberOfValues प्रॉपर्टी को 1 पर सेट करता है। |
| [EncoderParameter](encoderparameter/#constructor_5)(Encoder, short[]) | निर्दिष्ट Encoder ऑब्जेक्ट और 16-बिट पूर्णांकों की एक सरणी के साथ `EncoderParameter` क्लास की नई इंस्टेंस को आरंभ करता है। ValueType प्रॉपर्टी को ValueTypeShort पर सेट करता है, और NumberOfValues प्रॉपर्टी को सरणी में तत्वों की संख्या पर सेट करता है। |
| [EncoderParameter](encoderparameter/#constructor_15)(Encoder, string) | निर्दिष्ट Encoder ऑब्जेक्ट और एक कैरेक्टर स्ट्रिंग के साथ `EncoderParameter` क्लास की नई इंस्टेंस को आरंभ करता है। स्ट्रिंग को EncoderParameter ऑब्जेक्ट में संग्रहीत करने से पहले एक null‑terminated ASCII स्ट्रिंग में परिवर्तित किया जाता है। ValueType प्रॉपर्टी को ValueTypeAscii पर सेट करता है, और NumberOfValues प्रॉपर्टी को ASCII स्ट्रिंग की लंबाई (NULL टर्मिनेटर सहित) पर सेट करता है। |
| [EncoderParameter](encoderparameter/#constructor_1)(Encoder, byte, bool) | निर्दिष्ट Encoder ऑब्जेक्ट और एक 8-बिट मान के साथ `EncoderParameter` क्लास की नई इंस्टेंस को आरंभ करता है। ValueType प्रॉपर्टी को ValueTypeUndefined या ValueTypeByte पर सेट करता है, और NumberOfValues प्रॉपर्टी को 1 पर सेट करता है। |
| [EncoderParameter](encoderparameter/#constructor_3)(Encoder, byte[], bool) | निर्दिष्ट Encoder ऑब्जेक्ट और बाइट्स की एक सरणी के साथ `EncoderParameter` क्लास की नई इंस्टेंस को आरंभ करता है। ValueType प्रॉपर्टी को ValueTypeUndefined या ValueTypeByte पर सेट करता है, और NumberOfValues प्रॉपर्टी को सरणी में तत्वों की संख्या पर सेट करता है। |
| [EncoderParameter](encoderparameter/#constructor_6)(Encoder, int, int) | निर्दिष्ट Encoder ऑब्जेक्ट और दो 32-बिट पूर्णांकों की जोड़ी के साथ `EncoderParameter` क्लास की नई इंस्टेंस को आरंभ करता है। यह पूर्णांकों की जोड़ी एक भिन्न को दर्शाती है, पहला पूर्णांक अंश (न्यूमेरटर) है, और दूसरा पूर्णांक हर (डिनॉमिनेटर) है। ValueType प्रॉपर्टी को ValueTypeRational पर सेट करता है, और NumberOfValues प्रॉपर्टी को 1 पर सेट करता है। |
| [EncoderParameter](encoderparameter/#constructor_9)(Encoder, int[], int[]) | निर्दिष्ट Encoder ऑब्जेक्ट और दो 32-बिट पूर्णांकों की सरणियों के साथ `EncoderParameter` क्लास की नई इंस्टेंस को आरंभ करता है। ये दो सरणियाँ भिन्नों की एक सरणी को दर्शाती हैं। ValueType प्रॉपर्टी को ValueTypeRational पर सेट करता है, और NumberOfValues प्रॉपर्टी को *numerator* सरणी में तत्वों की संख्या पर सेट करता है, जो *denominator* सरणी में तत्वों की संख्या के बराबर होना चाहिए। |
| [EncoderParameter](encoderparameter/#constructor_12)(Encoder, long, long) | निर्दिष्ट Encoder ऑब्जेक्ट और दो 64-बिट पूर्णांकों की जोड़ी के साथ `EncoderParameter` क्लास की नई इंस्टेंस को आरंभ करता है। यह पूर्णांकों की जोड़ी एक पूर्णांक रेंज को दर्शाती है, पहला पूर्णांक रेंज में सबसे छोटा संख्या है, और दूसरा पूर्णांक रेंज में सबसे बड़ी संख्या है। ValueType प्रॉपर्टी को ValueTypeLongRange पर सेट करता है, और NumberOfValues प्रॉपर्टी को 1 पर सेट करता है। |
| [EncoderParameter](encoderparameter/#constructor_14)(Encoder, long[], long[]) | निर्दिष्ट Encoder ऑब्जेक्ट और दो 64-बिट पूर्णांकों की सरणियों के साथ `EncoderParameter` क्लास की नई इंस्टेंस को आरंभ करता है। ये दो सरणियाँ पूर्णांक रेंजों की एक सरणी को दर्शाती हैं। ValueType प्रॉपर्टी को ValueTypeLongRange पर सेट करता है, और NumberOfValues प्रॉपर्टी को *rangebegin* सरणी में तत्वों की संख्या पर सेट करता है, जो *rangeend* सरणी में तत्वों की संख्या के बराबर होना चाहिए। |
| [EncoderParameter](encoderparameter/#constructor_7)(Encoder, int, int, int) | निर्दिष्ट Encoder ऑब्जेक्ट और तीन पूर्णांकों के साथ `EncoderParameter` क्लास की नई इंस्टेंस को आरंभ करता है, जो मानों की संख्या, मानों का डेटा प्रकार, और EncoderParameter ऑब्जेक्ट में संग्रहीत मानों के पॉइंटर को निर्दिष्ट करते हैं। |
| [EncoderParameter](encoderparameter/#constructor_8)(Encoder, int, int, int, int) | निर्दिष्ट Encoder ऑब्जेक्ट और चार 32-बिट पूर्णांकों के साथ `EncoderParameter` क्लास की नई इंस्टेंस को आरंभ करता है। ये चार पूर्णांक भिन्नों की एक रेंज को दर्शाते हैं। पहले दो पूर्णांक रेंज में सबसे छोटा भिन्न दर्शाते हैं, और शेष दो पूर्णांक रेंज में सबसे बड़ा भिन्न दर्शाते हैं। ValueType प्रॉपर्टी को ValueTypeRationalRange पर सेट करता है, और NumberOfValues प्रॉपर्टी को 1 पर सेट करता है। |
| [EncoderParameter](encoderparameter/#constructor_10)(Encoder, int[], int[], int[], int[]) | निर्दिष्ट Encoder ऑब्जेक्ट और 32-बिट पूर्णांकों के चार एरे के साथ `EncoderParameter` क्लास का नया उदाहरण आरंभ करता है। ये चार एरे एक एरे रैशनल रेंजेज़ का प्रतिनिधित्व करते हैं। एक रैशनल रेंज न्यूनतम अंश मान से अधिकतम अंश मान तक के सभी भिन्नों का सेट है। ValueType प्रॉपर्टी को ValueTypeRationalRange पर सेट करता है, और NumberOfValues प्रॉपर्टी को *numerator1* एरे में तत्वों की संख्या पर सेट करता है, जो अन्य तीन एरे में तत्वों की संख्या के समान होना चाहिए। |

## गुण

| नाम | विवरण |
| --- | --- |
| [Encoder](../../aspose.drawing.imaging/encoderparameter/encoder/) { get; set; } | इस EncoderParameter ऑब्जेक्ट से संबंधित Encoder ऑब्जेक्ट को प्राप्त करता है या सेट करता है। Encoder ऑब्जेक्ट वैश्विक रूप से अद्वितीय पहचानकर्ता (GUID) को समाहित करता है जो इस EncoderParameter ऑब्जेक्ट में संग्रहीत पैरामीटर की श्रेणी (उदाहरण के लिए Quality, ColorDepth, या Compression) को निर्दिष्ट करता है। |
| [NumberOfValues](../../aspose.drawing.imaging/encoderparameter/numberofvalues/) { get; } | इस EncoderParameter ऑब्जेक्ट में संग्रहीत मानों के एरे में तत्वों की संख्या प्राप्त करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [Dispose](../../aspose.drawing.imaging/encoderparameter/dispose/)() | इस EncoderParameter ऑब्जेक्ट द्वारा उपयोग किए गए सभी संसाधनों को मुक्त करता है। |

### संबंधित देखें

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


