---
title: "GraphicsPath.Widen"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "GraphicsPath मेथड। पथ में एक अतिरिक्त रूपरेखा जोड़ता है।"
type: docs
weight: 360
url: /hi/net/aspose.drawing.drawing2d/graphicspath/widen/
---
## Widen(Pen) {#widen}

पथ में एक अतिरिक्त रूपरेखा जोड़ता है।

```csharp
public void Widen(Pen pen)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| पेन | पेन | एक Pen जो पथ की मूल रूपरेखा और इस मेथड द्वारा बनाई गई नई रूपरेखा के बीच की चौड़ाई निर्दिष्ट करता है। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| NotImplementedException | विधि लागू नहीं की गई है। |

### संबंधित देखें

* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix) {#widen_1}

GraphicsPath में एक अतिरिक्त रूपरेखा जोड़ता है।

```csharp
public void Widen(Pen pen, Matrix matrix)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| पेन | पेन | एक Pen जो पथ की मूल रूपरेखा और इस मेथड द्वारा बनाई गई नई रूपरेखा के बीच की चौड़ाई निर्दिष्ट करता है। |
| matrix | Matrix | एक Matrix जो विस्तारित करने से पहले पथ पर लागू करने के लिए परिवर्तन निर्दिष्ट करता है। |

### संबंधित देखें

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix, float) {#widen_2}

इस GraphicsPath को उन वक्रों से बदलता है जो उस क्षेत्र को घेरते हैं जो निर्दिष्ट पेन द्वारा इस पथ को चित्रित करने पर भरा जाता है।

```csharp
public void Widen(Pen pen, Matrix matrix, float flatness)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| पेन | पेन | एक Pen जो पथ की मूल रूपरेखा और इस मेथड द्वारा बनाई गई नई रूपरेखा के बीच की चौड़ाई निर्दिष्ट करता है। |
| matrix | Matrix | एक Matrix जो विस्तारित करने से पहले पथ पर लागू करने के लिए परिवर्तन निर्दिष्ट करता है। |
| flatness | Single | एक मान जो वक्रों के लिए flatness निर्दिष्ट करता है। |

## टिप्पणियाँ

MS System.Drawing कार्यान्वयन Widen() के भीतर Flatten() को कॉल करता है या वही एल्गोरिदम उपयोग करता है। Aspose.Drawing कार्यान्वयन Skia एल्गोरिदम का उपयोग करता है बिना वक्रों को रेखा खंडों में बदलें। यह `flatness` पैरामीटर को अनदेखा करता है।

### संबंधित देखें

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


