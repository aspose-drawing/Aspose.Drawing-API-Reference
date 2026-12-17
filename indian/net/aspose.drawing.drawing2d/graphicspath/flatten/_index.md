---
title: "GraphicsPath.Flatten"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "GraphicsPath मेथड। इस पथ में प्रत्येक वक्र को जुड़े हुए रेखा खंडों की श्रृंखला में परिवर्तित करता है।"
type: docs
weight: 250
url: /hi/net/aspose.drawing.drawing2d/graphicspath/flatten/
---
## Flatten() {#flatten}

इस पथ में प्रत्येक वक्र को जुड़े हुए रेखा खंडों की श्रृंखला में बदलता है।

```csharp
public void Flatten()
```

### संबंधित देखें

* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix) {#flatten_1}

निर्दिष्ट ट्रांसफ़ॉर्म लागू करता है और फिर इस GraphicsPath में प्रत्येक वक्र को बदलता है।

```csharp
public void Flatten(Matrix matrix)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| matrix | Matrix | Flatten करने से पहले इस GraphicsPath को रूपांतरित करने के लिए उपयोग किया जाने वाला Matrix। |

### संबंधित देखें

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix, float) {#flatten_2}

इस GraphicsPath में प्रत्येक वक्र को जुड़े हुए रेखा खंडों की श्रृंखला में बदलता है।

```csharp
public void Flatten(Matrix matrix, float flatness)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| matrix | Matrix | Flatten करने से पहले इस GraphicsPath को रूपांतरित करने के लिए उपयोग किया जाने वाला Matrix। |
| flatness | Single | वक्र और उसके फ्लैटेड अनुमान के बीच अधिकतम अनुमत त्रुटि निर्दिष्ट करता है। डिफ़ॉल्ट मान 0.25 है। फ्लैटनैस मान को कम करने से अनुमान में रेखा खंडों की संख्या बढ़ जाएगी। |

### संबंधित देखें

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


