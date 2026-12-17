---
title: "GraphicsPath.AddCurve"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "GraphicsPath मेथड। वर्तमान फ़िगर में एक स्प्लाइन कर्व जोड़ता है। एक कार्डिनल स्प्लाइन कर्व का उपयोग किया जाता है क्योंकि कर्व एरे के प्रत्येक बिंदु से होकर गुजरता है।"
type: docs
weight: 110
url: /hi/net/aspose.drawing.drawing2d/graphicspath/addcurve/
---
## AddCurve(Point[]) {#addcurve_3}

वर्तमान आकृति में एक स्प्लाइन वक्र जोड़ता है। एक कार्डिनल स्प्लाइन वक्र का उपयोग किया जाता है क्योंकि यह वक्र एरे के प्रत्येक बिंदु से होकर गुजरता है।

```csharp
public void AddCurve(Point[] points)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| बिंदु | Point[] | एक Point संरचनाओं का एरे जो कर्व को परिभाषित करने वाले बिंदुओं को दर्शाता है। |

### संबंधित देखें

* struct [Point](../../../aspose.drawing/point/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[]) {#addcurve}

वर्तमान आकृति में एक स्प्लाइन वक्र जोड़ता है। एक कार्डिनल स्प्लाइन वक्र का उपयोग किया जाता है क्योंकि यह वक्र एरे के प्रत्येक बिंदु से होकर गुजरता है।

```csharp
public void AddCurve(PointF[] points)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| बिंदु | PointF[] | एक एरे जिसमें PointF संरचनाएँ होती हैं जो वक्र को परिभाषित करने वाले बिंदुओं का प्रतिनिधित्व करती हैं। |

### संबंधित देखें

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], float) {#addcurve_2}

वर्तमान आकृति में एक स्प्लाइन वक्र जोड़ता है।

```csharp
public void AddCurve(PointF[] points, float tension)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| बिंदु | PointF[] | एक एरे जिसमें PointF संरचनाएँ होती हैं जो वक्र को परिभाषित करने वाले बिंदुओं का प्रतिनिधित्व करती हैं। |
| तनाव | Single | एक मान जो नियंत्रक बिंदुओं के बीच वक्र के मुड़ने की मात्रा निर्दिष्ट करता है। 1 से बड़े मान अप्रत्याशित परिणाम उत्पन्न करते हैं। |

### संबंधित देखें

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], int, int, float) {#addcurve_1}

वर्तमान आकृति में एक स्प्लाइन वक्र जोड़ता है।

```csharp
public void AddCurve(PointF[] points, int offset, int numberOfSegments, float tension)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| बिंदु | PointF[] | एक एरे जिसमें PointF संरचनाएँ होती हैं जो वक्र को परिभाषित करने वाले बिंदुओं का प्रतिनिधित्व करती हैं। |
| offset | Int32 | *points* एरे में उस तत्व का सूचकांक जो वक्र में पहला बिंदु के रूप में उपयोग किया जाता है। |
| numberOfSegments | Int32 | वक्र को खींचने के लिए उपयोग किए जाने वाले खंडों की संख्या। एक खंड को दो बिंदुओं को जोड़ने वाली रेखा के रूप में समझा जा सकता है। |
| तनाव | Single | एक मान जो नियंत्रक बिंदुओं के बीच वक्र के मुड़ने की मात्रा निर्दिष्ट करता है। 1 से बड़े मान अप्रत्याशित परिणाम उत्पन्न करते हैं। |

### संबंधित देखें

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


