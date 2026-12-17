---
title: "क्लास Region"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "System.Drawing.Region क्लास। आयतों और पाथों से बनी ग्राफ़िक्स आकृति के अंदरूनी भाग का वर्णन करता है। इस क्लास को विरासत में नहीं लिया जा सकता"
type: docs
weight: 1020
url: /hi/net/system.drawing/region/
---
## Region class

आयतों और पथों से बनी ग्राफ़िक्स आकार के अंदरूनी भाग का वर्णन करता है। इस वर्ग को विरासत में नहीं लिया जा सकता।

```csharp
public sealed class Region : IDisposable
```

## निर्माता

| नाम | विवरण |
| --- | --- |
| [Region](region/#constructor)() | `Region` क्लास का नया उदाहरण प्रारंभ करता है। |
| [Region](region/#constructor_1)(GraphicsPath) | `Region` क्लास का नया उदाहरण निर्दिष्ट GraphicsPath के साथ प्रारंभ करता है। |
| [Region](region/#constructor_3)(Rectangle) | `Region` क्लास का नया उदाहरण निर्दिष्ट Rectangle संरचना से प्रारंभ करता है। |
| [Region](region/#constructor_4)(RectangleF) | `Region` क्लास का नया उदाहरण निर्दिष्ट RectangleF संरचना से प्रारंभ करता है। |
| [Region](region/#constructor_2)(RegionData) | `Region` क्लास का नया उदाहरण निर्दिष्ट डेटा से प्रारंभ करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [Clone](../../system.drawing/region/clone/)() | इस Region की सटीक प्रतिलिपि बनाता है। |
| [Complement](../../system.drawing/region/complement/#complement)(GraphicsPath) | इस Region को अपडेट करता है ताकि इसमें निर्दिष्ट GraphicsPath का वह भाग शामिल हो जो इस Region के साथ प्रतिच्छेद नहीं करता। |
| [Complement](../../system.drawing/region/complement/#complement_1)(Rectangle) | इस Region को अपडेट करता है ताकि इसमें निर्दिष्ट Rectangle संरचना का वह भाग शामिल हो जो इस Region के साथ प्रतिच्छेद नहीं करता। |
| [Complement](../../system.drawing/region/complement/#complement_2)(RectangleF) | इस Region को अपडेट करता है ताकि इसमें निर्दिष्ट RectangleF संरचना का वह भाग शामिल हो जो इस Region के साथ प्रतिच्छेद नहीं करता। |
| [Complement](../../system.drawing/region/complement/#complement_3)(Region) | इस Region को अपडेट करता है ताकि इसमें निर्दिष्ट Region का वह भाग शामिल हो जो इस Region के साथ प्रतिच्छेद नहीं करता। |
| [Dispose](../../system.drawing/region/dispose/)() | इस Region द्वारा उपयोग किए गए सभी संसाधनों को मुक्त करता है। |
| [Equals](../../system.drawing/region/equals/#equals)(Region, Graphics) | जाँचता है कि निर्दिष्ट Region निर्दिष्ट ड्रॉइंग सतह पर इस Region के समान है या नहीं। |
| [Exclude](../../system.drawing/region/exclude/#exclude)(GraphicsPath) | इस Region को अपडेट करता है ताकि इसमें केवल उसका वह अंदरूनी भाग शामिल हो जो निर्दिष्ट GraphicsPath के साथ प्रतिच्छेद नहीं करता। |
| [Exclude](../../system.drawing/region/exclude/#exclude_1)(Rectangle) | इस Region को अपडेट करता है ताकि इसमें केवल उसका वह अंदरूनी भाग शामिल हो जो निर्दिष्ट Rectangle संरचना के साथ प्रतिच्छेद नहीं करता। |
| [Exclude](../../system.drawing/region/exclude/#exclude_2)(RectangleF) | इस Region को अपडेट करता है ताकि इसमें केवल उसका वह अंदरूनी भाग शामिल हो जो निर्दिष्ट RectangleF संरचना के साथ प्रतिच्छेद नहीं करता। |
| [Exclude](../../system.drawing/region/exclude/#exclude_3)(Region) | इस Region को अपडेट करता है ताकि इसमें केवल उसका वह अंदरूनी भाग शामिल हो जो निर्दिष्ट Region के साथ प्रतिच्छेद नहीं करता। |
| [GetBounds](../../system.drawing/region/getbounds/)(Graphics) | Graphics ऑब्जेक्ट की ड्रॉइंग सतह पर इस Region को सीमित करने वाले आयत को दर्शाने वाली RectangleF संरचना प्राप्त करता है। |
| [GetRegionData](../../system.drawing/region/getregiondata/)() | एक RegionData लौटाता है जो इस Region का वर्णन करने वाली जानकारी को दर्शाता है। |
| [GetRegionScans](../../system.drawing/region/getregionscans/)(Matrix) | निर्दिष्ट मैट्रिक्स रूपांतरण लागू होने के बाद इस Region का अनुमान लगाने वाले RectangleF संरचनाओं की एक सरणी लौटाता है। |
| [Intersect](../../system.drawing/region/intersect/#intersect)(GraphicsPath) | इस Region को निर्दिष्ट GraphicsPath के साथ उसके प्रतिच्छेदन में अपडेट करता है। |
| [Intersect](../../system.drawing/region/intersect/#intersect_1)(Rectangle) | इस Region को निर्दिष्ट Rectangle संरचना के साथ उसके प्रतिच्छेदन में अपडेट करता है। |
| [Intersect](../../system.drawing/region/intersect/#intersect_2)(RectangleF) | इस Region को निर्दिष्ट RectangleF संरचना के साथ उसके प्रतिच्छेदन में अपडेट करता है। |
| [Intersect](../../system.drawing/region/intersect/#intersect_3)(Region) | इस Region को निर्दिष्ट Region के साथ उसके प्रतिच्छेदन में अपडेट करता है। |
| [IsEmpty](../../system.drawing/region/isempty/)(Graphics) | जाँचता है कि क्या इस Region का निर्दिष्ट ड्रॉइंग सतह पर खाली आंतरिक भाग है। |
| [IsInfinite](../../system.drawing/region/isinfinite/)(Graphics) | जाँचता है कि क्या इस Region का निर्दिष्ट ड्रॉइंग सतह पर अनंत आंतरिक भाग है। |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_7)(Point) | जाँचता है कि क्या निर्दिष्ट Point संरचना इस Region के भीतर सम्मिलित है। |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_9)(PointF) | जाँचता है कि क्या निर्दिष्ट PointF संरचना इस Region के भीतर सम्मिलित है। |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_11)(Rectangle) | जाँचता है कि क्या निर्दिष्ट Rectangle संरचना का कोई भाग इस Region के भीतर सम्मिलित है। |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_13)(RectangleF) | जाँचता है कि क्या निर्दिष्ट RectangleF संरचना का कोई भाग इस Region के भीतर सम्मिलित है। |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_3)(float, float) | जाँचता है कि क्या निर्दिष्ट बिंदु इस Region के भीतर सम्मिलित है। |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_8)(Point, Graphics) | जाँचता है कि क्या निर्दिष्ट Point संरचना इस Region के भीतर सम्मिलित है जब निर्दिष्ट Graphics का उपयोग करके चित्रित किया जाता है। |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_10)(PointF, Graphics) | जाँचता है कि क्या निर्दिष्ट PointF संरचना इस Region के भीतर सम्मिलित है जब निर्दिष्ट Graphics का उपयोग करके चित्रित किया जाता है। |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_12)(Rectangle, Graphics) | जाँचता है कि क्या निर्दिष्ट Rectangle संरचना का कोई भाग इस Region के भीतर सम्मिलित है जब निर्दिष्ट Graphics का उपयोग करके चित्रित किया जाता है। |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_14)(RectangleF, Graphics) | जाँचता है कि क्या निर्दिष्ट RectangleF संरचना का कोई भाग इस Region के भीतर सम्मिलित है जब निर्दिष्ट Graphics का उपयोग करके चित्रित किया जाता है। |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_6)(float, float, Graphics) | जाँचता है कि क्या निर्दिष्ट बिंदु इस Region के भीतर सम्मिलित है जब निर्दिष्ट Graphics का उपयोग करके चित्रित किया जाता है। |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_2)(int, int, Graphics) | जाँचता है कि क्या निर्दिष्ट बिंदु इस Region ऑब्जेक्ट के भीतर सम्मिलित है जब निर्दिष्ट Graphics ऑब्जेक्ट का उपयोग करके चित्रित किया जाता है। |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_4)(float, float, float, float) | जाँचता है कि क्या निर्दिष्ट rectangle का कोई भाग इस Region के भीतर सम्मिलित है। |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible)(int, int, int, int) | जाँचता है कि क्या निर्दिष्ट rectangle का कोई भाग इस Region के भीतर सम्मिलित है। |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_5)(float, float, float, float, Graphics) | जाँचता है कि क्या निर्दिष्ट rectangle का कोई भाग इस Region के भीतर सम्मिलित है जब निर्दिष्ट Graphics का उपयोग करके चित्रित किया जाता है। |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_1)(int, int, int, int, Graphics) | जाँचता है कि क्या निर्दिष्ट rectangle का कोई भाग इस Region के भीतर सम्मिलित है जब निर्दिष्ट Graphics का उपयोग करके चित्रित किया जाता है। |
| [MakeEmpty](../../system.drawing/region/makeempty/)() | इस Region को एक खाली आंतरिक भाग में प्रारंभ करता है। |
| [MakeInfinite](../../system.drawing/region/makeinfinite/)() | इस Region ऑब्जेक्ट को एक अनंत आंतरिक भाग में प्रारंभ करता है। |
| [Transform](../../system.drawing/region/transform/)(Matrix) | निर्दिष्ट Matrix द्वारा इस Region को रूपांतरित करता है। |
| [Translate](../../system.drawing/region/translate/#translate_1)(float, float) | निर्दिष्ट मात्रा द्वारा इस Region के निर्देशांक को ऑफसेट करता है। |
| [Translate](../../system.drawing/region/translate/#translate)(int, int) | निर्दिष्ट मात्रा द्वारा इस Region के निर्देशांक को ऑफसेट करता है। |
| [Union](../../system.drawing/region/union/#union)(GraphicsPath) | इस Region को स्वयं और निर्दिष्ट GraphicsPath के संघ में अपडेट करता है। |
| [Union](../../system.drawing/region/union/#union_1)(Rectangle) | इस Region को स्वयं और निर्दिष्ट Rectangle संरचना के संघ में अपडेट करता है। |
| [Union](../../system.drawing/region/union/#union_2)(RectangleF) | इस Region को स्वयं और निर्दिष्ट RectangleF संरचना के संघ में अपडेट करता है। |
| [Union](../../system.drawing/region/union/#union_3)(Region) | इस Region को स्वयं और निर्दिष्ट Region के संघ में अपडेट करता है। |
| [Xor](../../system.drawing/region/xor/#xor)(GraphicsPath) | इस Region को स्वयं और निर्दिष्ट GraphicsPath के प्रतिच्छेदन को घटाकर संघ में अपडेट करता है। |
| [Xor](../../system.drawing/region/xor/#xor_1)(Rectangle) | इस Region को स्वयं और निर्दिष्ट Rectangle संरचना के प्रतिच्छेदन को घटाकर संघ में अपडेट करता है। |
| [Xor](../../system.drawing/region/xor/#xor_2)(RectangleF) | इस Region को स्वयं और निर्दिष्ट RectangleF संरचना के प्रतिच्छेदन को घटाकर संघ में अपडेट करता है। |
| [Xor](../../system.drawing/region/xor/#xor_3)(Region) | इस Region को स्वयं और निर्दिष्ट Region के प्रतिच्छेदन को घटाकर संघ में अपडेट करता है। |

### संबंधित देखें

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


