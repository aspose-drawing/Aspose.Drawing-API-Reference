---
title: "क्लास FontFamily"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "System.Drawing.FontFamily क्लास। समान मूल डिजाइन और शैलियों में कुछ विविधताओं वाले टाइप फेस के समूह को परिभाषित करती है। इस क्लास को विरासत में नहीं लिया जा सकता।"
type: docs
weight: 500
url: /hi/net/system.drawing/fontfamily/
---
## FontFamily class

एक समूह परिभाषित करता है जिसमें समान मूल डिजाइन और शैलियों में कुछ विविधताएँ वाले टाइपफेस होते हैं। इस क्लास को विरासत में नहीं लिया जा सकता।

```csharp
public sealed class FontFamily : IDisposable
```

## निर्माता

| नाम | विवरण |
| --- | --- |
| [FontFamily](fontfamily/#constructor)(string) | `FontFamily` क्लास का नया इंस्टेंस निर्दिष्ट नाम के साथ इनिशियलाइज़ करता है। |
| [FontFamily](fontfamily/#constructor_1)(string, FontCollection) | `FontFamily` क्लास का नया इंस्टेंस इनिशियलाइज़ करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| static [GenericMonospace](../../system.drawing/fontfamily/genericmonospace/) { get; } | एक सामान्य मोनोस्पेस FontFamily प्राप्त करता है। |
| static [GenericSansSerif](../../system.drawing/fontfamily/genericsansserif/) { get; } | एक सामान्य सैंस-सेरिफ FontFamily ऑब्जेक्ट प्राप्त करता है। |
| static [GenericSerif](../../system.drawing/fontfamily/genericserif/) { get; } | एक सामान्य सेरिफ FontFamily प्राप्त करता है। |
| [Name](../../system.drawing/fontfamily/name/) { get; } | इस FontFamily का नाम प्राप्त करता है। |
| static [Families](../../system.drawing/fontfamily/families/) { get; } | एक एरे प्राप्त करता है जिसमें वर्तमान ग्राफ़िक्स कॉन्टेक्स्ट से जुड़े सभी FontFamily ऑब्जेक्ट्स होते हैं। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [Dispose](../../system.drawing/fontfamily/dispose/)() | इस FontFamily द्वारा उपयोग किए गए सभी संसाधनों को रिलीज़ करता है। |
| override [Equals](../../system.drawing/fontfamily/equals/)(object) | निर्दिष्ट वस्तु एक FontFamily है या नहीं, और क्या यह इस FontFamily के समान है, यह दर्शाता है। |
| [GetCellAscent](../../system.drawing/fontfamily/getcellascent/)(FontStyle) | निर्दिष्ट शैली की FontFamily का सेल असेंट, डिज़ाइन इकाइयों में, लौटाता है। |
| [GetCellDescent](../../system.drawing/fontfamily/getcelldescent/)(FontStyle) | निर्दिष्ट शैली की FontFamily का सेल डिसेंट, डिज़ाइन इकाइयों में, लौटाता है। |
| [GetEmHeight](../../system.drawing/fontfamily/getemheight/)(FontStyle) | निर्दिष्ट शैली के लिए EM वर्ग की ऊँचाई, फ़ॉन्ट डिज़ाइन इकाइयों में, प्राप्त करता है। |
| override [GetHashCode](../../system.drawing/fontfamily/gethashcode/)() | इस FontFamily के लिए एक हैश कोड प्राप्त करता है। |
| [GetLineSpacing](../../system.drawing/fontfamily/getlinespacing/)(FontStyle) | निर्दिष्ट शैली की FontFamily का लाइन स्पेसिंग, डिज़ाइन इकाइयों में, लौटाता है। लाइन स्पेसिंग दो क्रमिक टेक्स्ट लाइनों की बेस लाइनों के बीच की ऊर्ध्वाधर दूरी है। |
| [GetName](../../system.drawing/fontfamily/getname/)(int) | इस FontFamily का नाम, निर्दिष्ट भाषा में, लौटाता है। |
| [IsStyleAvailable](../../system.drawing/fontfamily/isstyleavailable/)(FontStyle) | निर्दिष्ट FontStyle एन्यूमरेशन उपलब्ध है या नहीं, यह दर्शाता है। |

### संबंधित देखें

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


