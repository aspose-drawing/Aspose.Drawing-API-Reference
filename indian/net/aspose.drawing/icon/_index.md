---
title: "क्लास Icon"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Aspose.Drawing.Icon क्लास। एक विंडोज़ आइकन का प्रतिनिधित्व करता है जो एक छोटा बिटमैप इमेज है और वस्तु को दर्शाने के लिए उपयोग किया जाता है। आइकनों को पारदर्शी बिटमैप माना जा सकता है हालांकि उनका आकार सिस्टम द्वारा निर्धारित होता है।"
type: docs
weight: 540
url: /hi/net/aspose.drawing/icon/
---
## Icon class

Windows आइकन का प्रतिनिधित्व करता है, जो एक छोटा बिटमैप चित्र है जिसका उपयोग किसी वस्तु को दर्शाने के लिए किया जाता है। आइकनों को पारदर्शी बिटमैप माना जा सकता है, हालांकि उनका आकार सिस्टम द्वारा निर्धारित किया जाता है।

```csharp
public sealed class Icon : ICloneable, IDisposable, ISerializable
```

## निर्माता

| नाम | विवरण |
| --- | --- |
| [Icon](icon/#constructor_2)(Stream) | निर्दिष्ट डेटा स्ट्रीम से `Icon` क्लास का एक नया इंस्टेंस प्रारंभ करता है। |
| [Icon](icon/#constructor_5)(string) | निर्दिष्ट फ़ाइल नाम से `Icon` क्लास का एक नया इंस्टेंस प्रारंभ करता है। |
| [Icon](icon/#constructor)(Icon, Size) | `Icon` क्लास का एक नया इंस्टेंस प्रारंभ करता है और अनुरोधित आकार से मेल खाने वाले आइकन के संस्करण को खोजने का प्रयास करता है। |
| [Icon](icon/#constructor_3)(Stream, Size) | निर्दिष्ट स्ट्रीम से निर्दिष्ट आकार का `Icon` क्लास का एक नया इंस्टेंस प्रारंभ करता है। |
| [Icon](icon/#constructor_6)(string, Size) | निर्दिष्ट फ़ाइल से निर्दिष्ट आकार का `Icon` क्लास का एक नया इंस्टेंस प्रारंभ करता है। |
| [Icon](icon/#constructor_8)(Type, string) | निर्दिष्ट असेंबली में संसाधन से `Icon` क्लास का एक नया इंस्टेंस प्रारंभ करता है। |
| [Icon](icon/#constructor_1)(Icon, int, int) | `Icon` क्लास का एक नया इंस्टेंस प्रारंभ करता है और अनुरोधित आकार से मेल खाने वाले आइकन के संस्करण को खोजने का प्रयास करता है.. |
| [Icon](icon/#constructor_4)(Stream, int, int) | निर्दिष्ट डेटा स्ट्रीम से और निर्दिष्ट चौड़ाई व ऊँचाई के साथ `Icon` क्लास का एक नया इंस्टेंस प्रारंभ करता है। |
| [Icon](icon/#constructor_7)(string, int, int) | निर्दिष्ट फ़ाइल से निर्दिष्ट चौड़ाई और ऊँचाई के साथ `Icon` क्लास का एक नया इंस्टेंस प्रारंभ करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [Handle](../../aspose.drawing/icon/handle/) { get; } | इस Icon के हैंडल को प्राप्त करता है। यह हैंडल की प्रतिलिपि नहीं है; इसे मुक्त न करें। |
| [Height](../../aspose.drawing/icon/height/) { get; } | इस Icon की ऊँचाई प्राप्त करता है। |
| [Size](../../aspose.drawing/icon/size/) { get; } | इस Icon का आकार प्राप्त करता है। |
| [Width](../../aspose.drawing/icon/width/) { get; } | इस Icon की चौड़ाई प्राप्त करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| static [ExtractAssociatedIcon](../../aspose.drawing/icon/extractassociatedicon/)(string) | निर्दिष्ट फ़ाइल में मौजूद छवि का आइकन प्रतिनिधित्व लौटाता है। |
| static [FromHandle](../../aspose.drawing/icon/fromhandle/)(IntPtr) | निर्दिष्ट Windows हैंडल (HICON) से एक GDI+ Icon बनाता है। |
| [Clone](../../aspose.drawing/icon/clone/)() | Icon को क्लोन करता है, एक डुप्लिकेट छवि बनाते हुए। |
| [Dispose](../../aspose.drawing/icon/dispose/)() | अनुप्रयोग-परिभाषित कार्यों को निष्पादित करता है जो अनमैनेज्ड संसाधनों को मुक्त करने, जारी करने या रीसेट करने से संबंधित होते हैं। |
| [Save](../../aspose.drawing/icon/save/)(Stream) | इस Icon को निर्दिष्ट आउटपुट स्ट्रीम में सहेजता है। |
| [ToBitmap](../../aspose.drawing/icon/tobitmap/)() | इस Icon को GDI+ Bitmap में परिवर्तित करता है। |
| override [ToString](../../aspose.drawing/icon/tostring/)() | Icon का वर्णन करने वाली मानव-पठनीय स्ट्रिंग प्राप्त करता है। |

### संबंधित देखें

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


