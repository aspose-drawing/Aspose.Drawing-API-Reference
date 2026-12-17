---
title: "Struct Rectangle"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Aspose.Drawing.Rectangle स्ट्रक्ट। यह चार पूर्णांक का सेट संग्रहीत करता है जो एक आयत की स्थिति और आकार को दर्शाते हैं।"
type: docs
weight: 1000
url: /hi/net/aspose.drawing/rectangle/
---
## Rectangle structure

चार पूर्णांकों का एक सेट संग्रहीत करता है जो आयत की स्थिति और आकार को दर्शाते हैं।

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## निर्माता

| नाम | विवरण |
| --- | --- |
| [Rectangle](rectangle/#constructor)(Point, Size) | निर्दिष्ट स्थान और आकार के साथ `Rectangle` struct की नई इंस्टेंस को इनिशियलाइज़ करता है। |
| [Rectangle](rectangle/#constructor_1)(int, int, int, int) | निर्दिष्ट स्थान और आकार के साथ Rectangle संरचना का एक नया उदाहरण प्रारंभ करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [Bottom](../../aspose.drawing/rectangle/bottom/) { get; } | इस Rectangle संरचना के Y और Height गुण मानों के योग का y-निर्देशांक प्राप्त करता है। |
| [Height](../../aspose.drawing/rectangle/height/) { get; set; } | इस Rectangle संरचना की ऊँचाई को प्राप्त करता है या सेट करता है। |
| [IsEmpty](../../aspose.drawing/rectangle/isempty/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि इस `Rectangle` की सभी संख्यात्मक गुणों के मान शून्य हैं। |
| [Left](../../aspose.drawing/rectangle/left/) { get; } | इस Rectangle संरचना के बाएँ किनारे का x-निर्देशांक प्राप्त करता है। |
| [Location](../../aspose.drawing/rectangle/location/) { get; set; } | इस Rectangle संरचना के ऊपरी-बाएँ कोने के निर्देशांक को प्राप्त करता है या सेट करता है। |
| [Right](../../aspose.drawing/rectangle/right/) { get; } | इस Rectangle संरचना के X और Width गुण मानों के योग का x-निर्देशांक प्राप्त करता है। |
| [Size](../../aspose.drawing/rectangle/size/) { get; set; } | इस Rectangle का आकार प्राप्त करता है या सेट करता है। |
| [Top](../../aspose.drawing/rectangle/top/) { get; } | इस Rectangle संरचना के शीर्ष किनारे का y-निर्देशांक प्राप्त करता है। |
| [Width](../../aspose.drawing/rectangle/width/) { get; set; } | इस Rectangle संरचना की चौड़ाई प्राप्त करता है या सेट करता है। |
| [X](../../aspose.drawing/rectangle/x/) { get; set; } | इस Rectangle संरचना के ऊपरी-बाएँ कोने का x-निर्देशांक प्राप्त करता है या सेट करता है। |
| [Y](../../aspose.drawing/rectangle/y/) { get; set; } | इस Rectangle संरचना के ऊपरी-बाएँ कोने का y-निर्देशांक प्राप्त करता है या सेट करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| static [Ceiling](../../aspose.drawing/rectangle/ceiling/)(RectangleF) | निर्दिष्ट RectangleF संरचना को Rectangle संरचना में बदलता है, RectangleF मानों को अगले बड़े पूर्णांक में गोल करके। |
| static [FromLTRB](../../aspose.drawing/rectangle/fromltrb/)(int, int, int, int) | निर्दिष्ट किनारे स्थानों के साथ एक Rectangle संरचना बनाता है। |
| static [Inflate](../../aspose.drawing/rectangle/inflate/)(Rectangle, int, int) | निर्दिष्ट मात्रा से विस्तारित `Rectangle` बनाता है। |
| static [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle, Rectangle) | दो अन्य Rectangle संरचनाओं के प्रतिच्छेदन को दर्शाने वाली तीसरी Rectangle संरचना लौटाता है। यदि कोई प्रतिच्छेदन नहीं है, तो एक खाली Rectangle लौटाया जाता है। |
| static [Round](../../aspose.drawing/rectangle/round/)(RectangleF) | निर्दिष्ट RectangleF को Rectangle में बदलता है, RectangleF मानों को निकटतम पूर्णांक में गोल करके। |
| static [Truncate](../../aspose.drawing/rectangle/truncate/)(RectangleF) | निर्दिष्ट RectangleF को Rectangle में बदलता है, RectangleF मानों को काटकर। |
| static [Union](../../aspose.drawing/rectangle/union/)(Rectangle, Rectangle) | दो Rectangle संरचनाओं के संघ को सम्मिलित करने वाली एक Rectangle संरचना प्राप्त करता है। |
| [Contains](../../aspose.drawing/rectangle/contains/#contains)(Point) | निर्दिष्ट बिंदु इस Rectangle संरचना के भीतर स्थित है या नहीं निर्धारित करता है। |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_1)(Rectangle) | निर्धारित करता है कि *rect* द्वारा दर्शाया गया आयताकार क्षेत्र पूरी तरह से इस `Rectangle` द्वारा दर्शाए गए आयताकार क्षेत्र के भीतर है या नहीं। |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_2)(int, int) | निर्दिष्ट बिंदु इस Rectangle संरचना के भीतर स्थित है या नहीं निर्धारित करता है। |
| override [Equals](../../aspose.drawing/rectangle/equals/#equals_1)(object) | जाँचता है कि obj इस Rectangle संरचना के समान स्थान और आकार वाला Rectangle संरचना है या नहीं। |
| [Equals](../../aspose.drawing/rectangle/equals/#equals)(Rectangle) | जाँचता है कि अन्य `Rectangle` संरचना का स्थान और आकार इस `Rectangle` संरचना के समान है या नहीं। |
| override [GetHashCode](../../aspose.drawing/rectangle/gethashcode/)() | इस Rectangle संरचना के लिए हैश कोड लौटाता है। हैश कोड के उपयोग के बारे में जानकारी के लिए, GetHashCode देखें। |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate)(Size) | इस Rectangle को निर्दिष्ट मात्रा से बड़ा करता है। |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate_1)(int, int) | इस Rectangle को निर्दिष्ट मात्रा से बड़ा करता है। |
| [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle) | इस Rectangle को स्वयं और निर्दिष्ट Rectangle के प्रतिच्छेदन से बदलता है। |
| [IntersectsWith](../../aspose.drawing/rectangle/intersectswith/)(Rectangle) | निर्धारित करता है कि यह आयत *rect* के साथ प्रतिच्छेद करता है या नहीं। |
| [Offset](../../aspose.drawing/rectangle/offset/#offset)(Point) | निर्दिष्ट मात्रा से इस आयत का स्थान समायोजित करता है। |
| [Offset](../../aspose.drawing/rectangle/offset/#offset_1)(int, int) | निर्दिष्ट मात्रा से इस आयत का स्थान समायोजित करता है। |
| override [ToString](../../aspose.drawing/rectangle/tostring/)() | इस `Rectangle` के गुणों को मानव-पठनीय स्ट्रिंग में बदलता है। |
| [operator ==](../../aspose.drawing/rectangle/op_equality/) | जाँचता है कि दो Rectangle संरचनाओं का स्थान और आकार समान है या नहीं। |
| [operator !=](../../aspose.drawing/rectangle/op_inequality/) | जाँचता है कि दो Rectangle संरचनाओं का स्थान या आकार अलग है या नहीं। |

## Fields

| नाम | विवरण |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectangle/empty/) | एक Rectangle संरचना को दर्शाता है जिसकी गुण अनिर्धारित रहे हैं। |

### संबंधित देखें

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


