---
title: "क्लास ImageAttributes"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "System.Drawing.Imaging.ImageAttributes क्लास। रेंडरिंग के दौरान बिटमैप और मेटाफाइल रंगों को कैसे संशोधित किया जाता है, इस बारे में जानकारी रखती है।"
type: docs
weight: 730
url: /hi/net/system.drawing.imaging/imageattributes/
---
## ImageAttributes class

रेंडरिंग के दौरान बिटमैप और मेटाफाइल रंगों को कैसे संशोधित किया जाता है, इस बारे में जानकारी सम्मिलित करता है।

```csharp
public sealed class ImageAttributes : ICloneable, IDisposable
```

## निर्माता

| नाम | विवरण |
| --- | --- |
| [ImageAttributes](imageattributes/)() | डिफ़ॉल्ट कंस्ट्रक्टर। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [ClearBrushRemapTable](../../system.drawing.imaging/imageattributes/clearbrushremaptable/)() | इस ImageAttributes ऑब्जेक्ट की ब्रश कलर-रीमैप टेबल को साफ़ करता है। |
| [ClearColorKey](../../system.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey)() | डिफ़ॉल्ट श्रेणी के लिए कलर की (पारदर्शिता सीमा) को साफ़ करता है। |
| [ClearColorKey](../../system.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey_1)(ColorAdjustType) | निर्दिष्ट श्रेणी के लिए कलर की (पारदर्शिता सीमा) को साफ़ करता है। |
| [ClearColorMatrix](../../system.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix)() | डिफ़ॉल्ट श्रेणी के लिए रंग-संतुलन मैट्रिक्स को साफ़ करता है। |
| [ClearColorMatrix](../../system.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix_1)(ColorAdjustType) | निर्दिष्ट श्रेणी के लिए रंग-संतुलन मैट्रिक्स को साफ़ करता है। |
| [ClearGamma](../../system.drawing.imaging/imageattributes/cleargamma/#cleargamma)() | डिफ़ॉल्ट श्रेणी के लिए गामा सुधार को अक्षम करता है। |
| [ClearGamma](../../system.drawing.imaging/imageattributes/cleargamma/#cleargamma_1)(ColorAdjustType) | निर्दिष्ट श्रेणी के लिए गामा सुधार को अक्षम करता है। |
| [ClearNoOp](../../system.drawing.imaging/imageattributes/clearnoop/#clearnoop)() | डिफ़ॉल्ट श्रेणी के लिए NoOp सेटिंग को साफ़ करता है। |
| [ClearNoOp](../../system.drawing.imaging/imageattributes/clearnoop/#clearnoop_1)(ColorAdjustType) | निर्दिष्ट श्रेणी के लिए NoOp सेटिंग को साफ़ करता है। |
| [ClearOutputChannel](../../system.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel)() | डिफ़ॉल्ट श्रेणी के लिए CMYK (सियान-मैजेंटा-पीला-काला) आउटपुट चैनल सेटिंग को साफ़ करता है। |
| [ClearOutputChannel](../../system.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel_1)(ColorAdjustType) | निर्दिष्ट श्रेणी के लिए (सियान-मैजेंटा-पीला-काला) आउटपुट चैनल सेटिंग को साफ़ करता है। |
| [ClearOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile)() | डिफ़ॉल्ट श्रेणी के लिए आउटपुट चैनल कलर प्रोफ़ाइल सेटिंग को साफ़ करता है। |
| [ClearOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile_1)(ColorAdjustType) | निर्दिष्ट श्रेणी के लिए आउटपुट चैनल कलर प्रोफ़ाइल सेटिंग को साफ़ करता है। |
| [ClearRemapTable](../../system.drawing.imaging/imageattributes/clearremaptable/#clearremaptable)() | डिफ़ॉल्ट श्रेणी के लिए कलर‑रीमैप तालिका को साफ़ करता है। |
| [ClearRemapTable](../../system.drawing.imaging/imageattributes/clearremaptable/#clearremaptable_1)(ColorAdjustType) | निर्दिष्ट श्रेणी के लिए कलर‑रीमैप तालिका को साफ़ करता है। |
| [ClearThreshold](../../system.drawing.imaging/imageattributes/clearthreshold/#clearthreshold)() | डिफ़ॉल्ट श्रेणी के लिए थ्रेशहोल्ड मान को साफ़ करता है। |
| [ClearThreshold](../../system.drawing.imaging/imageattributes/clearthreshold/#clearthreshold_1)(ColorAdjustType) | निर्दिष्ट श्रेणी के लिए थ्रेशहोल्ड मान को साफ़ करता है। |
| [Clone](../../system.drawing.imaging/imageattributes/clone/)() | इस ImageAttributes ऑब्जेक्ट की एक सटीक कॉपी बनाता है। |
| [Dispose](../../system.drawing.imaging/imageattributes/dispose/)() | इस ImageAttributes ऑब्जेक्ट द्वारा उपयोग किए गए सभी संसाधनों को रिलीज़ करता है। |
| [GetAdjustedPalette](../../system.drawing.imaging/imageattributes/getadjustedpalette/)(ColorPalette, ColorAdjustType) | निर्दिष्ट श्रेणी की समायोजन सेटिंग्स के अनुसार पैलेट में रंगों को समायोजित करता है। |
| [SetBrushRemapTable](../../system.drawing.imaging/imageattributes/setbrushremaptable/)(ColorMap[]) | ब्रश श्रेणी के लिए कलर‑रीमैप तालिका सेट करता है। |
| [SetColorKey](../../system.drawing.imaging/imageattributes/setcolorkey/#setcolorkey)(Color, Color) | डिफ़ॉल्ट श्रेणी के लिए कलर की को सेट करता है। |
| [SetColorKey](../../system.drawing.imaging/imageattributes/setcolorkey/#setcolorkey_1)(Color, Color, ColorAdjustType) | निर्दिष्ट श्रेणी के लिए कलर की (पारदर्शिता सीमा) को सेट करता है। |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices)(ColorMatrix, ColorMatrix) | डिफ़ॉल्ट श्रेणी के लिए रंग-संतुलन मैट्रिक्स और ग्रेस्केल-संतुलन मैट्रिक्स को सेट करता है। |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_1)(ColorMatrix, ColorMatrix, ColorMatrixFlag) | डिफ़ॉल्ट श्रेणी के लिए रंग-संतुलन मैट्रिक्स और ग्रेस्केल-संतुलन मैट्रिक्स को सेट करता है। |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_2)(ColorMatrix, ColorMatrix, ColorMatrixFlag, ColorAdjustType) | निर्दिष्ट श्रेणी के लिए रंग-संतुलन मैट्रिक्स और ग्रेस्केल-संतुलन मैट्रिक्स को सेट करता है। |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix)(ColorMatrix) | डिफ़ॉल्ट श्रेणी के लिए रंग-संशोधन मैट्रिक्स सेट करता है। |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_1)(ColorMatrix, ColorMatrixFlag) | डिफ़ॉल्ट श्रेणी के लिए रंग-संशोधन मैट्रिक्स सेट करता है। |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_2)(ColorMatrix, ColorMatrixFlag, ColorAdjustType) | निर्दिष्ट श्रेणी के लिए रंग-संशोधन मैट्रिक्स सेट करता है। |
| [SetGamma](../../system.drawing.imaging/imageattributes/setgamma/#setgamma)(float) | डिफ़ॉल्ट श्रेणी के लिए गामा मान को सेट करता है। |
| [SetGamma](../../system.drawing.imaging/imageattributes/setgamma/#setgamma_1)(float, ColorAdjustType) | निर्दिष्ट श्रेणी के लिए गामा मान को सेट करता है। |
| [SetNoOp](../../system.drawing.imaging/imageattributes/setnoop/#setnoop)() | डिफ़ॉल्ट श्रेणी के लिए रंग समायोजन को बंद करता है। आप [`ClearNoOp`](./clearnoop/) मेथड को कॉल करके उस रंग-समायोजन सेटिंग को पुनर्स्थापित कर सकते हैं जो [`SetNoOp`](./setnoop/) मेथड को कॉल करने से पहले लागू थी। |
| [SetNoOp](../../system.drawing.imaging/imageattributes/setnoop/#setnoop_1)(ColorAdjustType) | निर्दिष्ट श्रेणी के लिए रंग समायोजन को बंद करता है। आप [`ClearNoOp`](./clearnoop/) मेथड को कॉल करके उस रंग-समायोजन सेटिंग को पुनर्स्थापित कर सकते हैं जो [`SetNoOp`](./setnoop/) मेथड को कॉल करने से पहले लागू थी। |
| [SetOutputChannel](../../system.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel)(ColorChannelFlag) | डिफ़ॉल्ट श्रेणी के लिए CMYK (सियान-मैजेंटा-पीला-काला) आउटपुट चैनल को सेट करता है। |
| [SetOutputChannel](../../system.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel_1)(ColorChannelFlag, ColorAdjustType) | निर्दिष्ट श्रेणी के लिए CMYK (सियान-मैजेंटा-पीला-काला) आउटपुट चैनल को सेट करता है। |
| [SetOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile)(string) | डिफ़ॉल्ट श्रेणी के लिए आउटपुट चैनल कलर-प्रोफ़ाइल फ़ाइल को सेट करता है। |
| [SetOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile_1)(string, ColorAdjustType) | निर्दिष्ट श्रेणी के लिए आउटपुट चैनल कलर‑प्रोफ़ाइल फ़ाइल सेट करता है। |
| [SetRemapTable](../../system.drawing.imaging/imageattributes/setremaptable/#setremaptable)(ColorMap[]) | डिफ़ॉल्ट श्रेणी के लिए कलर‑रीमैप तालिका सेट करता है। |
| [SetRemapTable](../../system.drawing.imaging/imageattributes/setremaptable/#setremaptable_1)(ColorMap[], ColorAdjustType) | निर्दिष्ट श्रेणी के लिए कलर‑रीमैप तालिका सेट करता है। |
| [SetThreshold](../../system.drawing.imaging/imageattributes/setthreshold/#setthreshold)(float) | डिफ़ॉल्ट श्रेणी के लिए थ्रेशहोल्ड (पारदर्शिता सीमा) को सेट करता है। |
| [SetThreshold](../../system.drawing.imaging/imageattributes/setthreshold/#setthreshold_1)(float, ColorAdjustType) | निर्दिष्ट श्रेणी के लिए थ्रेशहोल्ड (पारदर्शिता सीमा) को सेट करता है। |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode)(WrapMode) | रैप मोड सेट करता है जिसका उपयोग यह तय करने के लिए किया जाता है कि टेक्सचर को किसी आकार के ऊपर या आकार की सीमाओं पर कैसे टाइल किया जाए। जब टेक्सचर आकार से छोटा हो तो उसे भरने के लिए आकार के ऊपर टाइल किया जाता है। |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_1)(WrapMode, Color) | रैप मोड और रंग सेट करता है जिसका उपयोग यह तय करने के लिए किया जाता है कि टेक्सचर को आकार के ऊपर या आकार की सीमाओं पर कैसे टाइल किया जाए। जब टेक्सचर आकार से छोटा हो तो इसे भरने के लिए आकार के ऊपर टाइल किया जाता है। |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_2)(WrapMode, Color, bool) | रैप मोड और रंग सेट करता है जिसका उपयोग यह तय करने के लिए किया जाता है कि टेक्सचर को आकार के ऊपर या आकार की सीमाओं पर कैसे टाइल किया जाए। जब टेक्सचर आकार से छोटा हो तो इसे भरने के लिए आकार के ऊपर टाइल किया जाता है। |

### संबंधित देखें

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


