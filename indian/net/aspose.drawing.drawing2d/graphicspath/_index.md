---
title: "Class GraphicsPath"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Aspose.Drawing.Drawing2D.GraphicsPath class. जुड़ी हुई लाइनों और वक्रों की एक श्रृंखला का प्रतिनिधित्व करता है"
type: docs
weight: 230
url: /hi/net/aspose.drawing.drawing2d/graphicspath/
---
## GraphicsPath class

जुड़ी हुई लाइनों और वक्रों की श्रृंखला को दर्शाता है।

```csharp
public class GraphicsPath : IDisposable
```

## निर्माता

| नाम | विवरण |
| --- | --- |
| [GraphicsPath](graphicspath/#constructor)() | GraphicsPath क्लास का एक नया उदाहरण FillMode मान Alternate के साथ प्रारंभ करता है। |
| [GraphicsPath](graphicspath/#constructor_1)(FillMode) | निर्दिष्ट FillMode enumeration के साथ `GraphicsPath` क्लास का एक नया उदाहरण प्रारंभ करता है। |
| [GraphicsPath](graphicspath/#constructor_2)(PointF[], byte[]) | निर्दिष्ट [`PathPointType`](../pathpointtype/) और PointF सरणियों के साथ `GraphicsPath` क्लास का एक नया उदाहरण प्रारंभ करता है। |
| [GraphicsPath](graphicspath/#constructor_4)(Point[], byte[]) | निर्दिष्ट [`PathPointType`](../pathpointtype/) और Point एरेज़ के साथ `GraphicsPath` क्लास का नया उदाहरण आरंभ करता है। |
| [GraphicsPath](graphicspath/#constructor_3)(PointF[], byte[], FillMode) | निर्दिष्ट PathPointType और PointF एरेज़ तथा निर्दिष्ट FillMode एनीमरेशन तत्व के साथ `GraphicsPath` क्लास का नया उदाहरण आरंभ करता है.. |
| [GraphicsPath](graphicspath/#constructor_5)(Point[], byte[], FillMode) | निर्दिष्ट PathPointType और Point एरेज़ तथा निर्दिष्ट FillMode एनीमरेशन तत्व के साथ `GraphicsPath` क्लास का नया उदाहरण आरंभ करता है.. |

## गुण

| नाम | विवरण |
| --- | --- |
| [FillMode](../../aspose.drawing.drawing2d/graphicspath/fillmode/) { get; set; } | इस GraphicsPath में आकृतियों के अंतरों को कैसे भरा जाता है, यह निर्धारित करने वाले FillMode एनीमरेशन को प्राप्त करता है या सेट करता है। |
| [PathData](../../aspose.drawing.drawing2d/graphicspath/pathdata/) { get; } | इस GraphicsPath के लिए बिंदुओं और प्रकारों के एरेज़ को सम्मिलित करने वाला PathData प्राप्त करता है। |
| [PathPoints](../../aspose.drawing.drawing2d/graphicspath/pathpoints/) { get; } | पथ में बिंदुओं को प्राप्त करता है। |
| [PathTypes](../../aspose.drawing.drawing2d/graphicspath/pathtypes/) { get; } | PathPoints एरे में संबंधित बिंदुओं के प्रकारों को प्राप्त करता है। |
| [PointCount](../../aspose.drawing.drawing2d/graphicspath/pointcount/) { get; } | PathPoints या PathTypes एरे में तत्वों की संख्या प्राप्त करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [AddArc](../../aspose.drawing.drawing2d/graphicspath/addarc/#addarc)(RectangleF, float, float) | वर्तमान आकृति में एक दीर्घवृत्तीय चाप जोड़ता है। |
| [AddArc](../../aspose.drawing.drawing2d/graphicspath/addarc/#addarc_1)(float, float, float, float, float, float) | वर्तमान आकृति में एक दीर्घवृत्तीय चाप जोड़ता है। |
| [AddBezier](../../aspose.drawing.drawing2d/graphicspath/addbezier/#addbezier)(PointF, PointF, PointF, PointF) | वर्तमान आकृति में एक क्यूबिक बीज़ियर वक्र जोड़ता है। |
| [AddBezier](../../aspose.drawing.drawing2d/graphicspath/addbezier/#addbezier_1)(float, float, float, float, float, float, float, float) | वर्तमान आकृति में एक क्यूबिक बीज़ियर वक्र जोड़ता है। |
| [AddBeziers](../../aspose.drawing.drawing2d/graphicspath/addbeziers/#addbeziers)(PointF[]) | वर्तमान आकृति में जुड़े हुए क्यूबिक बीज़ियर वक्रों की श्रृंखला जोड़ता है। |
| [AddBeziers](../../aspose.drawing.drawing2d/graphicspath/addbeziers/#addbeziers_1)(Point[]) | वर्तमान आकृति में जुड़े हुए क्यूबिक बीज़ियर वक्रों की श्रृंखला जोड़ता है। |
| [AddClosedCurve](../../aspose.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve)(PointF[]) | इस पथ में एक बंद वक्र जोड़ता है। एक कार्डिनल स्प्लाइन वक्र का उपयोग किया जाता है क्योंकि यह वक्र एरे के प्रत्येक बिंदु से होकर गुजरता है। |
| [AddClosedCurve](../../aspose.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve_1)(PointF[], float) | इस पथ में एक बंद वक्र जोड़ता है। एक कार्डिनल स्प्लाइन वक्र का उपयोग किया जाता है क्योंकि यह वक्र एरे के प्रत्येक बिंदु से होकर गुजरता है। |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve)(PointF[]) | वर्तमान आकृति में एक स्प्लाइन वक्र जोड़ता है। एक कार्डिनल स्प्लाइन वक्र का उपयोग किया जाता है क्योंकि यह वक्र एरे के प्रत्येक बिंदु से होकर गुजरता है। |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_3)(Point[]) | वर्तमान आकृति में एक स्प्लाइन वक्र जोड़ता है। एक कार्डिनल स्प्लाइन वक्र का उपयोग किया जाता है क्योंकि यह वक्र एरे के प्रत्येक बिंदु से होकर गुजरता है। |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_2)(PointF[], float) | वर्तमान आकृति में एक स्प्लाइन वक्र जोड़ता है। |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_1)(PointF[], int, int, float) | वर्तमान आकृति में एक स्प्लाइन वक्र जोड़ता है। |
| [AddEllipse](../../aspose.drawing.drawing2d/graphicspath/addellipse/#addellipse)(RectangleF) | वर्तमान पथ में एक दीर्घवृत्त जोड़ता है। |
| [AddEllipse](../../aspose.drawing.drawing2d/graphicspath/addellipse/#addellipse_1)(float, float, float, float) | वर्तमान पथ में एक दीर्घवृत्त जोड़ता है। |
| [AddLine](../../aspose.drawing.drawing2d/graphicspath/addline/#addline)(PointF, PointF) | इस GraphicsPath में एक रेखा खंड जोड़ता है। |
| [AddLine](../../aspose.drawing.drawing2d/graphicspath/addline/#addline_1)(float, float, float, float) | इस GraphicsPath में एक रेखा खंड जोड़ता है। |
| [AddLines](../../aspose.drawing.drawing2d/graphicspath/addlines/#addlines)(PointF[]) | इस GraphicsPath के अंत में जुड़े हुए रेखा खंडों की श्रृंखला जोड़ता है। |
| [AddLines](../../aspose.drawing.drawing2d/graphicspath/addlines/#addlines_1)(Point[]) | इस GraphicsPath के अंत में जुड़े हुए रेखा खंडों की श्रृंखला जोड़ता है। |
| [AddPath](../../aspose.drawing.drawing2d/graphicspath/addpath/)(GraphicsPath, bool) | निर्दिष्ट GraphicsPath को इस पथ में जोड़ता है। |
| [AddPie](../../aspose.drawing.drawing2d/graphicspath/addpie/#addpie)(Rectangle, float, float) | इस पथ में पाई आकार की रूपरेखा जोड़ता है। |
| [AddPie](../../aspose.drawing.drawing2d/graphicspath/addpie/#addpie_1)(float, float, float, float, float, float) | इस पथ में पाई आकार की रूपरेखा जोड़ता है। |
| [AddPolygon](../../aspose.drawing.drawing2d/graphicspath/addpolygon/#addpolygon)(PointF[]) | इस पथ में एक बहुभुज जोड़ता है। |
| [AddPolygon](../../aspose.drawing.drawing2d/graphicspath/addpolygon/#addpolygon_1)(Point[]) | इस पथ में एक बहुभुज जोड़ता है। |
| [AddRectangle](../../aspose.drawing.drawing2d/graphicspath/addrectangle/#addrectangle)(Rectangle) | इस पथ में एक आयत जोड़ता है। |
| [AddRectangle](../../aspose.drawing.drawing2d/graphicspath/addrectangle/#addrectangle_1)(RectangleF) | इस पथ में एक आयत जोड़ता है। |
| [AddRectangles](../../aspose.drawing.drawing2d/graphicspath/addrectangles/#addrectangles)(RectangleF[]) | इस पथ में आयतों की श्रृंखला जोड़ता है। |
| [AddRectangles](../../aspose.drawing.drawing2d/graphicspath/addrectangles/#addrectangles_1)(Rectangle[]) | इस पथ में आयतों की श्रृंखला जोड़ता है। |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring)(string, FontFamily, int, float, Point, StringFormat) | इस पथ में एक पाठ स्ट्रिंग जोड़ता है। |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_1)(string, FontFamily, int, float, PointF, StringFormat) | इस पथ में एक पाठ स्ट्रिंग जोड़ता है। |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_2)(string, FontFamily, int, float, Rectangle, StringFormat) | इस पथ में एक पाठ स्ट्रिंग जोड़ता है। |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_3)(string, FontFamily, int, float, RectangleF, StringFormat) | इस पथ में एक पाठ स्ट्रिंग जोड़ता है। |
| [Clone](../../aspose.drawing.drawing2d/graphicspath/clone/)() | वर्तमान पथ वस्तु की एक प्रति बनाएं। |
| [CloseAllFigures](../../aspose.drawing.drawing2d/graphicspath/closeallfigures/)() | इस पथ में सभी खुले आकृतियों को बंद करता है और एक नई आकृति शुरू करता है। यह प्रत्येक खुले आकृति को उसके अंत बिंदु से प्रारंभ बिंदु तक एक रेखा जोड़कर बंद करता है। |
| [CloseFigure](../../aspose.drawing.drawing2d/graphicspath/closefigure/)() | वर्तमान आकृति को बंद करता है और एक नई आकृति शुरू करता है। यदि वर्तमान आकृति में जुड़े हुए रेखाओं और वक्रों की श्रृंखला है, तो यह विधि अंत बिंदु को प्रारंभिक बिंदु से जोड़कर लूप को बंद कर देती है। |
| [Dispose](../../aspose.drawing.drawing2d/graphicspath/dispose/)() | इस GraphicsPath द्वारा उपयोग किए गए सभी संसाधनों को मुक्त करता है। |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten)() | इस पथ में प्रत्येक वक्र को जुड़े हुए रेखा खंडों की श्रृंखला में बदलता है। |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten_1)(Matrix) | निर्दिष्ट ट्रांसफ़ॉर्म लागू करता है और फिर इस GraphicsPath में प्रत्येक वक्र को बदलता है। |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten_2)(Matrix, float) | इस GraphicsPath में प्रत्येक वक्र को जुड़े हुए रेखा खंडों की श्रृंखला में बदलता है। |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds)() | एक आयत लौटाता है जो इस GraphicsPath को सीमित करती है। |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds_1)(Matrix) | एक आयत लौटाता है जो इस GraphicsPath को सीमित करती है जब यह पथ निर्दिष्ट मैट्रिक्स द्वारा परिवर्तित किया जाता है। |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds_2)(Matrix, Pen) | एक आयत लौटाता है जो इस GraphicsPath को सीमित करती है जब वर्तमान पथ को निर्दिष्ट मैट्रिक्स द्वारा परिवर्तित किया जाता है और निर्दिष्ट पेन से चित्रित किया जाता है। |
| [GetLastPoint](../../aspose.drawing.drawing2d/graphicspath/getlastpoint/)() | इस `GraphicsPath` के PathPoints एरे में अंतिम बिंदु प्राप्त करता है। |
| [IsOutlineVisible](../../aspose.drawing.drawing2d/graphicspath/isoutlinevisible/)(PointF, Pen) | निर्दिष्ट पेन से चित्रित होने पर यह दर्शाता है कि निर्दिष्ट बिंदु इस GraphicsPath की रूपरेखा (के नीचे) के भीतर स्थित है या नहीं। |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible)(Point) | यह दर्शाता है कि निर्दिष्ट बिंदु इस GraphicsPath के भीतर स्थित है या नहीं। |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_2)(PointF) | यह दर्शाता है कि निर्दिष्ट बिंदु इस GraphicsPath के भीतर स्थित है या नहीं। |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_6)(float, float) | यह दर्शाता है कि निर्दिष्ट बिंदु इस GraphicsPath के भीतर स्थित है या नहीं। |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_4)(int, int) | यह दर्शाता है कि निर्दिष्ट बिंदु इस GraphicsPath के भीतर स्थित है या नहीं। |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_1)(Point, Graphics) | निर्दिष्ट ग्राफ़िक्स का उपयोग करके यह दर्शाता है कि निर्दिष्ट बिंदु इस GraphicsPath के भीतर स्थित है या नहीं। |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_3)(PointF, Graphics) | निर्दिष्ट ग्राफ़िक्स का उपयोग करके यह दर्शाता है कि निर्दिष्ट बिंदु इस GraphicsPath के भीतर स्थित है या नहीं। |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_7)(float, float, Graphics) | निर्दिष्ट ग्राफ़िक्स का उपयोग करके यह दर्शाता है कि निर्दिष्ट बिंदु इस GraphicsPath के भीतर स्थित है या नहीं। |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_5)(int, int, Graphics) | निर्दिष्ट ग्राफ़िक्स का उपयोग करके यह दर्शाता है कि निर्दिष्ट बिंदु इस GraphicsPath के भीतर स्थित है या नहीं। |
| [Reset](../../aspose.drawing.drawing2d/graphicspath/reset/)() | [`PathPoints`](./pathpoints/) और [`PathTypes`](./pathtypes/) एरे को खाली करता है और [`FillMode`](../fillmode/) को Alternate पर सेट करता है। |
| [Reverse](../../aspose.drawing.drawing2d/graphicspath/reverse/)() | इस `GraphicsPath` के [`PathPoints`](./pathpoints/) एरे में बिंदुओं के क्रम को उलट देता है। |
| [SetMarkers](../../aspose.drawing.drawing2d/graphicspath/setmarkers/)() | इस `GraphicsPath` पर एक मार्कर सेट करता है। |
| [StartFigure](../../aspose.drawing.drawing2d/graphicspath/startfigure/)() | वर्तमान आकृति को बंद किए बिना एक नई आकृति शुरू करता है। पथ में जोड़े गए सभी बाद के बिंदु इस नई आकृति में जोड़ दिए जाते हैं। |
| [Transform](../../aspose.drawing.drawing2d/graphicspath/transform/)(Matrix) | इस GraphicsPath पर एक ट्रांसफ़ॉर्म मैट्रिक्स लागू करता है। |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp)(PointF[], RectangleF) | एक आयत और समानांतर चतुर्भुज द्वारा परिभाषित वार्प ट्रांसफ़ॉर्म को इस `GraphicsPath` पर लागू करता है। |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_1)(PointF[], RectangleF, Matrix) | एक आयत और समानांतर चतुर्भुज द्वारा परिभाषित वार्प ट्रांसफ़ॉर्म को इस `GraphicsPath` पर लागू करता है। |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_2)(PointF[], RectangleF, Matrix, WarpMode) | एक आयत और समानांतर चतुर्भुज द्वारा परिभाषित वार्प ट्रांसफ़ॉर्म को इस `GraphicsPath` पर लागू करता है। |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_3)(PointF[], RectangleF, Matrix, WarpMode, float) | एक आयत और समानांतर चतुर्भुज द्वारा परिभाषित वार्प ट्रांसफ़ॉर्म को इस `GraphicsPath` पर लागू करता है। |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen)(Pen) | पथ में एक अतिरिक्त रूपरेखा जोड़ता है। |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen_1)(Pen, Matrix) | GraphicsPath में एक अतिरिक्त रूपरेखा जोड़ता है। |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen_2)(Pen, Matrix, float) | इस GraphicsPath को उन वक्रों से बदलता है जो उस क्षेत्र को घेरते हैं जो निर्दिष्ट पेन द्वारा इस पथ को चित्रित करने पर भरा जाता है। |

### संबंधित देखें

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


