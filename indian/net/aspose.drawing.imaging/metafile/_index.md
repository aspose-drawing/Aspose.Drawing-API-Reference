---
title: "क्लास Metafile"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Aspose.Drawing.Imaging.Metafile class. एक ग्राफिक मेटाफाइल को परिभाषित करता है। एक मेटाफाइल में रिकॉर्ड्स होते हैं जो ग्राफ़िक्स ऑपरेशनों की क्रमबद्धता का वर्णन करते हैं, जिन्हें रिकॉर्ड, निर्मित और पुनः चलाया जा सकता है। यह class उत्तराधिकार नहीं किया जा सकता।"
type: docs
weight: 770
url: /hi/net/aspose.drawing.imaging/metafile/
---
## Metafile class

एक ग्राफिक मेटाफाइल को परिभाषित करता है। एक मेटाफाइल में रिकॉर्ड्स होते हैं जो ग्राफिक ऑपरेशनों की श्रृंखला का वर्णन करते हैं, जिन्हें रिकॉर्ड (निर्मित) किया जा सकता है और पुनः चलाया (प्रदर्शित) जा सकता है। यह क्लास विरासत में नहीं ली जा सकती।

```csharp
public sealed class Metafile : Image
```

## निर्माता

| नाम | विवरण |
| --- | --- |
| [Metafile](metafile/#constructor_2)(Stream) | निर्दिष्ट डेटा स्ट्रीम से `Metafile` क्लास का नया उदाहरण आरंभ करता है। |
| [Metafile](metafile/#constructor_6)(string) | निर्दिष्ट फ़ाइल नाम से `Metafile` क्लास का नया उदाहरण आरंभ करता है। |
| [Metafile](metafile/#constructor_1)(IntPtr, bool) | निर्दिष्ट हैंडल से `Metafile` क्लास का नया उदाहरण आरंभ करता है। |
| [Metafile](metafile/#constructor)(IntPtr, EmfType) | डिवाइस कॉन्टेक्स्ट के हैंडल और Metafile के फ़ॉर्मेट को निर्दिष्ट करने वाले EmfType एनेमरेशन से `Metafile` क्लास का नया उदाहरण आरंभ करता है। |
| [Metafile](metafile/#constructor_3)(Stream, IntPtr) | निर्दिष्ट डेटा स्ट्रीम और डिवाइस कॉन्टेक्स्ट के Windows हैंडल से `Metafile` क्लास का नया उदाहरण आरंभ करता है। /&gt;. |
| [Metafile](metafile/#constructor_7)(string, IntPtr) | निर्दिष्ट फ़ाइल नाम से `Metafile` क्लास का नया उदाहरण आरंभ करता है। |
| [Metafile](metafile/#constructor_4)(Stream, IntPtr, EmfType) | निर्दिष्ट डेटा स्ट्रीम, डिवाइस कॉन्टेक्स्ट के Windows हैंडल, और Metafile के फ़ॉर्मेट को निर्दिष्ट करने वाले EmfType एनेमरेशन से `Metafile` क्लास का नया उदाहरण आरंभ करता है। |
| [Metafile](metafile/#constructor_5)(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) | निर्दिष्ट डेटा स्ट्रीम, डिवाइस कॉन्टेक्स्ट के Windows हैंडल, और Metafile के फ़ॉर्मेट को निर्दिष्ट करने वाले EmfType एनेमरेशन से `Metafile` क्लास का नया उदाहरण आरंभ करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | इस Image के लिए [`ImageFlags`](../imageflags/) के बिटवाइज़ संयोजन को दर्शाने वाला पूर्णांक प्राप्त करता है। |
| override [FrameDimensionsList](../../aspose.drawing.imaging/metafile/framedimensionslist/) { get; } | इस Image के भीतर फ्रेमों के आयामों का प्रतिनिधित्व करने वाले GUIDs की एक सरणी प्राप्त करता है। |
| override [Height](../../aspose.drawing.imaging/metafile/height/) { get; } | इस Metafile की ऊँचाई (पिक्सेल में) प्राप्त करता है। |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | इस Image का क्षैतिज रिज़ॉल्यूशन, पिक्सेल प्रति इंच में, प्राप्त करता है। |
| override [Palette](../../aspose.drawing.imaging/metafile/palette/) { get; set; } | इस Image के लिए उपयोग की जाने वाली रंग पैलेट को प्राप्त करता है या सेट करता है। |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | इस छवि की चौड़ाई और ऊँचाई प्राप्त करता है। |
| override [PixelFormat](../../aspose.drawing.imaging/metafile/pixelformat/) { get; } | इस Image के लिए पिक्सेल फ़ॉर्मेट प्राप्त करता है। |
| override [PropertyIdList](../../aspose.drawing.imaging/metafile/propertyidlist/) { get; } | इस Image में संग्रहीत प्रॉपर्टी आइटम्स के IDs प्राप्त करता है। |
| override [PropertyItems](../../aspose.drawing.imaging/metafile/propertyitems/) { get; } | इस Image में संग्रहीत सभी प्रॉपर्टी आइटम्स (मेटाडेटा के टुकड़े) प्राप्त करता है। |
| override [RawFormat](../../aspose.drawing.imaging/metafile/rawformat/) { get; } | इस Image का फ़ाइल फ़ॉर्मेट प्राप्त करता है। |
| [Size](../../aspose.drawing/image/size/) { get; } | इस छवि की चौड़ाई और ऊँचाई, पिक्सेल में, प्राप्त करता है। |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | छवि के बारे में अतिरिक्त डेटा प्रदान करने वाले ऑब्जेक्ट को प्राप्त करता है या सेट करता है। |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | इस Image का ऊर्ध्वाधर रिज़ॉल्यूशन, पिक्सेल प्रति इंच में, प्राप्त करता है। |
| override [Width](../../aspose.drawing.imaging/metafile/width/) { get; } | इस Metafile की चौड़ाई (पिक्सेल में) प्राप्त करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | इस Image की एक सटीक प्रति बनाता है। |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | इस Image द्वारा उपयोग किए गए सभी संसाधनों को रिलीज़ करता है। |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | निर्दिष्ट इकाई में छवि की सीमाएँ प्राप्त करता है। |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | निर्दिष्ट आयाम के फ्रेमों की संख्या लौटाता है। |
| [GetHenhmetafile](../../aspose.drawing.imaging/metafile/gethenhmetafile/)() | एक एन्हांस्ड Metafile के लिए Windows हैंडल लौटाता है। |
| [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/)() | इस Metafile से संबंधित MetafileHeader को लौटाता है। |
| override [GetPropertyItem](../../aspose.drawing.imaging/metafile/getpropertyitem/)(int) | इस Image से निर्दिष्ट प्रॉपर्टी आइटम प्राप्त करता है। |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | इस Image के लिए एक थंबनेल लौटाता है। |
| [PlayRecord](../../aspose.drawing.imaging/metafile/playrecord/)(EmfPlusRecordType, int, int, byte[]) | एक व्यक्तिगत मेटाफाइल रिकॉर्ड चलाता है। |
| override [RemovePropertyItem](../../aspose.drawing.imaging/metafile/removepropertyitem/)(int) | इस Image से निर्दिष्ट प्रॉपर्टी आइटम को हटाता है। |
| override [RotateFlip](../../aspose.drawing.imaging/metafile/rotateflip/)(RotateFlipType) | यह विधि Image को घुमाती, पलटती, या घुमाती और पलटती है। |
| [Save](../../aspose.drawing/image/save/)(string) | इस Image को निर्दिष्ट फ़ाइल या स्ट्रीम में सहेजता है। |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | इस image को निर्दिष्ट फ़ॉर्मेट में निर्दिष्ट स्ट्रीम में सहेजता है। |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | इस Image को निर्दिष्ट फ़ॉर्मेट में निर्दिष्ट फ़ाइल में सहेजता है। |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | इस image को निर्दिष्ट स्ट्रीम में, निर्दिष्ट एन्कोडर और image एन्कोडर पैरामीटरों के साथ सहेजता है। |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | इस Image को निर्दिष्ट फ़ाइल में, निर्दिष्ट एन्कोडर और image-encoder पैरामीटरों के साथ सहेजता है। |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | पहले किए गए Image.Save(...) मेथड कॉल में निर्दिष्ट फ़ाइल या स्ट्रीम में एक फ्रेम जोड़ता है। इस विधि का उपयोग कई-फ़्रेम वाली image से चयनित फ्रेम को दूसरी कई-फ़्रेम वाली image में सहेजने के लिए करें। |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | पहले किए गए Image.Save(...) मेथड कॉल में निर्दिष्ट फ़ाइल या स्ट्रीम में एक फ्रेम जोड़ता है। |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | आयाम और सूचकांक द्वारा निर्दिष्ट फ्रेम का चयन करता है। |
| override [SetPropertyItem](../../aspose.drawing.imaging/metafile/setpropertyitem/)(PropertyItem) | इस Image में एक प्रॉपर्टी आइटम (मेटाडेटा का टुकड़ा) संग्रहीत करता है। |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader)(Stream) | निर्दिष्ट Metafile से संबंधित MetafileHeader को लौटाता है। |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader_1)(string) | निर्दिष्ट Metafile से संबंधित MetafileHeader को लौटाता है। |

### संबंधित देखें

* class [Image](../../aspose.drawing/image/)
* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


