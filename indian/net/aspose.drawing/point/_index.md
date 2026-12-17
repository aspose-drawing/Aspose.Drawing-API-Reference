---
title: "स्ट्रक्ट Point"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Aspose.Drawing.Point स्ट्रक्ट। पूर्णांक x और y निर्देशांक की क्रमबद्ध जोड़ी का प्रतिनिधित्व करता है जो द्वि‑आयामी तल में एक बिंदु को परिभाषित करती है।"
type: docs
weight: 900
url: /hi/net/aspose.drawing/point/
---
## Point structure

पूर्णांक x और y निर्देशांक की क्रमबद्ध जोड़ी का प्रतिनिधित्व करता है जो दो-आयामी तल में एक बिंदु को परिभाषित करती है।

```csharp
public struct Point : IEquatable<Point>
```

## निर्माता

| नाम | विवरण |
| --- | --- |
| [Point](point/#constructor_1)(int) | `Point` स्ट्रक्ट का एक नया इंस्टेंस इन्टिजर मान द्वारा निर्दिष्ट निर्देशांक का उपयोग करके इनिशियलाइज़ करता है। |
| [Point](point/#constructor)(Size) | `Point` स्ट्रक्ट का एक नया इंस्टेंस एक [`Size`](../size/) से इनिशियलाइज़ करता है। |
| [Point](point/#constructor_2)(int, int) | `Point` स्ट्रक्ट का एक नया इंस्टेंस निर्दिष्ट निर्देशांक के साथ इनिशियलाइज़ करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [IsEmpty](../../aspose.drawing/point/isempty/) { get; } | यह मान प्राप्त करता है जो दर्शाता है कि यह this Point खाली है या नहीं। |
| [X](../../aspose.drawing/point/x/) { get; set; } | इस Point के x-निर्देशांक को प्राप्त करता है या सेट करता है। |
| [Y](../../aspose.drawing/point/y/) { get; set; } | इस Point की y-निर्देशांक को प्राप्त करता है या सेट करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| static [Add](../../aspose.drawing/point/add/)(Point, Size) | निर्दिष्ट Size को निर्दिष्ट Point में जोड़ता है। |
| static [Ceiling](../../aspose.drawing/point/ceiling/)(PointF) | सभी निर्देशांक पर ceiling ऑपरेशन करके एक [`PointF`](../pointf/) को `Point` में परिवर्तित करता है। |
| static [Round](../../aspose.drawing/point/round/)(PointF) | Point मानों को निकटतम पूर्णांक तक गोल करके निर्दिष्ट PointF को Point ऑब्जेक्ट में परिवर्तित करता है। |
| static [Subtract](../../aspose.drawing/point/subtract/)(Point, Size) | दिए गए [`Size`](../size/) के नकारात्मक द्वारा एक `Point` को स्थानांतरित करता है। |
| static [Truncate](../../aspose.drawing/point/truncate/)(PointF) | सभी निर्देशांक पर truncate ऑपरेशन करके एक PointF को Point में परिवर्तित करता है। |
| override [Equals](../../aspose.drawing/point/equals/#equals_1)(object) | निर्दिष्ट ऑब्जेक्ट के समान निर्देशांक इस Point में हैं या नहीं, यह निर्दिष्ट करता है। |
| [Equals](../../aspose.drawing/point/equals/#equals)(Point) | जाँचता है कि अन्य `Point` संरचना का स्थान इस `Point` संरचना के समान है या नहीं। |
| override [GetHashCode](../../aspose.drawing/point/gethashcode/)() | इस Point के लिए एक हैश कोड लौटाता है। |
| [Offset](../../aspose.drawing/point/offset/#offset)(Point) | निर्दिष्ट Point द्वारा इस Point को स्थानांतरित करता है। |
| [Offset](../../aspose.drawing/point/offset/#offset_1)(int, int) | निर्दिष्ट मात्रा द्वारा इस Point को स्थानांतरित करता है। |
| override [ToString](../../aspose.drawing/point/tostring/)() | इस `Point` के गुणों को मानव-पठनीय स्ट्रिंग में परिवर्तित करता है। |
| [operator +](../../aspose.drawing/point/op_addition/) | दिए गए [`Size`](../size/) द्वारा एक `Point` को स्थानांतरित करता है। |
| [operator ==](../../aspose.drawing/point/op_equality/) | दो Point ऑब्जेक्ट्स की तुलना करता है। परिणाम यह निर्दिष्ट करता है कि दो Point ऑब्जेक्ट्स की X और Y प्रॉपर्टी मान समान हैं या नहीं। |
| [explicit operator](../../aspose.drawing/point/op_explicit/) | निर्दिष्ट `Point` के निर्देशांक के साथ एक [`Size`](../size/) बनाता है। |
| [implicit operator](../../aspose.drawing/point/op_implicit/) | निर्दिष्ट Point संरचना को PointF संरचना में परिवर्तित करता है। |
| [operator !=](../../aspose.drawing/point/op_inequality/) | दो Point ऑब्जेक्ट्स की तुलना करता है। परिणाम यह निर्दिष्ट करता है कि दो Point ऑब्जेक्ट्स की X या Y प्रॉपर्टी मान असमान हैं या नहीं। |
| [operator -](../../aspose.drawing/point/op_subtraction/) | दिए गए [`Size`](../size/) के नकारात्मक द्वारा एक `Point` को स्थानांतरित करता है। |

## Fields

| नाम | विवरण |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/point/empty/) | एक Point को दर्शाता है जिसकी X और Y मान शून्य पर सेट हैं। |

### संबंधित देखें

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


