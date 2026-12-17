---
title: "क्लास Bitmap"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "System.Drawing.Bitmap क्लास। एक बिटमैप को संलग्न करता है जिसमें ग्राफ़िक्स इमेज के पिक्सेल डेटा और उसकी विशेषताएँ होती हैं। एक Bitmap वह ऑब्जेक्ट है जिसका उपयोग पिक्सेल डेटा द्वारा परिभाषित छवियों के साथ काम करने के लिए किया जाता है।"
type: docs
weight: 40
url: /hi/net/system.drawing/bitmap/
---
## Bitmap class

एक बिटमैप को संलग्न करता है, जिसमें ग्राफ़िक्स इमेज के पिक्सेल डेटा और उसकी विशेषताएँ होती हैं। एक `Bitmap` वह ऑब्जेक्ट है जिसका उपयोग पिक्सेल डेटा द्वारा परिभाषित छवियों के साथ काम करने के लिए किया जाता है।

```csharp
public class Bitmap : Image
```

## निर्माता

| नाम | विवरण |
| --- | --- |
| [Bitmap](bitmap/#constructor_3)(Image) | निर्दिष्ट मौजूदा छवि से `Bitmap` वर्ग की नई इंस्टेंस को प्रारंभ करता है। |
| [Bitmap](bitmap/#constructor_6)(Stream) | निर्दिष्ट डेटा स्ट्रीम से `Bitmap` वर्ग की नई इंस्टेंस को प्रारंभ करता है। |
| [Bitmap](bitmap/#constructor_8)(string) | निर्दिष्ट फ़ाइल से `Bitmap` वर्ग की नई इंस्टेंस को प्रारंभ करता है। |
| [Bitmap](bitmap/#constructor_5)(Image, Size) | निर्दिष्ट मौजूदा छवि से, निर्दिष्ट आकार में स्केल करके, `Bitmap` वर्ग की नई इंस्टेंस को प्रारंभ करता है। |
| [Bitmap](bitmap/#constructor)(int, int) | निर्दिष्ट आकार के साथ `Bitmap` वर्ग की नई इंस्टेंस को प्रारंभ करता है। |
| [Bitmap](bitmap/#constructor_7)(Stream, bool) | निर्दिष्ट डेटा स्ट्रीम से `Bitmap` वर्ग की नई इंस्टेंस को प्रारंभ करता है। |
| [Bitmap](bitmap/#constructor_9)(string, bool) | निर्दिष्ट फ़ाइल से `Bitmap` वर्ग की नई इंस्टेंस को प्रारंभ करता है। |
| [Bitmap](bitmap/#constructor_4)(Image, int, int) | निर्दिष्ट मौजूदा छवि से, निर्दिष्ट आकार में स्केल करके, `Bitmap` वर्ग की नई इंस्टेंस को प्रारंभ करता है। |
| [Bitmap](bitmap/#constructor_2)(int, int, PixelFormat) | निर्दिष्ट आकार और फ़ॉर्मेट के साथ `Bitmap` वर्ग की नई इंस्टेंस को प्रारंभ करता है। |
| [Bitmap](bitmap/#constructor_1)(int, int, int, PixelFormat, int[]) | निर्दिष्ट आकार और पिक्सेल डेटा के साथ `Bitmap` वर्ग की नई इंस्टेंस को प्रारंभ करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [Flags](../../system.drawing/image/flags/) { get; } | इस Image के लिए बिटवाइज़ संयोजन का प्रतिनिधित्व करने वाले पूर्णांक को प्राप्त करता है [`ImageFlags`](../../system.drawing.imaging/imageflags/)। |
| override [FrameDimensionsList](../../system.drawing/bitmap/framedimensionslist/) { get; } | इस Image के भीतर फ्रेमों के आयामों का प्रतिनिधित्व करने वाले GUIDs की एक सरणी प्राप्त करता है। |
| override [Height](../../system.drawing/bitmap/height/) { get; } | इस `Bitmap` की ऊँचाई, पिक्सेल में, प्राप्त करता है। |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | इस Image का क्षैतिज रिज़ॉल्यूशन, पिक्सेल प्रति इंच में, प्राप्त करता है। |
| override [Palette](../../system.drawing/bitmap/palette/) { get; set; } | इस Image के लिए उपयोग की जाने वाली रंग पैलेट को प्राप्त करता है या सेट करता है। |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | इस छवि की चौड़ाई और ऊँचाई प्राप्त करता है। |
| override [PixelFormat](../../system.drawing/bitmap/pixelformat/) { get; } | इस Image के लिए पिक्सेल फ़ॉर्मेट प्राप्त करता है। |
| override [PropertyIdList](../../system.drawing/bitmap/propertyidlist/) { get; } | इस Image में संग्रहीत प्रॉपर्टी आइटम्स के IDs प्राप्त करता है। |
| override [PropertyItems](../../system.drawing/bitmap/propertyitems/) { get; } | इस Image में संग्रहीत सभी प्रॉपर्टी आइटम्स (मेटाडेटा के टुकड़े) प्राप्त करता है। |
| override [RawFormat](../../system.drawing/bitmap/rawformat/) { get; } | इस Image का फ़ाइल फ़ॉर्मेट प्राप्त करता है। |
| [Size](../../system.drawing/image/size/) { get; } | इस छवि की चौड़ाई और ऊँचाई, पिक्सेल में, प्राप्त करता है। |
| [Tag](../../system.drawing/image/tag/) { get; set; } | छवि के बारे में अतिरिक्त डेटा प्रदान करने वाले ऑब्जेक्ट को प्राप्त करता है या सेट करता है। |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | इस Image का ऊर्ध्वाधर रिज़ॉल्यूशन, पिक्सेल प्रति इंच में, प्राप्त करता है। |
| override [Width](../../system.drawing/bitmap/width/) { get; } | इस `Bitmap` की चौड़ाई, पिक्सेल में, प्राप्त करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [Clone](../../system.drawing/image/clone/)() | इस Image की एक सटीक प्रति बनाता है। |
| [Clone](../../system.drawing/bitmap/clone/#clone)(Rectangle, PixelFormat) | Rectangle संरचना द्वारा परिभाषित और निर्दिष्ट PixelFormat enumeration के साथ इस `Bitmap` के भाग की एक प्रति बनाता है। |
| [Clone](../../system.drawing/bitmap/clone/#clone_1)(RectangleF, PixelFormat) | निर्दिष्ट PixelFormat enumeration के साथ इस `Bitmap` के भाग की एक प्रति बनाता है। |
| virtual [Dispose](../../system.drawing/image/dispose/)() | इस Image द्वारा उपयोग किए गए सभी संसाधनों को रिलीज़ करता है। |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | निर्दिष्ट इकाई में छवि की सीमाएँ प्राप्त करता है। |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | निर्दिष्ट आयाम के फ्रेमों की संख्या लौटाता है। |
| [GetPixel](../../system.drawing/bitmap/getpixel/)(int, int) | इस `Bitmap` में निर्दिष्ट पिक्सेल का रंग प्राप्त करता है। |
| override [GetPropertyItem](../../system.drawing/bitmap/getpropertyitem/)(int) | इस Image से निर्दिष्ट प्रॉपर्टी आइटम प्राप्त करता है। |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | इस Image के लिए एक थंबनेल लौटाता है। |
| [LockBits](../../system.drawing/bitmap/lockbits/)(Rectangle, ImageLockMode, PixelFormat) | `Bitmap` को सिस्टम मेमोरी में लॉक करता है। |
| [MakeTransparent](../../system.drawing/bitmap/maketransparent/#maketransparent)() | इस `Bitmap` के लिए निर्दिष्ट रंग को पारदर्शी बनाता है। |
| [MakeTransparent](../../system.drawing/bitmap/maketransparent/#maketransparent_1)(Color) | इस `Bitmap` के लिए निर्दिष्ट रंग को पारदर्शी बनाता है। |
| [ReadArgb32Pixels](../../system.drawing/bitmap/readargb32pixels/)(int[]) | दिए गए एरे में ARGB32 फ़ॉर्मेट में bitmap पिक्सेल पढ़ता है। |
| override [RemovePropertyItem](../../system.drawing/bitmap/removepropertyitem/)(int) | इस Image से निर्दिष्ट प्रॉपर्टी आइटम को हटाता है। |
| override [RotateFlip](../../system.drawing/bitmap/rotateflip/)(RotateFlipType) | यह विधि Image को घुमाती, पलटती, या घुमाती और पलटती है। |
| [Save](../../system.drawing/image/save/)(string) | इस Image को निर्दिष्ट फ़ाइल या स्ट्रीम में सहेजता है। |
| [Save](../../system.drawing/image/save/)(Stream, ImageFormat) | इस image को निर्दिष्ट फ़ॉर्मेट में निर्दिष्ट स्ट्रीम में सहेजता है। |
| [Save](../../system.drawing/image/save/)(string, ImageFormat) | इस Image को निर्दिष्ट फ़ॉर्मेट में निर्दिष्ट फ़ाइल में सहेजता है। |
| [Save](../../system.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | इस image को निर्दिष्ट स्ट्रीम में, निर्दिष्ट एन्कोडर और image एन्कोडर पैरामीटरों के साथ सहेजता है। |
| [Save](../../system.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | इस Image को निर्दिष्ट फ़ाइल में, निर्दिष्ट एन्कोडर और image-encoder पैरामीटरों के साथ सहेजता है। |
| [SaveAdd](../../system.drawing/image/saveadd/)(EncoderParameters) | पहले किए गए Image.Save(...) मेथड कॉल में निर्दिष्ट फ़ाइल या स्ट्रीम में एक फ्रेम जोड़ता है। इस विधि का उपयोग कई-फ़्रेम वाली image से चयनित फ्रेम को दूसरी कई-फ़्रेम वाली image में सहेजने के लिए करें। |
| [SaveAdd](../../system.drawing/image/saveadd/)(Image, EncoderParameters) | पहले किए गए Image.Save(...) मेथड कॉल में निर्दिष्ट फ़ाइल या स्ट्रीम में एक फ्रेम जोड़ता है। |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | आयाम और सूचकांक द्वारा निर्दिष्ट फ्रेम का चयन करता है। |
| [SetPixel](../../system.drawing/bitmap/setpixel/)(int, int, Color) | इस `Bitmap` में निर्दिष्ट पिक्सेल का रंग सेट करता है। |
| override [SetPropertyItem](../../system.drawing/bitmap/setpropertyitem/)(PropertyItem) | इस Image में एक प्रॉपर्टी आइटम (मेटाडेटा का टुकड़ा) संग्रहीत करता है। |
| [SetResolution](../../system.drawing/bitmap/setresolution/)(float, float) | इस `Bitmap` के लिए रिज़ॉल्यूशन सेट करता है। |
| [UnlockBits](../../system.drawing/bitmap/unlockbits/)(BitmapData) | इस `Bitmap` को सिस्टम मेमोरी से अनलॉक करता है। |
| [WriteArgb32Pixels](../../system.drawing/bitmap/writeargb32pixels/)(int[]) | bitmap में पिक्सेल लिखता है। |

### संबंधित देखें

* class [Image](../image/)
* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


