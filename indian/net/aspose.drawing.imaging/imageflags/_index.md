---
title: "Enum ImageFlags"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Aspose.Drawing.Imaging.ImageFlags enum. यह Image ऑब्जेक्ट में मौजूद पिक्सेल डेटा के गुणों को निर्दिष्ट करता है। Flags प्रॉपर्टी इस एन्यूमरेशन का एक सदस्य लौटाती है। इस एन्यूमरेशन में FlagsAttribute विशेषता है जो उसके सदस्य मानों के बिटवाइज़ संयोजन की अनुमति देती है"
type: docs
weight: 730
url: /hi/net/aspose.drawing.imaging/imageflags/
---
## ImageFlags enumeration

एक [`Image`](../../aspose.drawing/image/) ऑब्जेक्ट में मौजूद पिक्सेल डेटा के गुणों को निर्दिष्ट करता है। Flags प्रॉपर्टी इस एन्यूमरेशन का एक सदस्य लौटाती है। इस एन्यूमरेशन में FlagsAttribute विशेषता है जो उसके सदस्य मानों के बिटवाइज़ संयोजन की अनुमति देती है।

```csharp
[Flags]
public enum ImageFlags
```

### मान

| नाम | मान | विवरण |
| --- | --- | --- |
| None | `0` | कोई फ़ॉर्मेट जानकारी नहीं है। |
| Scalable | `1` | पिक्सेल डेटा स्केलेबल है। |
| HasAlpha | `2` | पिक्सेल डेटा में अल्फा जानकारी शामिल है। |
| HasTranslucent | `4` | निर्दिष्ट करता है कि पिक्सेल डेटा में अल्फा मान 0 (पारदर्शी) और 255 (अपारदर्शी) के अलावा हैं। |
| PartiallyScalable | `8` | पिक्सेल डेटा आंशिक रूप से स्केलेबल है, लेकिन कुछ सीमाएँ हैं। |
| ColorSpaceRgb | `10` | पिक्सेल डेटा RGB कलर स्पेस का उपयोग करता है। |
| ColorSpaceCmyk | `20` | पिक्सेल डेटा CMYK कलर स्पेस का उपयोग करता है। |
| ColorSpaceGray | `40` | पिक्सेल डेटा ग्रेस्केल है। |
| ColorSpaceYcbcr | `80` | निर्दिष्ट करता है कि इमेज YCBCR कलर स्पेस का उपयोग करके संग्रहीत है। |
| ColorSpaceYcck | `100` | निर्दिष्ट करता है कि इमेज YCCK कलर स्पेस का उपयोग करके संग्रहीत है। |
| HasRealDpi | `1000` | निर्दिष्ट करता है कि डॉट्स प्रति इंच जानकारी इमेज में संग्रहीत है। |
| HasRealPixelSize | `2000` | निर्दिष्ट करता है कि पिक्सेल आकार इमेज में संग्रहीत है। |
| ReadOnly | `10000` | पिक्सेल डेटा केवल-रीड है। |
| Caching | `20000` | पिक्सेल डेटा तेज़ एक्सेस के लिए कैश किया जा सकता है। |

### संबंधित देखें

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


