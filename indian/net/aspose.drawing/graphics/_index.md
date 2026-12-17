---
title: "क्लास Graphics"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Aspose.Drawing.Graphics क्लास। ड्रॉइंग सतह को संलग्न करता है।"
type: docs
weight: 500
url: /hi/net/aspose.drawing/graphics/
---
## Graphics class

ड्राइंग सतह को संलग्न करता है।

```csharp
public class Graphics : IDisposable
```

## गुण

| नाम | विवरण |
| --- | --- |
| [Clip](../../aspose.drawing/graphics/clip/) { get; set; } | एक Region प्राप्त करता है या सेट करता है जो इस Graphics के ड्राइंग क्षेत्र को सीमित करता है। |
| [ClipBounds](../../aspose.drawing/graphics/clipbounds/) { get; } | एक [`RectangleF`](../rectanglef/) संरचना प्राप्त करता है जो इस `Graphics` के क्लिपिंग क्षेत्र को सीमित करती है। |
| [CompositingMode](../../aspose.drawing/graphics/compositingmode/) { get; set; } | एक मान प्राप्त करता है या सेट करता है जो यह निर्दिष्ट करता है कि संयुक्त छवियों को इस Graphics पर कैसे खींचा जाता है। |
| [CompositingQuality](../../aspose.drawing/graphics/compositingquality/) { get; set; } | इस Graphics पर खींची गई संयुक्त छवियों की रेंडरिंग गुणवत्ता प्राप्त करता है या सेट करता है। |
| [DpiX](../../aspose.drawing/graphics/dpix/) { get; } | इस Graphics का क्षैतिज रिज़ॉल्यूशन प्राप्त करता है। |
| [DpiY](../../aspose.drawing/graphics/dpiy/) { get; } | इस Graphics का लंबवत रिज़ॉल्यूशन प्राप्त करता है। |
| [InterpolationMode](../../aspose.drawing/graphics/interpolationmode/) { get; set; } | इस Graphics से संबंधित इंटरपोलेशन मोड प्राप्त करता है या सेट करता है। |
| [IsClipEmpty](../../aspose.drawing/graphics/isclipempty/) { get; } | एक मान प्राप्त करता है जो यह दर्शाता है कि इस Graphics का क्लिपिंग क्षेत्र खाली है या नहीं। |
| [IsVisibleClipEmpty](../../aspose.drawing/graphics/isvisibleclipempty/) { get; } | एक मान प्राप्त करता है जो यह दर्शाता है कि इस Graphics का दृश्यमान क्लिपिंग क्षेत्र खाली है या नहीं। |
| [PageScale](../../aspose.drawing/graphics/pagescale/) { get; set; } | इस Graphics के लिए विश्व इकाइयों और पृष्ठ इकाइयों के बीच स्केलिंग प्राप्त करता है या सेट करता है। |
| [PageUnit](../../aspose.drawing/graphics/pageunit/) { get; set; } | इस Graphics में पृष्ठ निर्देशांक के लिए उपयोग की जाने वाली माप इकाई प्राप्त करता है या सेट करता है। |
| [PixelOffsetMode](../../aspose.drawing/graphics/pixeloffsetmode/) { get; set; } | इस Graphics की रेंडरिंग के दौरान पिक्सेल कैसे ऑफ़सेट होते हैं, यह निर्दिष्ट करने वाला मान प्राप्त करता है या सेट करता है। |
| [RenderingOrigin](../../aspose.drawing/graphics/renderingorigin/) { get; set; } | डिथरिंग और हैच ब्रश के लिए इस Graphics का रेंडरिंग मूल बिंदु प्राप्त करता है या सेट करता है। |
| [SmoothingMode](../../aspose.drawing/graphics/smoothingmode/) { get; set; } | इस Graphics के लिए रेंडरिंग गुणवत्ता प्राप्त करता है या सेट करता है। |
| [TextContrast](../../aspose.drawing/graphics/textcontrast/) { get; set; } | पाठ रेंडरिंग के लिए गामा सुधार मान प्राप्त करता है या सेट करता है। |
| [TextRenderingHint](../../aspose.drawing/graphics/textrenderinghint/) { get; set; } | इस Graphics से जुड़े पाठ के लिए रेंडरिंग मोड प्राप्त करता है या सेट करता है। |
| [Transform](../../aspose.drawing/graphics/transform/) { get; set; } | इस Graphics के लिए ज्यामितीय विश्व परिवर्तन की एक प्रति प्राप्त करता है या सेट करता है। |
| [VisibleClipBounds](../../aspose.drawing/graphics/visibleclipbounds/) { get; } | इस ग्राफ़िक्स के दृश्यमान क्लिपिंग क्षेत्र का बाउंडिंग आयत प्राप्त करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| static [FromHwnd](../../aspose.drawing/graphics/fromhwnd/)(IntPtr) | निर्दिष्ट हैंडल से एक विंडो के लिए नया ग्राफ़िक्स बनाता है। |
| static [FromImage](../../aspose.drawing/graphics/fromimage/)(Image) | निर्दिष्ट इमेज से नया ग्राफ़िक्स बनाता है। |
| [AddMetafileComment](../../aspose.drawing/graphics/addmetafilecomment/)(byte[]) | वर्तमान मेटाफाइल में एक टिप्पणी जोड़ता है। |
| [BeginContainer](../../aspose.drawing/graphics/begincontainer/#begincontainer)() | इस ग्राफ़िक्स की वर्तमान स्थिति के साथ एक ग्राफ़िक्स कंटेनर सहेजता है और एक नया ग्राफ़िक्स कंटेनर खोलता और उपयोग करता है। |
| [BeginContainer](../../aspose.drawing/graphics/begincontainer/#begincontainer_1)(Rectangle, Rectangle, GraphicsUnit) | इस ग्राफ़िक्स की वर्तमान स्थिति के साथ एक ग्राफ़िक्स कंटेनर सहेजता है और निर्दिष्ट स्केल ट्रांसफ़ॉर्मेशन के साथ नया ग्राफ़िक्स कंटेनर खोलता और उपयोग करता है। |
| [BeginContainer](../../aspose.drawing/graphics/begincontainer/#begincontainer_2)(RectangleF, RectangleF, GraphicsUnit) | इस ग्राफ़िक्स की वर्तमान स्थिति के साथ एक ग्राफ़िक्स कंटेनर सहेजता है और निर्दिष्ट स्केल ट्रांसफ़ॉर्मेशन के साथ नया ग्राफ़िक्स कंटेनर खोलता और उपयोग करता है। |
| [Clear](../../aspose.drawing/graphics/clear/)(Color) | पूरे ड्रॉइंग सतह को साफ़ करता है और इसे निर्दिष्ट पृष्ठभूमि रंग से भरता है। |
| [CopyFromScreen](../../aspose.drawing/graphics/copyfromscreen/#copyfromscreen)(Point, Point, Size) | स्क्रीन से ग्राफ़िक्स की ड्रॉइंग सतह तक पिक्सेल के आयत के अनुरूप रंग डेटा का बिट-ब्लॉक ट्रांसफ़र करता है। |
| [CopyFromScreen](../../aspose.drawing/graphics/copyfromscreen/#copyfromscreen_1)(Point, Point, Size, CopyPixelOperation) | स्क्रीन से ग्राफ़िक्स की ड्रॉइंग सतह तक पिक्सेल के आयत के अनुरूप रंग डेटा का बिट-ब्लॉक ट्रांसफ़र करता है। |
| [CopyFromScreen](../../aspose.drawing/graphics/copyfromscreen/#copyfromscreen_2)(int, int, int, int, Size, CopyPixelOperation) | स्क्रीन से ग्राफ़िक्स की ड्रॉइंग सतह तक पिक्सेल के आयत के अनुरूप रंग डेटा का बिट-ब्लॉक ट्रांसफ़र करता है। |
| [Dispose](../../aspose.drawing/graphics/dispose/)() | इस ग्राफ़िक्स द्वारा उपयोग किए गए सभी संसाधनों को मुक्त करता है। |
| [DrawArc](../../aspose.drawing/graphics/drawarc/#drawarc)(Pen, RectangleF, float, float) | RectangleF संरचना द्वारा निर्दिष्ट अंडाकार के एक भाग को दर्शाने वाला आर्क बनाता है। |
| [DrawArc](../../aspose.drawing/graphics/drawarc/#drawarc_1)(Pen, float, float, float, float, float, float) | निर्दिष्ट निर्देशांक जोड़े, चौड़ाई और ऊँचाई द्वारा अंडाकार के एक भाग को दर्शाने वाला आर्क बनाता है। |
| [DrawBezier](../../aspose.drawing/graphics/drawbezier/#drawbezier)(Pen, PointF, PointF, PointF, PointF) | चार PointF संरचनाओं द्वारा परिभाषित एक बेज़ियर स्प्लाइन बनाता है। |
| [DrawBezier](../../aspose.drawing/graphics/drawbezier/#drawbezier_1)(Pen, float, float, float, float, float, float, float, float) | बिंदुओं का प्रतिनिधित्व करने वाले चार क्रमबद्ध निर्देशांक जोड़े द्वारा परिभाषित बेज़ियर स्प्लाइन बनाता है। |
| [DrawBeziers](../../aspose.drawing/graphics/drawbeziers/#drawbeziers)(Pen, PointF[]) | Point संरचनाओं की एक एरे से बेज़ियर स्प्लाइनों की श्रृंखला बनाता है। |
| [DrawBeziers](../../aspose.drawing/graphics/drawbeziers/#drawbeziers_1)(Pen, Point[]) | PointF संरचनाओं की एक एरे से बेज़ियर स्प्लाइनों की श्रृंखला बनाता है। |
| [DrawClosedCurve](../../aspose.drawing/graphics/drawclosedcurve/#drawclosedcurve)(Pen, PointF[]) | PointF संरचनाओं की एक एरे द्वारा परिभाषित बंद कार्डिनल स्प्लाइन बनाता है। |
| [DrawClosedCurve](../../aspose.drawing/graphics/drawclosedcurve/#drawclosedcurve_2)(Pen, Point[]) | Point संरचनाओं की एक एरे द्वारा परिभाषित बंद कार्डिनल स्प्लाइन बनाता है। |
| [DrawClosedCurve](../../aspose.drawing/graphics/drawclosedcurve/#drawclosedcurve_1)(Pen, PointF[], float, FillMode) | निर्दिष्ट तनाव का उपयोग करके PointF संरचनाओं की एक एरे द्वारा परिभाषित बंद कार्डिनल स्प्लाइन बनाता है। |
| [DrawClosedCurve](../../aspose.drawing/graphics/drawclosedcurve/#drawclosedcurve_3)(Pen, Point[], float, FillMode) | निर्दिष्ट तनाव का उपयोग करके Point संरचनाओं की एक एरे द्वारा परिभाषित बंद कार्डिनल स्प्लाइन बनाता है। |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve)(Pen, PointF[]) | निर्दिष्ट PointF संरचनाओं की एरे के माध्यम से कार्डिनल स्प्लाइन बनाता है। |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_4)(Pen, Point[]) | निर्दिष्ट Point संरचनाओं की एरे के माध्यम से कार्डिनल स्प्लाइन बनाता है। |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_3)(Pen, PointF[], float) | निर्दिष्ट तनाव का उपयोग करके निर्दिष्ट PointF संरचनाओं की एरे के माध्यम से कार्डिनल स्प्लाइन बनाता है। |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_6)(Pen, Point[], float) | निर्दिष्ट तनाव का उपयोग करके निर्दिष्ट Point संरचनाओं की एरे के माध्यम से कार्डिनल स्प्लाइन बनाता है। |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_1)(Pen, PointF[], int, int) | निर्दिष्ट तनाव का उपयोग करके निर्दिष्ट PointF संरचनाओं की एरे के माध्यम से कार्डिनल स्प्लाइन बनाता है। ड्रॉइंग एरे की शुरुआत से ऑफ़सेट होकर शुरू होती है। |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_2)(Pen, PointF[], int, int, float) | निर्दिष्ट तनाव का उपयोग करके निर्दिष्ट PointF संरचनाओं की एरे के माध्यम से कार्डिनल स्प्लाइन बनाता है। ड्रॉइंग एरे की शुरुआत से ऑफ़सेट होकर शुरू होती है। |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_5)(Pen, Point[], int, int, float) | निर्दिष्ट टेंशन का उपयोग करके Point संरचनाओं की निर्दिष्ट सरणी के माध्यम से एक कार्डिनल स्प्लाइन बनाता है। चित्रण सरणी की शुरुआत से ऑफ़सेट होकर शुरू होता है। |
| [DrawEllipse](../../aspose.drawing/graphics/drawellipse/#drawellipse)(Pen, RectangleF) | एक बाउंडिंग RectangleF द्वारा परिभाषित दीर्घवृत्त बनाता है। |
| [DrawEllipse](../../aspose.drawing/graphics/drawellipse/#drawellipse_1)(Pen, float, float, float, float) | निर्देशांक जोड़े, ऊँचाई और चौड़ाई द्वारा निर्दिष्ट बाउंडिंग आयत द्वारा परिभाषित दीर्घवृत्त बनाता है। |
| [DrawIcon](../../aspose.drawing/graphics/drawicon/#drawicon)(Icon, Rectangle) | निर्दिष्ट Icon द्वारा प्रतिनिधित्व किए गए चित्र को Rectangle संरचना द्वारा निर्दिष्ट क्षेत्र के भीतर बनाता है। |
| [DrawIcon](../../aspose.drawing/graphics/drawicon/#drawicon_1)(Icon, int, int) | निर्दिष्ट Icon द्वारा प्रतिनिधित्व किए गए चित्र को निर्दिष्ट निर्देशांक पर बनाता है। |
| [DrawIconUnstretched](../../aspose.drawing/graphics/drawiconunstretched/)(Icon, Rectangle) | निर्दिष्ट Icon द्वारा प्रतिनिधित्व किए गए चित्र को स्केल किए बिना बनाता है। |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage)(Image, Point) | निर्दिष्ट Image को उसकी मूल भौतिक आकार का उपयोग करके, निर्दिष्ट स्थान पर बनाता है। |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_1)(Image, PointF) | निर्दिष्ट Image को उसकी मूल भौतिक आकार का उपयोग करके, निर्दिष्ट स्थान पर बनाता है। |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_2)(Image, PointF[]) | निर्दिष्ट Image को निर्दिष्ट स्थान पर, तथा निर्दिष्ट आकार और माप में बनाता है। |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_5)(Image, Point[]) | निर्दिष्ट Е:Image को निर्दिष्ट स्थान पर, तथा निर्दिष्ट आकार और माप में बनाता है। |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_8)(Image, Rectangle) | निर्दिष्ट Image को निर्दिष्ट स्थान पर, तथा निर्दिष्ट माप में बनाता है। |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_14)(Image, RectangleF) | निर्दिष्ट Image को निर्दिष्ट स्थान पर, तथा निर्दिष्ट माप में बनाता है। |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_19)(Image, float, float) | निर्दिष्ट Image को उसकी मूल भौतिक आकार का उपयोग करके, निर्दिष्ट स्थान पर बनाता है। |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_16)(Image, int, int) | निर्दिष्ट चित्र को उसकी मूल भौतिक आकार का उपयोग करके, निर्देशांक जोड़े द्वारा निर्दिष्ट स्थान पर बनाता है। |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_3)(Image, PointF[], RectangleF, GraphicsUnit) | निर्दिष्ट Image के निर्दिष्ट भाग को निर्दिष्ट स्थान पर, तथा निर्दिष्ट माप में बनाता है। |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_6)(Image, Point[], Rectangle, GraphicsUnit) | निर्दिष्ट Image के निर्दिष्ट भाग को निर्दिष्ट स्थान पर, तथा निर्दिष्ट माप में बनाता है। |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_9)(Image, Rectangle, Rectangle, GraphicsUnit) | निर्दिष्ट Image के निर्दिष्ट भाग को निर्दिष्ट स्थान पर, तथा निर्दिष्ट माप में बनाता है। |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_15)(Image, RectangleF, RectangleF, GraphicsUnit) | निर्दिष्ट Image के निर्दिष्ट भाग को निर्दिष्ट स्थान पर, तथा निर्दिष्ट माप में बनाता है। |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_21)(Image, float, float, float, float) | निर्दिष्ट Image को उसकी मूल भौतिक आकार का उपयोग करके, निर्दिष्ट स्थान पर तथा निर्दिष्ट माप में बनाता है। |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_20)(Image, float, float, RectangleF, GraphicsUnit) | एक चित्र के भाग को निर्दिष्ट स्थान पर बनाता है। |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_18)(Image, int, int, int, int) | निर्दिष्ट Image को निर्दिष्ट स्थान पर, तथा निर्दिष्ट माप में बनाता है। |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_17)(Image, int, int, Rectangle, GraphicsUnit) | एक चित्र के भाग को निर्दिष्ट स्थान पर बनाता है। |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_4)(Image, PointF[], RectangleF, GraphicsUnit, ImageAttributes) | निर्दिष्ट Image के निर्दिष्ट भाग को निर्दिष्ट स्थान पर, तथा निर्दिष्ट माप में बनाता है। |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_7)(Image, Point[], Rectangle, GraphicsUnit, ImageAttributes) | निर्दिष्ट Image के निर्दिष्ट भाग को निर्दिष्ट स्थान पर, तथा निर्दिष्ट माप में बनाता है। |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_12)(Image, Rectangle, float, float, float, float, GraphicsUnit) | निर्दिष्ट Image के निर्दिष्ट भाग को निर्दिष्ट स्थान पर, तथा निर्दिष्ट माप में बनाता है। |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_10)(Image, Rectangle, int, int, int, int, GraphicsUnit) | निर्दिष्ट Image के निर्दिष्ट भाग को निर्दिष्ट स्थान पर, तथा निर्दिष्ट माप में बनाता है। |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_13)(Image, Rectangle, float, float, float, float, GraphicsUnit, ImageAttributes) | निर्दिष्ट Image के निर्दिष्ट भाग को निर्दिष्ट स्थान पर, तथा निर्दिष्ट माप में बनाता है। |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_11)(Image, Rectangle, int, int, int, int, GraphicsUnit, ImageAttributes) | निर्दिष्ट Image के निर्दिष्ट भाग को निर्दिष्ट स्थान पर, तथा निर्दिष्ट माप में बनाता है। |
| [DrawImageUnscaled](../../aspose.drawing/graphics/drawimageunscaled/#drawimageunscaled)(Image, Point) | निर्दिष्ट चित्र को उसकी मूल भौतिक आकार का उपयोग करके, निर्दिष्ट स्थान पर बनाता है। |
| [DrawImageUnscaled](../../aspose.drawing/graphics/drawimageunscaled/#drawimageunscaled_1)(Image, Rectangle) | निर्दिष्ट चित्र को उसकी मूल भौतिक आकार का उपयोग करके, निर्दिष्ट स्थान पर बनाता है। |
| [DrawImageUnscaled](../../aspose.drawing/graphics/drawimageunscaled/#drawimageunscaled_2)(Image, int, int) | निर्दिष्ट चित्र को उसकी मूल भौतिक आकार का उपयोग करके, निर्देशांक जोड़े द्वारा निर्दिष्ट स्थान पर बनाता है। |
| [DrawImageUnscaled](../../aspose.drawing/graphics/drawimageunscaled/#drawimageunscaled_3)(Image, int, int, int, int) | निर्दिष्ट चित्र को उसकी मूल भौतिक आकार का उपयोग करके, निर्देशांक जोड़े द्वारा निर्दिष्ट स्थान पर बनाता है। |
| [DrawImageUnscaledAndClipped](../../aspose.drawing/graphics/drawimageunscaledandclipped/)(Image, Rectangle) | निर्दिष्ट चित्र को स्केल किए बिना बनाता है और आवश्यक होने पर इसे निर्दिष्ट आयत में फिट करने के लिए क्लिप करता है। |
| [DrawLine](../../aspose.drawing/graphics/drawline/#drawline)(Pen, Point, Point) | दो Point संरचनाओं को जोड़ती हुई रेखा बनाता है। |
| [DrawLine](../../aspose.drawing/graphics/drawline/#drawline_1)(Pen, PointF, PointF) | दो PointF संरचनाओं को जोड़ती हुई रेखा बनाता है। |
| [DrawLine](../../aspose.drawing/graphics/drawline/#drawline_3)(Pen, float, float, float, float) | निर्देशांक जोड़ों द्वारा निर्दिष्ट दो बिंदुओं को जोड़ती हुई रेखा बनाता है। |
| [DrawLine](../../aspose.drawing/graphics/drawline/#drawline_2)(Pen, int, int, int, int) | निर्देशांक जोड़ों द्वारा निर्दिष्ट दो बिंदुओं को जोड़ती हुई रेखा बनाता है। |
| [DrawLines](../../aspose.drawing/graphics/drawlines/#drawlines)(Pen, PointF[]) | PointF संरचनाओं की एक सरणी को जोड़ने वाले रेखा खंडों की श्रृंखला बनाता है। |
| [DrawLines](../../aspose.drawing/graphics/drawlines/#drawlines_1)(Pen, Point[]) | Point संरचनाओं की एक सरणी को जोड़ने वाले रेखा खंडों की श्रृंखला बनाता है। |
| [DrawPath](../../aspose.drawing/graphics/drawpath/)(Pen, GraphicsPath) | एक GraphicsPath बनाता है। |
| [DrawPie](../../aspose.drawing/graphics/drawpie/#drawpie)(Pen, RectangleF, float, float) | RectangleF संरचना और दो रेडियल रेखाओं द्वारा निर्दिष्ट दीर्घवृत्त से परिभाषित पाई आकार बनाता है। |
| [DrawPie](../../aspose.drawing/graphics/drawpie/#drawpie_1)(Pen, float, float, float, float, float, float) | निर्देशांक जोड़े, चौड़ाई, ऊँचाई और दो रेडियल रेखाओं द्वारा निर्दिष्ट दीर्घवृत्त से परिभाषित पाई आकार बनाता है। |
| [DrawPolygon](../../aspose.drawing/graphics/drawpolygon/#drawpolygon)(Pen, PointF[]) | एक बहुभुज बनाता है जो PointF संरचनाओं की एक सरणी द्वारा परिभाषित होता है। |
| [DrawPolygon](../../aspose.drawing/graphics/drawpolygon/#drawpolygon_1)(Pen, Point[]) | एक बहुभुज बनाता है जो Point संरचनाओं की एक सरणी द्वारा परिभाषित होता है। |
| [DrawRectangle](../../aspose.drawing/graphics/drawrectangle/#drawrectangle)(Pen, Rectangle) | एक आयत बनाता है जो Rectangle संरचना द्वारा निर्दिष्ट होती है। |
| [DrawRectangle](../../aspose.drawing/graphics/drawrectangle/#drawrectangle_2)(Pen, float, float, float, float) | एक आयत बनाता है जो एक निर्देशांक जोड़े, चौड़ाई और ऊँचाई द्वारा निर्दिष्ट होती है। |
| [DrawRectangle](../../aspose.drawing/graphics/drawrectangle/#drawrectangle_1)(Pen, int, int, int, int) | एक आयत बनाता है जो एक निर्देशांक जोड़े, चौड़ाई और ऊँचाई द्वारा निर्दिष्ट होती है। |
| [DrawRectangles](../../aspose.drawing/graphics/drawrectangles/#drawrectangles)(Pen, RectangleF[]) | RectangleF संरचनाओं द्वारा निर्दिष्ट आयतों की एक श्रृंखला बनाता है। |
| [DrawRectangles](../../aspose.drawing/graphics/drawrectangles/#drawrectangles_1)(Pen, Rectangle[]) | Rectangle संरचनाओं द्वारा निर्दिष्ट आयतों की एक श्रृंखला बनाता है। |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring)(string, Font, Brush, PointF) | निर्दिष्ट ब्रश और फ़ॉन्ट ऑब्जेक्ट्स के साथ निर्दिष्ट स्थान पर निर्दिष्ट टेक्स्ट स्ट्रिंग को बनाता है। |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_2)(string, Font, Brush, RectangleF) | निर्दिष्ट StringFormat के फ़ॉर्मेटिंग एट्रिब्यूट्स का उपयोग करके निर्दिष्ट ब्रश और फ़ॉन्ट ऑब्जेक्ट्स के साथ निर्दिष्ट आयत में निर्दिष्ट टेक्स्ट स्ट्रिंग को बनाता है। |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_4)(string, Font, Brush, float, float) | निर्दिष्ट ब्रश और फ़ॉन्ट ऑब्जेक्ट्स के साथ निर्दिष्ट स्थान पर निर्दिष्ट टेक्स्ट स्ट्रिंग को बनाता है। |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_1)(string, Font, Brush, PointF, StringFormat) | निर्दिष्ट StringFormat के फ़ॉर्मेटिंग एट्रिब्यूट्स का उपयोग करके निर्दिष्ट ब्रश और फ़ॉन्ट ऑब्जेक्ट्स के साथ निर्दिष्ट स्थान पर निर्दिष्ट टेक्स्ट स्ट्रिंग को बनाता है। |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_3)(string, Font, Brush, RectangleF, StringFormat) | निर्दिष्ट StringFormat के फ़ॉर्मेटिंग एट्रिब्यूट्स का उपयोग करके निर्दिष्ट ब्रश और फ़ॉन्ट ऑब्जेक्ट्स के साथ निर्दिष्ट आयत में निर्दिष्ट टेक्स्ट स्ट्रिंग को बनाता है। |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_5)(string, Font, Brush, float, float, StringFormat) | निर्दिष्ट StringFormat के फ़ॉर्मेटिंग एट्रिब्यूट्स का उपयोग करके निर्दिष्ट ब्रश और फ़ॉन्ट ऑब्जेक्ट्स के साथ निर्दिष्ट स्थान पर निर्दिष्ट टेक्स्ट स्ट्रिंग को बनाता है। |
| [EndContainer](../../aspose.drawing/graphics/endcontainer/)(GraphicsContainer) | वर्तमान ग्राफ़िक्स कंटेनर को बंद करता है और इस Graphics की स्थिति को BeginContainer मेथड के कॉल द्वारा सहेजी गई स्थिति में पुनर्स्थापित करता है। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_3)(Metafile, Point, EnumerateMetafileProc) | निर्दिष्ट [`Metafile`](../../aspose.drawing.imaging/metafile/) में रिकॉर्ड्स को एक-एक करके एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट बिंदु पर प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_9)(Metafile, PointF, EnumerateMetafileProc) | निर्दिष्ट [`Metafile`](../../aspose.drawing.imaging/metafile/) में रिकॉर्ड्स को एक-एक करके एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट बिंदु पर प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_15)(Metafile, PointF[], EnumerateMetafileProc) | निर्दिष्ट [`Metafile`](../../aspose.drawing.imaging/metafile/), एक‑एक करके, रिकॉर्ड्स को एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट समानांतर चतुर्भुज में प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_21)(Metafile, Point[], EnumerateMetafileProc) | निर्दिष्ट [`Metafile`](../../aspose.drawing.imaging/metafile/), एक‑एक करके, रिकॉर्ड्स को एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट समानांतर चतुर्भुज में प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_27)(Metafile, Rectangle, EnumerateMetafileProc) | निर्दिष्ट [`Metafile`](../../aspose.drawing.imaging/metafile/), के रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट आयत में प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_33)(Metafile, RectangleF, EnumerateMetafileProc) | निर्दिष्ट [`Metafile`](../../aspose.drawing.imaging/metafile/), के रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट आयत में प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_4)(Metafile, Point, EnumerateMetafileProc, IntPtr) | निर्दिष्ट [`Metafile`](../../aspose.drawing.imaging/metafile/) में रिकॉर्ड्स को एक-एक करके एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट बिंदु पर प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_10)(Metafile, PointF, EnumerateMetafileProc, IntPtr) | निर्दिष्ट [`Metafile`](../../aspose.drawing.imaging/metafile/) में रिकॉर्ड्स को एक-एक करके एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट बिंदु पर प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_16)(Metafile, PointF[], EnumerateMetafileProc, IntPtr) | निर्दिष्ट [`Metafile`](../../aspose.drawing.imaging/metafile/), एक‑एक करके, रिकॉर्ड्स को एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट समानांतर चतुर्भुज में प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_22)(Metafile, Point[], EnumerateMetafileProc, IntPtr) | निर्दिष्ट [`Metafile`](../../aspose.drawing.imaging/metafile/), एक‑एक करके, रिकॉर्ड्स को एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट समानांतर चतुर्भुज में प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_28)(Metafile, Rectangle, EnumerateMetafileProc, IntPtr) | निर्दिष्ट [`Metafile`](../../aspose.drawing.imaging/metafile/), के रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट आयत में प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_34)(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) | निर्दिष्ट [`Metafile`](../../aspose.drawing.imaging/metafile/), के रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट आयत में प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_5)(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) | निर्दिष्ट [`Metafile`](../../aspose.drawing.imaging/metafile/), में रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट बिंदु पर, निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc) | एक चयनित आयत से, एक [`Metafile`](../../aspose.drawing.imaging/metafile/), के रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट बिंदु पर प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_11)(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) | निर्दिष्ट [`Metafile`](../../aspose.drawing.imaging/metafile/), में रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट बिंदु पर, निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_6)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc) | एक चयनित आयत से, एक [`Metafile`](../../aspose.drawing.imaging/metafile/), के रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट बिंदु पर प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_17)(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) | निर्दिष्ट [`Metafile`](../../aspose.drawing.imaging/metafile/), में रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट समानांतर चतुर्भुज में, निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_12)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc) | एक चयनित आयत से, एक S[`Metafile`](../../aspose.drawing.imaging/metafile/), के रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट समानांतर चतुर्भुज में प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_23)(Metafile, Point[], EnumerateMetafileProc, IntPtr, ImageAttributes) | निर्दिष्ट [`Metafile`](../../aspose.drawing.imaging/metafile/), में रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट समानांतर चतुर्भुज में, निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_18)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc) | एक चयनित आयत से, एक [`Metafile`](../../aspose.drawing.imaging/metafile/), के रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट समानांतर चतुर्भुज में प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_29)(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) | निर्दिष्ट [`Metafile`](../../aspose.drawing.imaging/metafile/), के रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट आयत में, निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_24)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) | एक चयनित आयत से, एक [`Metafile`](../../aspose.drawing.imaging/metafile/), के रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट आयत में प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_35)(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) | निर्दिष्ट [`Metafile`](../../aspose.drawing.imaging/metafile/), के रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट आयत में, निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_30)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc) | एक चयनित आयत से, एक [`Metafile`](../../aspose.drawing.imaging/metafile/), के रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट आयत में प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_1)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | एक चयनित आयत से, एक [`Metafile`](../../aspose.drawing.imaging/metafile/), के रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट बिंदु पर प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_7)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | एक चयनित आयत से, एक [`Metafile`](../../aspose.drawing.imaging/metafile/), के रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट बिंदु पर प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_13)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | एक चयनित आयत से, एक [`Metafile`](../../aspose.drawing.imaging/metafile/), के रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट समानांतर चतुर्भुज में प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_19)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | एक चयनित आयत से, एक [`Metafile`](../../aspose.drawing.imaging/metafile/), के रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट समानांतर चतुर्भुज में प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_25)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | एक चयनित आयत से, एक [`Metafile`](../../aspose.drawing.imaging/metafile/), के रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट आयत में प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_31)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | एक चयनित आयत से, एक [`Metafile`](../../aspose.drawing.imaging/metafile/), के रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट आयत में प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_2)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | एक चयनित आयत से, एक [`Metafile`](../../aspose.drawing.imaging/metafile/), में रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट बिंदु पर, निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_8)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | एक चयनित आयत से, एक [`Metafile`](../../aspose.drawing.imaging/metafile/), में रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट बिंदु पर, निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_14)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | एक चयनित आयत से, एक [`Metafile`](../../aspose.drawing.imaging/metafile/), में रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट समानांतर चतुर्भुज में, निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_20)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | एक चयनित आयत से, एक [`Metafile`](../../aspose.drawing.imaging/metafile/), में रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट समानांतर चतुर्भुज में, निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_26)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | एक चयनित आयत से, एक [`Metafile`](../../aspose.drawing.imaging/metafile/), के रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट आयत में, निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके। |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_32)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | एक चयनित आयत से, एक [`Metafile`](../../aspose.drawing.imaging/metafile/), के रिकॉर्ड्स को एक‑एक करके, एक कॉलबैक मेथड को भेजता है ताकि उन्हें निर्दिष्ट आयत में, निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके। |
| [ExcludeClip](../../aspose.drawing/graphics/excludeclip/#excludeclip)(Rectangle) | इस Graphics के क्लिप क्षेत्र को अपडेट करता है ताकि Rectangle द्वारा निर्दिष्ट क्षेत्र को बाहर रखा जा सके। |
| [ExcludeClip](../../aspose.drawing/graphics/excludeclip/#excludeclip_1)(Region) | इस Graphics के क्लिप क्षेत्र को अपडेट करता है ताकि Region द्वारा निर्दिष्ट क्षेत्र को बाहर रखा जा सके। |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve)(Brush, PointF[]) | एक बंद कार्डिनल स्प्लाइन कर्व के अंदरूनी भाग को भरता है जो PointF संरचनाओं की एक ऐरे द्वारा परिभाषित है। |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_3)(Brush, Point[]) | एक बंद कार्डिनल स्प्लाइन कर्व के अंदरूनी भाग को भरता है जो Point संरचनाओं की एक ऐरे द्वारा परिभाषित है। |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_1)(Brush, PointF[], FillMode) | एक बंद कार्डिनल स्प्लाइन कर्व के अंदरूनी भाग को भरता है जो PointF संरचनाओं की एक ऐरे द्वारा परिभाषित है, निर्दिष्ट fill mode का उपयोग करके। |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_4)(Brush, Point[], FillMode) | एक बंद कार्डिनल स्प्लाइन कर्व के अंदरूनी भाग को भरता है जो Point संरचनाओं की एक ऐरे द्वारा परिभाषित है, निर्दिष्ट fill mode का उपयोग करके। |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_2)(Brush, PointF[], FillMode, float) | एक बंद कार्डिनल स्प्लाइन कर्व के अंदरूनी भाग को भरता है जो PointF संरचनाओं की एक ऐरे द्वारा परिभाषित है, निर्दिष्ट fill mode और tension का उपयोग करके। |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_5)(Brush, Point[], FillMode, float) | एक बंद कार्डिनल स्प्लाइन कर्व के अंदरूनी भाग को भरता है जो Point संरचनाओं की एक ऐरे द्वारा परिभाषित है, निर्दिष्ट fill mode का उपयोग करके। |
| [FillEllipse](../../aspose.drawing/graphics/fillellipse/#fillellipse)(Brush, RectangleF) | एक एलिप्स के अंदरूनी भाग को भरता है जो RectangleF संरचना द्वारा निर्दिष्ट बाउंडिंग आयत द्वारा परिभाषित है। |
| [FillEllipse](../../aspose.drawing/graphics/fillellipse/#fillellipse_1)(Brush, float, float, float, float) | एक एलिप्स के अंदरूनी भाग को भरता है जो दो निर्देशांक, एक चौड़ाई और एक ऊँचाई द्वारा निर्दिष्ट बाउंडिंग आयत द्वारा परिभाषित है। |
| [FillPath](../../aspose.drawing/graphics/fillpath/)(Brush, GraphicsPath) | GraphicsPath के अंदरूनी भाग को भरता है। |
| [FillPie](../../aspose.drawing/graphics/fillpie/#fillpie)(Brush, Rectangle, float, float) | एक पाई सेक्शन के अंदरूनी भाग को भरता है जो Rectangle संरचना और दो रेडियल लाइनों द्वारा निर्दिष्ट एलिप्स द्वारा परिभाषित है। |
| [FillPie](../../aspose.drawing/graphics/fillpie/#fillpie_2)(Brush, float, float, float, float, float, float) | एक पाई सेक्शन के अंदरूनी भाग को भरता है जो दो निर्देशांक, एक चौड़ाई, एक ऊँचाई और दो रेडियल लाइनों द्वारा निर्दिष्ट एलिप्स द्वारा परिभाषित है। |
| [FillPie](../../aspose.drawing/graphics/fillpie/#fillpie_1)(Brush, int, int, int, int, int, int) | एक पाई सेक्शन के अंदरूनी भाग को भरता है जो दो निर्देशांक, एक चौड़ाई, एक ऊँचाई और दो रेडियल लाइनों द्वारा निर्दिष्ट एलिप्स द्वारा परिभाषित है। |
| [FillPolygon](../../aspose.drawing/graphics/fillpolygon/#fillpolygon)(Brush, PointF[]) | एक बहुभुज के अंदरूनी भाग को भरता है जो PointF संरचनाओं द्वारा निर्दिष्ट बिंदुओं की एक ऐरे द्वारा परिभाषित है। |
| [FillPolygon](../../aspose.drawing/graphics/fillpolygon/#fillpolygon_2)(Brush, Point[]) | एक बहुभुज के अंदरूनी भाग को भरता है जो Point संरचनाओं द्वारा निर्दिष्ट बिंदुओं की एक ऐरे द्वारा परिभाषित है। |
| [FillPolygon](../../aspose.drawing/graphics/fillpolygon/#fillpolygon_1)(Brush, PointF[], FillMode) | एक बहुभुज के अंदरूनी भाग को भरता है जो PointF संरचनाओं द्वारा निर्दिष्ट बिंदुओं की एक ऐरे द्वारा परिभाषित है, निर्दिष्ट fill mode का उपयोग करके। |
| [FillPolygon](../../aspose.drawing/graphics/fillpolygon/#fillpolygon_3)(Brush, Point[], FillMode) | एक बहुभुज के अंदरूनी भाग को भरता है जो Point संरचनाओं द्वारा निर्दिष्ट बिंदुओं की एक ऐरे द्वारा परिभाषित है, निर्दिष्ट fill mode का उपयोग करके। |
| [FillRectangle](../../aspose.drawing/graphics/fillrectangle/#fillrectangle)(Brush, RectangleF) | एक आयत के अंदरूनी भाग को भरता है जो RectangleF संरचना द्वारा निर्दिष्ट है। |
| [FillRectangle](../../aspose.drawing/graphics/fillrectangle/#fillrectangle_1)(Brush, float, float, float, float) | एक आयत के अंदरूनी भाग को भरता है जो दो निर्देशांक, एक चौड़ाई और एक ऊँचाई द्वारा निर्दिष्ट है। |
| [FillRectangles](../../aspose.drawing/graphics/fillrectangles/#fillrectangles)(Brush, RectangleF[]) | RectangleF संरचनाओं द्वारा निर्दिष्ट आयतों की एक श्रृंखला के अंदरूनी भाग को भरता है। |
| [FillRectangles](../../aspose.drawing/graphics/fillrectangles/#fillrectangles_1)(Brush, Rectangle[]) | Rectangle संरचनाओं द्वारा निर्दिष्ट आयतों की एक श्रृंखला के अंदरूनी भाग को भरता है। |
| [FillRegion](../../aspose.drawing/graphics/fillregion/)(Brush, Region) | Region के अंदरूनी भाग को भरता है। |
| [Flush](../../aspose.drawing/graphics/flush/#flush)() | सभी लंबित ग्राफ़िक्स ऑपरेशनों के निष्पादन को बाध्य करता है और तुरंत लौटता है बिना ऑपरेशनों के समाप्त होने की प्रतीक्षा किए। |
| [Flush](../../aspose.drawing/graphics/flush/#flush_1)(FlushIntention) | सभी लंबित ग्राफ़िक्स ऑपरेशनों के निष्पादन को बाध्य करता है, जहाँ विधि प्रतीक्षा करती है या नहीं करती, जैसा कि निर्दिष्ट है, ऑपरेशनों के समाप्त होने से पहले लौटने के लिए। |
| [GetHdc](../../aspose.drawing/graphics/gethdc/)() | इस Graphics से जुड़े डिवाइस कॉन्टेक्स्ट का हैंडल प्राप्त करता है। |
| [GetNearestColor](../../aspose.drawing/graphics/getnearestcolor/)(Color) | निर्दिष्ट Color संरचना के सबसे निकट रंग को प्राप्त करता है। |
| [IntersectClip](../../aspose.drawing/graphics/intersectclip/#intersectclip)(Rectangle) | इस Graphics के क्लिप क्षेत्र को वर्तमान क्लिप क्षेत्र और निर्दिष्ट Rectangle संरचना के प्रतिच्छेदन में अपडेट करता है। |
| [IntersectClip](../../aspose.drawing/graphics/intersectclip/#intersectclip_1)(RectangleF) | इस Graphics के क्लिप क्षेत्र को वर्तमान क्लिप क्षेत्र और निर्दिष्ट RectangleF संरचना के प्रतिच्छेदन में अपडेट करता है। |
| [IntersectClip](../../aspose.drawing/graphics/intersectclip/#intersectclip_2)(Region) | इस Graphics की क्लिप क्षेत्र को वर्तमान क्लिप क्षेत्र और निर्दिष्ट Region के प्रतिच्छेदन में अपडेट करता है। |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible)(Point) | निर्दिष्ट Point संरचना इस Graphics के दृश्यमान क्लिप क्षेत्र के भीतर सम्मिलित है या नहीं दर्शाता है। |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_1)(PointF) | निर्दिष्ट PointF संरचना इस Graphics के दृश्यमान क्लिप क्षेत्र के भीतर सम्मिलित है या नहीं दर्शाता है। |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_2)(Rectangle) | Rectangle संरचना द्वारा निर्दिष्ट आयत इस Graphics के दृश्यमान क्लिप क्षेत्र के भीतर सम्मिलित है या नहीं दर्शाता है। |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_3)(RectangleF) | RectangleF संरचना द्वारा निर्दिष्ट आयत इस Graphics के दृश्यमान क्लिप क्षेत्र के भीतर सम्मिलित है या नहीं दर्शाता है। |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_6)(float, float) | निर्दिष्ट निर्देशांक जोड़े द्वारा बिंदु इस Graphics के दृश्यमान क्लिप क्षेत्र के भीतर सम्मिलित है या नहीं दर्शाता है। |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_4)(int, int) | निर्दिष्ट निर्देशांक जोड़े द्वारा बिंदु इस Graphics के दृश्यमान क्लिप क्षेत्र के भीतर सम्मिलित है या नहीं दर्शाता है। |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_7)(float, float, float, float) | निर्दिष्ट निर्देशांक जोड़े, चौड़ाई और ऊँचाई द्वारा आयत इस Graphics के दृश्यमान क्लिप क्षेत्र के भीतर सम्मिलित है या नहीं दर्शाता है। |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_5)(int, int, int, int) | निर्दिष्ट निर्देशांक जोड़े, चौड़ाई और ऊँचाई द्वारा आयत इस Graphics के दृश्यमान क्लिप क्षेत्र के भीतर सम्मिलित है या नहीं दर्शाता है। |
| [MeasureCharacterRanges](../../aspose.drawing/graphics/measurecharacterranges/)(string, Font, RectangleF, StringFormat) | निर्दिष्ट स्ट्रिंग के भीतर अक्षर स्थितियों की सीमा को सीमित करने वाले प्रत्येक Region ऑब्जेक्ट की एक array प्राप्त करता है। |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring)(string, Font) | निर्दिष्ट फ़ॉन्ट के साथ खींचे जाने पर निर्दिष्ट स्ट्रिंग को मापता है। |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_5)(string, Font, int) | निर्दिष्ट फ़ॉन्ट के साथ खींचे जाने पर निर्दिष्ट स्ट्रिंग को मापता है। |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_2)(string, Font, SizeF) | निर्दिष्ट फ़ॉन्ट के साथ खींचे जाने पर निर्दिष्ट स्ट्रिंग को मापता है। |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_6)(string, Font, int, StringFormat) | निर्दिष्ट फ़ॉन्ट के साथ खींचे जाने और निर्दिष्ट StringFormat से स्वरूपित होने पर निर्दिष्ट स्ट्रिंग को मापता है। |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_1)(string, Font, PointF, StringFormat) | निर्दिष्ट फ़ॉन्ट के साथ खींचे जाने और निर्दिष्ट StringFormat से स्वरूपित होने पर निर्दिष्ट स्ट्रिंग को मापता है। |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_3)(string, Font, SizeF, StringFormat) | निर्दिष्ट फ़ॉन्ट के साथ खींचे जाने और निर्दिष्ट StringFormat से स्वरूपित होने पर निर्दिष्ट स्ट्रिंग को मापता है। |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_4)(string, Font, SizeF, StringFormat, out int, out int) | निर्दिष्ट फ़ॉन्ट के साथ खींचे जाने और निर्दिष्ट StringFormat से स्वरूपित होने पर निर्दिष्ट स्ट्रिंग को मापता है। |
| [MultiplyTransform](../../aspose.drawing/graphics/multiplytransform/#multiplytransform)(Matrix) | इस Graphics के विश्व परिवर्तन को निर्दिष्ट Matrix के साथ गुणा करता है। |
| [MultiplyTransform](../../aspose.drawing/graphics/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | निर्दिष्ट क्रम में इस Graphics के विश्व परिवर्तन को निर्दिष्ट Matrix के साथ गुणा करता है। |
| [ReleaseHdc](../../aspose.drawing/graphics/releasehdc/#releasehdc)() | इस Graphics की GetHdc विधि के पिछले कॉल द्वारा प्राप्त डिवाइस कॉन्टेक्स्ट हैंडल को रिलीज़ करता है। |
| [ReleaseHdc](../../aspose.drawing/graphics/releasehdc/#releasehdc_1)(IntPtr) | इस Graphics की GetHdc विधि के पिछले कॉल द्वारा प्राप्त डिवाइस कॉन्टेक्स्ट हैंडल को रिलीज़ करता है। |
| [ResetClip](../../aspose.drawing/graphics/resetclip/)() | इस Graphics की क्लिप क्षेत्र को अनंत क्षेत्र में रीसेट करता है। |
| [ResetTransform](../../aspose.drawing/graphics/resettransform/)() | इस Graphics के विश्व परिवर्तन मैट्रिक्स को पहचान (identity) मैट्रिक्स में रीसेट करता है। |
| [Restore](../../aspose.drawing/graphics/restore/)(GraphicsState) | `Graphics` की स्थिति को उस स्थिति में पुनर्स्थापित करता है जो एक [`GraphicsState`](../../aspose.drawing.drawing2d/graphicsstate/) द्वारा दर्शाई गई है। |
| [RotateTransform](../../aspose.drawing/graphics/rotatetransform/#rotatetransform)(float) | निर्दिष्ट घूर्णन को इस Graphics के परिवर्तन मैट्रिक्स पर लागू करता है। |
| [RotateTransform](../../aspose.drawing/graphics/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | निर्दिष्ट क्रम में इस Graphics के परिवर्तन मैट्रिक्स पर निर्दिष्ट घूर्णन को लागू करता है। |
| [Save](../../aspose.drawing/graphics/save/)() | इस `Graphics` की वर्तमान स्थिति को सहेजता है और सहेजी गई स्थिति को एक [`GraphicsState`](../../aspose.drawing.drawing2d/graphicsstate/) के साथ पहचानता है। |
| [ScaleTransform](../../aspose.drawing/graphics/scaletransform/#scaletransform)(float, float) | निर्दिष्ट स्केलिंग ऑपरेशन को इस Graphics के परिवर्तन मैट्रिक्स पर लागू करता है, इसे ऑब्जेक्ट के परिवर्तन मैट्रिक्स के पहले जोड़कर। |
| [ScaleTransform](../../aspose.drawing/graphics/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | निर्दिष्ट क्रम में इस Graphics के परिवर्तन मैट्रिक्स पर निर्दिष्ट स्केलिंग ऑपरेशन को लागू करता है। |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_2)(Graphics) | इस `Graphics` की क्लिपिंग क्षेत्र को निर्दिष्ट `Graphics` की Clip प्रॉपर्टी पर सेट करता है |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip)(GraphicsPath) | इस `Graphics` का क्लिपिंग क्षेत्र निर्दिष्ट [`GraphicsPath`](../../aspose.drawing.drawing2d/graphicspath/) पर सेट करता है। |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_4)(Rectangle) | इस `Graphics` की क्लिपिंग क्षेत्र को निर्दिष्ट ऑपरेशन के परिणाम पर सेट करता है, जो वर्तमान क्लिप क्षेत्र और एक [`Rectangle`](../rectangle/) संरचना द्वारा निर्दिष्ट आयत को मिलाता है। |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_6)(RectangleF) | इस `Graphics` की क्लिपिंग क्षेत्र को निर्दिष्ट ऑपरेशन के परिणाम पर सेट करता है, जो वर्तमान क्लिप क्षेत्र और एक [`RectangleF`](../rectanglef/) संरचना द्वारा निर्दिष्ट आयत को मिलाता है। |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_3)(Graphics, CombineMode) | इस `Graphics` की क्लिपिंग रीजन को निर्दिष्ट संयोजन ऑपरेशन के परिणाम में सेट करता है, जो वर्तमान क्लिप रीजन और निर्दिष्ट `Graphics` की Clip प्रॉपर्टी को मिलाता है। |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_1)(GraphicsPath, CombineMode) | इस `Graphics` का क्लिपिंग क्षेत्र वर्तमान क्लिप क्षेत्र और निर्दिष्ट [`GraphicsPath`](../../aspose.drawing.drawing2d/graphicspath/) को मिलाकर किए गए निर्दिष्ट ऑपरेशन के परिणाम पर सेट करता है। |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_5)(Rectangle, CombineMode) | इस `Graphics` की क्लिपिंग क्षेत्र को निर्दिष्ट ऑपरेशन के परिणाम पर सेट करता है, जो वर्तमान क्लिप क्षेत्र और एक [`Rectangle`](../rectangle/) संरचना द्वारा निर्दिष्ट आयत को मिलाता है। |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_7)(RectangleF, CombineMode) | इस `Graphics` की क्लिपिंग क्षेत्र को निर्दिष्ट ऑपरेशन के परिणाम पर सेट करता है, जो वर्तमान क्लिप क्षेत्र और एक [`RectangleF`](../rectanglef/) संरचना द्वारा निर्दिष्ट आयत को मिलाता है। |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_8)(Region, CombineMode) | इस Graphics की क्लिपिंग रीजन को निर्दिष्ट ऑपरेशन के परिणाम में सेट करता है, जो वर्तमान क्लिप रीजन और निर्दिष्ट Region को मिलाता है। |
| [TransformPoints](../../aspose.drawing/graphics/transformpoints/#transformpoints)(CoordinateSpace, CoordinateSpace, PointF[]) | इस Graphics के वर्तमान विश्व और पेज ट्रांसफ़ॉर्मेशन का उपयोग करके बिंदुओं की एक एरे को एक निर्देशांक स्थान से दूसरे में बदलता है। |
| [TransformPoints](../../aspose.drawing/graphics/transformpoints/#transformpoints_1)(CoordinateSpace, CoordinateSpace, Point[]) | इस Graphics के वर्तमान विश्व और पेज ट्रांसफ़ॉर्मेशन का उपयोग करके बिंदुओं की एक एरे को एक निर्देशांक स्थान से दूसरे में बदलता है। |
| [TranslateClip](../../aspose.drawing/graphics/translateclip/#translateclip_1)(float, float) | इस Graphics की क्लिपिंग रीजन को क्षैतिज और लंबवत दिशाओं में निर्दिष्ट मात्रा से स्थानांतरित करता है। |
| [TranslateClip](../../aspose.drawing/graphics/translateclip/#translateclip)(int, int) | इस Graphics की क्लिपिंग रीजन को क्षैतिज और लंबवत दिशाओं में निर्दिष्ट मात्रा से स्थानांतरित करता है। |
| [TranslateTransform](../../aspose.drawing/graphics/translatetransform/#translatetransform)(float, float) | इस Graphics के ट्रांसफ़ॉर्मेशन मैट्रिक्स में निर्दिष्ट ट्रांसलेशन को पहले जोड़कर निर्देशांक प्रणाली की मूल बिंदु को बदलता है। |
| [TranslateTransform](../../aspose.drawing/graphics/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | निर्दिष्ट क्रम में इस Graphics के ट्रांसफ़ॉर्मेशन मैट्रिक्स पर निर्दिष्ट ट्रांसलेशन लागू करके निर्देशांक प्रणाली की मूल बिंदु को बदलता है। |

## अन्य सदस्य

| नाम | विवरण |
| --- | --- |
| delegate [DrawImageAbort](../../aspose.drawing/graphics.drawimageabort) | एक कॉलबैक मेथड प्रदान करता है जो यह तय करता है कि कब [`DrawImage`](./drawimage/) मेथड को पूर्व में निष्पादन रद्द करना चाहिए और छवि बनाना बंद करना चाहिए। |
| delegate [EnumerateMetafileProc](../../aspose.drawing/graphics.enumeratemetafileproc) | [`EnumerateMetafile`](./enumeratemetafile/) मेथड के लिए एक कॉलबैक मेथड प्रदान करता है। |

### संबंधित देखें

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


