---
title: "स्ट्रक्ट RectangleF"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Aspose.Drawing.RectangleF स्ट्रक्ट. यह चार फ्लोटिंग पॉइंट संख्याओं का सेट संग्रहीत करता है जो एक आयत की स्थिति और आकार को दर्शाते हैं। अधिक उन्नत रीजन फ़ंक्शन्स के लिए Region ऑब्जेक्ट का उपयोग करें"
type: docs
weight: 1010
url: /hi/net/aspose.drawing/rectanglef/
---
## RectangleF structure

एक आयत की स्थिति और आकार का प्रतिनिधित्व करने वाले चार फ्लोटिंग‑पॉइंट संख्याओं का सेट संग्रहीत करता है। अधिक उन्नत रीजन फ़ंक्शनों के लिए, एक Region ऑब्जेक्ट का उपयोग करें।

```csharp
public struct RectangleF : IEquatable<RectangleF>
```

## निर्माता

| नाम | विवरण |
| --- | --- |
| [RectangleF](rectanglef/#constructor)(PointF, SizeF) | निर्दिष्ट स्थिति और आकार के साथ RectangleF संरचना का एक नया उदाहरण प्रारंभ करता है। |
| [RectangleF](rectanglef/#constructor_1)(float, float, float, float) | निर्दिष्ट स्थिति और आकार के साथ RectangleF संरचना का एक नया उदाहरण प्रारंभ करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [Bottom](../../aspose.drawing/rectanglef/bottom/) { get; } | इस RectangleF संरचना के Y और Height का योग होने वाला y-निर्देशांक प्राप्त करता है। |
| [Height](../../aspose.drawing/rectanglef/height/) { get; set; } | इस RectangleF संरचना की ऊँचाई प्राप्त करता है या सेट करता है। |
| [IsEmpty](../../aspose.drawing/rectanglef/isempty/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि इस RectangleF की Width या Height प्रॉपर्टी का मान शून्य है या नहीं। |
| [Left](../../aspose.drawing/rectanglef/left/) { get; } | इस RectangleF संरचना के बाएँ किनारे का x‑निर्देशांक प्राप्त करता है। |
| [Location](../../aspose.drawing/rectanglef/location/) { get; set; } | इस RectangleF संरचना के ऊपर-बाएँ कोने के निर्देशांक प्राप्त करता है या सेट करता है। |
| [Right](../../aspose.drawing/rectanglef/right/) { get; } | इस RectangleF संरचना के X और Width का योग होने वाला x-निर्देशांक प्राप्त करता है। |
| [Size](../../aspose.drawing/rectanglef/size/) { get; set; } | इस RectangleF का आकार प्राप्त करता है या सेट करता है। |
| [Top](../../aspose.drawing/rectanglef/top/) { get; } | इस RectangleF संरचना के शीर्ष किनारे का y-निर्देशांक प्राप्त करता है। |
| [Width](../../aspose.drawing/rectanglef/width/) { get; set; } | इस RectangleF संरचना की चौड़ाई प्राप्त करता है या सेट करता है। |
| [X](../../aspose.drawing/rectanglef/x/) { get; set; } | इस RectangleF संरचना के ऊपर-बाएँ कोने के x-निर्देशांक को प्राप्त करता है या सेट करता है। |
| [Y](../../aspose.drawing/rectanglef/y/) { get; set; } | इस RectangleF संरचना के ऊपर-बाएँ कोने के x-निर्देशांक को प्राप्त करता है या सेट करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| static [FromLTRB](../../aspose.drawing/rectanglef/fromltrb/)(float, float, float, float) | निर्दिष्ट स्थानों पर ऊपरी‑बाएँ कोना और निचले‑दाएँ कोने के साथ एक RectangleF संरचना बनाता है। |
| static [Inflate](../../aspose.drawing/rectanglef/inflate/)(RectangleF, float, float) | निर्दिष्ट RectangleF संरचना की एक विस्तारित प्रति बनाता है और लौटाता है। प्रति को निर्दिष्ट मात्रा से विस्तारित किया जाता है। मूल आयत अपरिवर्तित रहती है। |
| static [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF, RectangleF) | दो आयतों के प्रतिच्छेदन को दर्शाने वाली RectangleF संरचना लौटाता है। यदि कोई प्रतिच्छेदन नहीं है, तो एक खाली RectangleF लौटाया जाता है। |
| static [Union](../../aspose.drawing/rectanglef/union/)(RectangleF, RectangleF) | संघ बनाते दो आयतों को सम्मिलित करने वाला सबसे छोटा संभव तृतीय आयत बनाता है। |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains)(PointF) | निर्धारित करता है कि निर्दिष्ट बिंदु इस RectangleF संरचना के भीतर स्थित है या नहीं। |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_1)(RectangleF) | निर्धारित करता है कि *rect* द्वारा दर्शाया गया आयताकार क्षेत्र पूरी तरह से इस RectangleF संरचना के भीतर समाहित है या नहीं। |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_2)(float, float) | निर्धारित करता है कि निर्दिष्ट बिंदु इस RectangleF संरचना के भीतर स्थित है या नहीं। |
| override [Equals](../../aspose.drawing/rectanglef/equals/#equals_1)(object) | निर्दिष्ट Object इस उदाहरण के बराबर है या नहीं निर्धारित करता है। |
| [Equals](../../aspose.drawing/rectanglef/equals/#equals)(RectangleF) | परीक्षण करता है कि अन्य `RectangleF` संरचना का स्थान और आकार इस `RectangleF` संरचना के समान है या नहीं। |
| override [GetHashCode](../../aspose.drawing/rectanglef/gethashcode/)() | इस उदाहरण के लिए एक हैश कोड लौटाता है। |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate)(SizeF) | निर्दिष्ट मात्रा से इस RectangleF को विस्तारित करता है। |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate_1)(float, float) | निर्दिष्ट मात्रा से इस RectangleF संरचना को विस्तारित करता है। |
| [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF) | इस RectangleF संरचना को स्वयं और निर्दिष्ट RectangleF संरचना के प्रतिच्छेदन से बदलता है। |
| [IntersectsWith](../../aspose.drawing/rectanglef/intersectswith/)(RectangleF) | निर्धारित करता है कि यह आयत *rect* के साथ प्रतिच्छेद करता है या नहीं। |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset)(PointF) | निर्दिष्ट मात्रा से इस आयत का स्थान समायोजित करता है। |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset_1)(float, float) | निर्दिष्ट मात्रा से इस आयत का स्थान समायोजित करता है। |
| override [ToString](../../aspose.drawing/rectanglef/tostring/)() | इस [`Rectangle`](../rectangle/) के गुणों को मानव-पठनीय स्ट्रिंग में परिवर्तित करता है। |
| [operator ==](../../aspose.drawing/rectanglef/op_equality/) | परीक्षण करता है कि दो RectangleF संरचनाओं का स्थान और आकार समान है या नहीं। |
| [implicit operator](../../aspose.drawing/rectanglef/op_implicit/) | निर्दिष्ट Rectangle संरचना को RectangleF संरचना में परिवर्तित करता है। |
| [operator !=](../../aspose.drawing/rectanglef/op_inequality/) | परीक्षण करता है कि दो RectangleF संरचनाओं का स्थान या आकार अलग है या नहीं। |

## Fields

| नाम | विवरण |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectanglef/empty/) | RectangleF वर्ग का एक उदाहरण दर्शाता है जिसमें उसके सदस्य प्रारंभ नहीं किए गए हैं। |

### संबंधित देखें

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


