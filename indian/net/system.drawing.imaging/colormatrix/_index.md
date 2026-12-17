---
title: "Class ColorMatrix"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "System.Drawing.Imaging.ColorMatrix class. यह एक 5 x 5 मैट्रिक्स को परिभाषित करता है जिसमें RGBA स्पेस के निर्देशांक होते हैं। ImageAttributes क्लास की कई विधियाँ रंग मैट्रिक्स का उपयोग करके छवि के रंगों को समायोजित करती हैं। इस क्लास को विरासत में नहीं लिया जा सकता।"
type: docs
weight: 630
url: /hi/net/system.drawing.imaging/colormatrix/
---
## ColorMatrix class

RGBA स्पेस के निर्देशांक शामिल करने वाला 5 x 5 मैट्रिक्स परिभाषित करता है। ImageAttributes क्लास की कई विधियाँ रंग मैट्रिक्स का उपयोग करके इमेज रंगों को समायोजित करती हैं। इस क्लास को विरासत में नहीं लिया जा सकता।

```csharp
public sealed class ColorMatrix
```

## निर्माता

| नाम | विवरण |
| --- | --- |
| [ColorMatrix](colormatrix/#constructor)() | `ColorMatrix` क्लास का एक नया इंस्टेंस प्रारंभ करता है। |
| [ColorMatrix](colormatrix/#constructor_1)(float[][]) | `ColorMatrix` क्लास का एक नया इंस्टेंस निर्दिष्ट मैट्रिक्स *newColorMatrix* के तत्वों का उपयोग करके प्रारंभ करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [Item](../../system.drawing.imaging/colormatrix/item/) { get; set; } | निर्दिष्ट पंक्ति और स्तंभ में ColorMatrix के तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix00](../../system.drawing.imaging/colormatrix/matrix00/) { get; set; } | इस ColorMatrix की 0 (शून्य) पंक्ति और 0 स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix01](../../system.drawing.imaging/colormatrix/matrix01/) { get; set; } | इस ColorMatrix की 0 (शून्य) पंक्ति और पहला स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix02](../../system.drawing.imaging/colormatrix/matrix02/) { get; set; } | इस ColorMatrix की 0 (शून्य) पंक्ति और दूसरा स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix03](../../system.drawing.imaging/colormatrix/matrix03/) { get; set; } | इस ColorMatrix की 0 (शून्य) पंक्ति और तीसरा स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix04](../../system.drawing.imaging/colormatrix/matrix04/) { get; set; } | इस ColorMatrix की 0 (शून्य) पंक्ति और चौथा स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix10](../../system.drawing.imaging/colormatrix/matrix10/) { get; set; } | इस ColorMatrix की पहली पंक्ति और 0 (शून्य) स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix11](../../system.drawing.imaging/colormatrix/matrix11/) { get; set; } | इस ColorMatrix की पहली पंक्ति और पहला स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix12](../../system.drawing.imaging/colormatrix/matrix12/) { get; set; } | इस ColorMatrix की पहली पंक्ति और दूसरा स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix13](../../system.drawing.imaging/colormatrix/matrix13/) { get; set; } | इस ColorMatrix की पहली पंक्ति और तीसरा स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix14](../../system.drawing.imaging/colormatrix/matrix14/) { get; set; } | इस ColorMatrix की पहली पंक्ति और चौथा स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix20](../../system.drawing.imaging/colormatrix/matrix20/) { get; set; } | इस ColorMatrix की दूसरी पंक्ति और 0 (शून्य) स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix21](../../system.drawing.imaging/colormatrix/matrix21/) { get; set; } | इस ColorMatrix की दूसरी पंक्ति और पहला स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix22](../../system.drawing.imaging/colormatrix/matrix22/) { get; set; } | इस ColorMatrix की दूसरी पंक्ति और दूसरा स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix23](../../system.drawing.imaging/colormatrix/matrix23/) { get; set; } | इस ColorMatrix की दूसरी पंक्ति और तीसरा स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix24](../../system.drawing.imaging/colormatrix/matrix24/) { get; set; } | इस ColorMatrix की दूसरी पंक्ति और चौथा स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix30](../../system.drawing.imaging/colormatrix/matrix30/) { get; set; } | इस ColorMatrix की तीसरी पंक्ति और 0 (शून्य) स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix31](../../system.drawing.imaging/colormatrix/matrix31/) { get; set; } | इस ColorMatrix की तीसरी पंक्ति और पहला स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix32](../../system.drawing.imaging/colormatrix/matrix32/) { get; set; } | इस ColorMatrix की तीसरी पंक्ति और दूसरा स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix33](../../system.drawing.imaging/colormatrix/matrix33/) { get; set; } | इस ColorMatrix की तीसरी पंक्ति और तीसरा स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix34](../../system.drawing.imaging/colormatrix/matrix34/) { get; set; } | इस ColorMatrix की तीसरी पंक्ति और चौथा स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix40](../../system.drawing.imaging/colormatrix/matrix40/) { get; set; } | इस ColorMatrix की चौथी पंक्ति और 0 (शून्य) स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix41](../../system.drawing.imaging/colormatrix/matrix41/) { get; set; } | इस T:.ColorMatrix की चौथी पंक्ति और पहला स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix42](../../system.drawing.imaging/colormatrix/matrix42/) { get; set; } | इस ColorMatrix की चौथी पंक्ति और दूसरा स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix43](../../system.drawing.imaging/colormatrix/matrix43/) { get; set; } | इस ColorMatrix की चौथी पंक्ति और तीसरा स्तंभ में तत्व को प्राप्त करता है या सेट करता है। |
| [Matrix44](../../system.drawing.imaging/colormatrix/matrix44/) { get; set; } | इस ColorMatrix की चौथी पंक्ति और चौथे कॉलम में तत्व को प्राप्त करता है या सेट करता है। |

### संबंधित देखें

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


