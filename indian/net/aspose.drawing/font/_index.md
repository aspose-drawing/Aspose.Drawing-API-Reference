---
title: "क्लास Font"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Aspose.Drawing.Font क्लास। टेक्स्ट के लिए एक विशिष्ट फ़ॉर्मेट को परिभाषित करता है जिसमें फ़ॉन्ट फ़ेस, आकार और शैली एट्रिब्यूट्स शामिल हैं। इस क्लास को विरासत में नहीं लिया जा सकता।"
type: docs
weight: 470
url: /hi/net/aspose.drawing/font/
---
## Font class

पाठ के लिए एक विशिष्ट प्रारूप परिभाषित करता है, जिसमें फ़ॉन्ट फ़ेस, आकार और शैली विशेषताएँ शामिल हैं। यह क्लास विरासत में नहीं ली जा सकती।

```csharp
public sealed class Font : IDisposable
```

## निर्माता

| नाम | विवरण |
| --- | --- |
| [Font](font/#constructor)(Font, FontStyle) | `Font` क्लास का एक नया इंस्टेंस प्रारंभ करता है जो निर्दिष्ट मौजूदा Font और FontStyle एन्यूमरेशन का उपयोग करता है.. |
| [Font](font/#constructor_1)(FontFamily, float) | `Font` क्लास का एक नया इंस्टेंस प्रारंभ करता है। |
| [Font](font/#constructor_7)(string, float) | निर्दिष्ट आकार का उपयोग करके `Font` क्लास का एक नया इंस्टेंस प्रारंभ करता है। |
| [Font](font/#constructor_2)(FontFamily, float, FontStyle) | निर्दिष्ट आकार और शैली का उपयोग करके `Font` क्लास का एक नया इंस्टेंस प्रारंभ करता है.. |
| [Font](font/#constructor_6)(FontFamily, float, GraphicsUnit) | निर्दिष्ट आकार और इकाई का उपयोग करके `Font` क्लास की नई इंस्टेंस को इनिशियलाइज़ करता है। शैली को Regular पर सेट करता है। |
| [Font](font/#constructor_8)(string, float, FontStyle) | निर्दिष्ट आकार और शैली का उपयोग करके `Font` क्लास की नई इंस्टेंस को इनिशियलाइज़ करता है। |
| [Font](font/#constructor_12)(string, float, GraphicsUnit) | निर्दिष्ट आकार और इकाई का उपयोग करके `Font` क्लास की नई इंस्टेंस को इनिशियलाइज़ करता है। शैली को Regular पर सेट किया गया है। |
| [Font](font/#constructor_3)(FontFamily, float, FontStyle, GraphicsUnit) | निर्दिष्ट आकार, शैली और इकाई का उपयोग करके `Font` क्लास की नई इंस्टेंस को इनिशियलाइज़ करता है। |
| [Font](font/#constructor_9)(string, float, FontStyle, GraphicsUnit) | निर्दिष्ट आकार, शैली और इकाई का उपयोग करके `Font` क्लास की नई इंस्टेंस को इनिशियलाइज़ करता है। |
| [Font](font/#constructor_4)(FontFamily, float, FontStyle, GraphicsUnit, byte) | निर्दिष्ट आकार, शैली, इकाई और कैरेक्टर सेट का उपयोग करके `Font` क्लास की नई इंस्टेंस को इनिशियलाइज़ करता है.. |
| [Font](font/#constructor_10)(string, float, FontStyle, GraphicsUnit, byte) | निर्दिष्ट आकार, शैली, इकाई और कैरेक्टर सेट का उपयोग करके `Font` क्लास की नई इंस्टेंस को इनिशियलाइज़ करता है। |
| [Font](font/#constructor_5)(FontFamily, float, FontStyle, GraphicsUnit, byte, bool) | निर्दिष्ट आकार, शैली, इकाई और कैरेक्टर सेट का उपयोग करके `Font` क्लास की नई इंस्टेंस को इनिशियलाइज़ करता है.. |
| [Font](font/#constructor_11)(string, float, FontStyle, GraphicsUnit, byte, bool) | निर्दिष्ट आकार, शैली, इकाई और कैरेक्टर सेट का उपयोग करके `Font` क्लास की नई इंस्टेंस को इनिशियलाइज़ करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [Bold](../../aspose.drawing/font/bold/) { get; } | यह बताने के लिए एक मान प्राप्त करता है कि यह Font बोल्ड है या नहीं। |
| [FontFamily](../../aspose.drawing/font/fontfamily/) { get; } | इस Font से संबंधित FontFamily को प्राप्त करता है। |
| [GdiCharSet](../../aspose.drawing/font/gdicharset/) { get; } | इस Font द्वारा उपयोग किए जाने वाले GDI कैरेक्टर सेट को निर्दिष्ट करने वाला बाइट मान प्राप्त करता है। |
| [GdiVerticalFont](../../aspose.drawing/font/gdiverticalfont/) { get; } | यह बताने के लिए एक मान प्राप्त करता है कि यह Font GDI वर्टिकल फ़ॉन्ट से व्युत्पन्न है या नहीं.. |
| [Height](../../aspose.drawing/font/height/) { get; } | इस फ़ॉन्ट की लाइन स्पेसिंग को प्राप्त करता है। |
| [IsSystemFont](../../aspose.drawing/font/issystemfont/) { get; } | यह बताने के लिए एक मान प्राप्त करता है कि फ़ॉन्ट SystemFonts का सदस्य है या नहीं। |
| [Italic](../../aspose.drawing/font/italic/) { get; } | यह बताने के लिए एक मान प्राप्त करता है कि यह Font इटैलिक है या नहीं। |
| [Name](../../aspose.drawing/font/name/) { get; } | इस Font का फेस नेम प्राप्त करता है। |
| [OriginalFontName](../../aspose.drawing/font/originalfontname/) { get; } | मूल रूप से निर्दिष्ट फ़ॉन्ट का नाम प्राप्त करता है। |
| [Size](../../aspose.drawing/font/size/) { get; } | Unit प्रॉपर्टी द्वारा निर्दिष्ट इकाइयों में मापे गए इस Font के em-size को प्राप्त करता है। |
| [SizeInPoints](../../aspose.drawing/font/sizeinpoints/) { get; } | इस Font का em-size, पॉइंट्स में, प्राप्त करता है। |
| [Strikeout](../../aspose.drawing/font/strikeout/) { get; } | यह बताने के लिए एक मान प्राप्त करता है कि यह Font फ़ॉन्ट के माध्यम से एक क्षैतिज रेखा निर्दिष्ट करता है या नहीं। |
| [Style](../../aspose.drawing/font/style/) { get; } | इस Font के लिए शैली जानकारी प्राप्त करता है। |
| [SystemFontName](../../aspose.drawing/font/systemfontname/) { get; } | यदि IsSystemFont प्रॉपर्टी true लौटाती है तो सिस्टम फ़ॉन्ट का नाम प्राप्त करता है। |
| [Underline](../../aspose.drawing/font/underline/) { get; } | यह बताने के लिए एक मान प्राप्त करता है कि यह Font अंडरलाइन है या नहीं। |
| [Unit](../../aspose.drawing/font/unit/) { get; } | इस Font के लिए माप इकाई प्राप्त करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [Clone](../../aspose.drawing/font/clone/)() | इस Font की एक सटीक कॉपी बनाता है। |
| [Dispose](../../aspose.drawing/font/dispose/)() | इस Font द्वारा उपयोग किए गए सभी संसाधनों को रिलीज़ करता है। |
| override [Equals](../../aspose.drawing/font/equals/)(object) | यह दर्शाता है कि निर्दिष्ट ऑब्जेक्ट एक Font है और इस Font के समान FontFamily, GdiVerticalFont, GdiCharSet, Style, Size, और Unit प्रॉपर्टी मान रखता है। |
| override [GetHashCode](../../aspose.drawing/font/gethashcode/)() | इस Font के लिए हैश कोड प्राप्त करता है। |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight)() | इस फ़ॉन्ट की पंक्ति अंतराल को पिक्सेल में लौटाता है। |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight_2)(float) | निर्दिष्ट लंबवत रिज़ॉल्यूशन वाले डिवाइस पर खींचे जाने पर इस Font की ऊँचाई को पिक्सेल में लौटाता है। |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight_1)(Graphics) | निर्दिष्ट Graphics की वर्तमान इकाई में इस फ़ॉन्ट की पंक्ति अंतराल को लौटाता है। |
| override [ToString](../../aspose.drawing/font/tostring/)() | इस Font का मानव-पठनीय स्ट्रिंग प्रतिनिधित्व लौटाता है। |

### संबंधित देखें

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


