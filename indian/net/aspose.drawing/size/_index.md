---
title: "Struct Size"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Aspose.Drawing.Size स्ट्रक्ट. यह पूर्णांकों की एक क्रमबद्ध जोड़ी संग्रहीत करता है, आमतौर पर एक आयत की चौड़ाई और ऊँचाई"
type: docs
weight: 1040
url: /hi/net/aspose.drawing/size/
---
## Size structure

पूर्णांकों की क्रमबद्ध जोड़ी संग्रहीत करता है, आमतौर पर आयत की चौड़ाई और ऊँचाई।

```csharp
public struct Size : IEquatable<Size>
```

## निर्माता

| नाम | विवरण |
| --- | --- |
| [Size](size/#constructor)(Point) | निर्दिष्ट Point से `Size` struct का एक नया उदाहरण आरंभ करता है। |
| [Size](size/#constructor_1)(int, int) | निर्दिष्ट आयामों से `Size` struct का एक नया उदाहरण आरंभ करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [Height](../../aspose.drawing/size/height/) { get; set; } | इस Size का ऊर्ध्वाधर घटक प्राप्त करता है या सेट करता है। |
| [IsEmpty](../../aspose.drawing/size/isempty/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि इस Size की चौड़ाई और ऊँचाई 0 है या नहीं। |
| [Width](../../aspose.drawing/size/width/) { get; set; } | इस Size का क्षैतिज घटक प्राप्त करता है या सेट करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| static [Add](../../aspose.drawing/size/add/)(Size, Size) | एक Size संरचना की चौड़ाई और ऊँचाई को दूसरी Size संरचना की चौड़ाई और ऊँचाई में जोड़ता है। |
| static [Ceiling](../../aspose.drawing/size/ceiling/)(SizeF) | निर्दिष्ट SizeF संरचना को Size संरचना में परिवर्तित करता है, Size संरचना के मानों को अगले बड़े पूर्णांक मान तक गोल करके। |
| static [Round](../../aspose.drawing/size/round/)(SizeF) | निर्दिष्ट SizeF संरचना को Size संरचना में परिवर्तित करता है, SizeF संरचना के मानों को निकटतम पूर्णांक मान तक गोल करके। |
| static [Subtract](../../aspose.drawing/size/subtract/)(Size, Size) | एक Size संरचना की चौड़ाई और ऊँचाई को दूसरी Size संरचना की चौड़ाई और ऊँचाई से घटाता है। |
| static [Truncate](../../aspose.drawing/size/truncate/)(SizeF) | निर्दिष्ट SizeF संरचना को Size संरचना में परिवर्तित करता है, SizeF संरचना के मानों को अगले निचले पूर्णांक मान तक काटकर। |
| override [Equals](../../aspose.drawing/size/equals/#equals_1)(object) | जाँचता है कि क्या निर्दिष्ट वस्तु इस Size के समान आयामों वाला Size है। |
| [Equals](../../aspose.drawing/size/equals/#equals)(Size) | जाँचता है कि क्या अन्य `Size` संरचना का आकार इस `Size` संरचना के समान है। |
| override [GetHashCode](../../aspose.drawing/size/gethashcode/)() | इस Size संरचना के लिए एक हैश कोड लौटाता है। |
| override [ToString](../../aspose.drawing/size/tostring/)() | इस `Size` के गुणों को मानव-पठनीय स्ट्रिंग में परिवर्तित करता है। |
| [operator +](../../aspose.drawing/size/op_addition/) | एक Size संरचना की चौड़ाई और ऊँचाई को दूसरी Size संरचना की चौड़ाई और ऊँचाई में जोड़ता है। |
| [operator /](../../aspose.drawing/size/op_division/#op_division) | `Size` को एक Int32 से विभाजित करता है और `Size` उत्पन्न करता है। (2 ऑपरेटर्स) |
| [operator ==](../../aspose.drawing/size/op_equality/) | जाँचता है कि क्या दो Size संरचनाएँ समान हैं। |
| [explicit operator](../../aspose.drawing/size/op_explicit/) | निर्दिष्ट Size को एक Point में परिवर्तित करता है। |
| [implicit operator](../../aspose.drawing/size/op_implicit/) | निर्दिष्ट Size को SizeF में परिवर्तित करता है। |
| [operator !=](../../aspose.drawing/size/op_inequality/) | जाँचता है कि क्या दो Size संरचनाएँ अलग हैं। |
| [operator *](../../aspose.drawing/size/op_multiply/#op_multiply_1) | `Size` को एक Int32 से गुणा करता है और `Size` उत्पन्न करता है। (4 ऑपरेटर्स) |
| [operator -](../../aspose.drawing/size/op_subtraction/) | एक Size संरचना की चौड़ाई और ऊँचाई को दूसरी Size संरचना की चौड़ाई और ऊँचाई से घटाता है। |

## Fields

| नाम | विवरण |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/size/empty/) | एक Size संरचना प्राप्त करता है जिसकी Height और Width मान 0 है। |

### संबंधित देखें

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


