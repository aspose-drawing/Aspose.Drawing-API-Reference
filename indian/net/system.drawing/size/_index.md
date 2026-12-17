---
title: "Struct Size"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "System.Drawing.Size struct. आमतौर पर एक आयत की चौड़ाई और ऊँचाई का क्रमबद्ध पूर्णांक युग्म संग्रहीत करता है।"
type: docs
weight: 1040
url: /hi/net/system.drawing/size/
---
## Size structure

पूर्णांकों की क्रमबद्ध जोड़ी संग्रहीत करता है, आमतौर पर आयत की चौड़ाई और ऊँचाई।

```csharp
public struct Size : IEquatable<Size>
```

## निर्माता

| नाम | विवरण |
| --- | --- |
| [Size](size/#constructor_1)(Point) | निर्दिष्ट Point से `Size` struct का एक नया उदाहरण आरंभ करता है। |
| [Size](size/#constructor)(int, int) | निर्दिष्ट आयामों से `Size` struct का एक नया उदाहरण आरंभ करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [Height](../../system.drawing/size/height/) { get; set; } | इस Size का ऊर्ध्वाधर घटक प्राप्त करता है या सेट करता है। |
| [IsEmpty](../../system.drawing/size/isempty/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि इस Size की चौड़ाई और ऊँचाई 0 है या नहीं। |
| [Width](../../system.drawing/size/width/) { get; set; } | इस Size का क्षैतिज घटक प्राप्त करता है या सेट करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| static [Add](../../system.drawing/size/add/)(Size, Size) | एक Size संरचना की चौड़ाई और ऊँचाई को दूसरी Size संरचना की चौड़ाई और ऊँचाई में जोड़ता है। |
| static [Ceiling](../../system.drawing/size/ceiling/)(SizeF) | निर्दिष्ट SizeF संरचना को Size संरचना में परिवर्तित करता है, Size संरचना के मानों को अगले बड़े पूर्णांक मान तक गोल करके। |
| static [Round](../../system.drawing/size/round/)(SizeF) | निर्दिष्ट SizeF संरचना को Size संरचना में परिवर्तित करता है, SizeF संरचना के मानों को निकटतम पूर्णांक मान तक गोल करके। |
| static [Subtract](../../system.drawing/size/subtract/)(Size, Size) | एक Size संरचना की चौड़ाई और ऊँचाई को दूसरी Size संरचना की चौड़ाई और ऊँचाई से घटाता है। |
| static [Truncate](../../system.drawing/size/truncate/)(SizeF) | निर्दिष्ट SizeF संरचना को Size संरचना में परिवर्तित करता है, SizeF संरचना के मानों को अगले निचले पूर्णांक मान तक काटकर। |
| override [Equals](../../system.drawing/size/equals/#equals_1)(object) | जाँचता है कि क्या निर्दिष्ट वस्तु इस Size के समान आयामों वाला Size है। |
| [Equals](../../system.drawing/size/equals/#equals)(Size) | जाँचता है कि क्या अन्य `Size` संरचना का आकार इस `Size` संरचना के समान है। |
| override [GetHashCode](../../system.drawing/size/gethashcode/)() | इस Size संरचना के लिए एक हैश कोड लौटाता है। |
| override [ToString](../../system.drawing/size/tostring/)() | इस `Size` के गुणों को मानव-पठनीय स्ट्रिंग में परिवर्तित करता है। |
| [operator +](../../system.drawing/size/op_addition/) | एक Size संरचना की चौड़ाई और ऊँचाई को दूसरी Size संरचना की चौड़ाई और ऊँचाई में जोड़ता है। |
| [operator /](../../system.drawing/size/op_division/#op_division) | `Size` को एक Int32 से विभाजित करता है और `Size` उत्पन्न करता है। (2 ऑपरेटर्स) |
| [operator ==](../../system.drawing/size/op_equality/) | जाँचता है कि क्या दो Size संरचनाएँ समान हैं। |
| [explicit operator](../../system.drawing/size/op_explicit/) | निर्दिष्ट Size को एक Point में परिवर्तित करता है। |
| [implicit operator](../../system.drawing/size/op_implicit/) | निर्दिष्ट Size को SizeF में परिवर्तित करता है। |
| [operator !=](../../system.drawing/size/op_inequality/) | जाँचता है कि क्या दो Size संरचनाएँ अलग हैं। |
| [operator *](../../system.drawing/size/op_multiply/#op_multiply) | `Size` को एक Int32 से गुणा करता है और `Size` उत्पन्न करता है। (4 ऑपरेटर्स) |
| [operator -](../../system.drawing/size/op_subtraction/) | एक Size संरचना की चौड़ाई और ऊँचाई को दूसरी Size संरचना की चौड़ाई और ऊँचाई से घटाता है। |

## Fields

| नाम | विवरण |
| --- | --- |
| static readonly [Empty](../../system.drawing/size/empty/) | एक Size संरचना प्राप्त करता है जिसकी Height और Width मान 0 है। |

### संबंधित देखें

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


