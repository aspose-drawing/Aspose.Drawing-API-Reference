---
title: "GraphicsPath.Warp"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "GraphicsPath मेथड। इस GraphicsPath पर आयत और समानांतर चतुर्भुज द्वारा परिभाषित वॉर्प ट्रांसफ़ॉर्म लागू करता है।"
type: docs
weight: 350
url: /hi/net/system.drawing.drawing2d/graphicspath/warp/
---
## Warp(PointF[], RectangleF) {#warp}

एक आयत और समानांतर चतुर्भुज द्वारा परिभाषित वॉर्प ट्रांसफ़ॉर्म इस [`GraphicsPath`](../) पर लागू करता है।

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| destPoints | PointF[] | एक PointF संरचनाओं की सरणी जो एक समानांतर चतुर्भुज को परिभाषित करती है, जिसमें *srcRect* द्वारा परिभाषित आयत को परिवर्तित किया जाता है। इस सरणी में तीन या चार तत्व हो सकते हैं। यदि सरणी में तीन तत्व हैं, तो समानांतर चतुर्भुज का निचला‑दायाँ कोना पहले तीन बिंदुओं से अनुमानित होता है। |
| srcRect | RectangleF | एक RectangleF जो उस आयत का प्रतिनिधित्व करता है जिसे *destPoints* द्वारा परिभाषित समानांतर चतुर्भुज में परिवर्तित किया जाता है। |

### संबंधित देखें

* struct [PointF](../../../system.drawing/pointf/)
* struct [RectangleF](../../../system.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [System.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing](../../../)

---

## Warp(PointF[], RectangleF, Matrix) {#warp_1}

एक आयत और समानांतर चतुर्भुज द्वारा परिभाषित वॉर्प ट्रांसफ़ॉर्म इस [`GraphicsPath`](../) पर लागू करता है।

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| destPoints | PointF[] | एक PointF संरचनाओं की सरणी जो एक समानांतर चतुर्भुज को परिभाषित करती है, जिसमें *srcRect* द्वारा परिभाषित आयत को परिवर्तित किया जाता है। इस सरणी में तीन या चार तत्व हो सकते हैं। यदि सरणी में तीन तत्व हैं, तो समानांतर चतुर्भुज का निचला‑दायाँ कोना पहले तीन बिंदुओं से अनुमानित होता है। |
| srcRect | RectangleF | एक RectangleF जो उस आयत का प्रतिनिधित्व करता है जिसे *destPoints* द्वारा परिभाषित समानांतर चतुर्भुज में परिवर्तित किया जाता है। |
| matrix | Matrix | एक [`Matrix`](../../matrix/) जो पथ पर लागू करने के लिए ज्यामितीय ट्रांसफ़ॉर्म निर्दिष्ट करता है। |

### संबंधित देखें

* struct [PointF](../../../system.drawing/pointf/)
* struct [RectangleF](../../../system.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [System.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode) {#warp_2}

एक आयत और समानांतर चतुर्भुज द्वारा परिभाषित वॉर्प ट्रांसफ़ॉर्म इस [`GraphicsPath`](../) पर लागू करता है।

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| destPoints | PointF[] | एक PointF संरचनाओं की सरणी जो एक समानांतर चतुर्भुज को परिभाषित करती है, जिसमें *srcRect* द्वारा परिभाषित आयत को परिवर्तित किया जाता है। इस सरणी में तीन या चार तत्व हो सकते हैं। यदि सरणी में तीन तत्व हैं, तो समानांतर चतुर्भुज का निचला‑दायाँ कोना पहले तीन बिंदुओं से अनुमानित होता है। |
| srcRect | RectangleF | एक RectangleF जो उस आयत का प्रतिनिधित्व करता है जिसे *destPoints* द्वारा परिभाषित समानांतर चतुर्भुज में परिवर्तित किया जाता है। |
| matrix | Matrix | एक [`Matrix`](../../matrix/) जो पथ पर लागू करने के लिए ज्यामितीय ट्रांसफ़ॉर्म निर्दिष्ट करता है। |
| warpMode | WarpMode | एक [`WarpMode`](../../warpmode/) एन्यूमरेशन जो निर्दिष्ट करता है कि यह वॉर्प ऑपरेशन परिप्रेक्ष्य मोड या द्विरैखिक मोड का उपयोग करता है या नहीं। |

### संबंधित देखें

* struct [PointF](../../../system.drawing/pointf/)
* struct [RectangleF](../../../system.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [System.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode, float) {#warp_3}

एक आयत और समानांतर चतुर्भुज द्वारा परिभाषित वॉर्प ट्रांसफ़ॉर्म इस [`GraphicsPath`](../) पर लागू करता है।

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode, 
    float flatness)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| destPoints | PointF[] | एक PointF संरचनाओं की सरणी जो एक समानांतर चतुर्भुज को परिभाषित करती है, जिसमें *srcRect* द्वारा परिभाषित आयत को परिवर्तित किया जाता है। इस सरणी में तीन या चार तत्व हो सकते हैं। यदि सरणी में तीन तत्व हैं, तो समानांतर चतुर्भुज का निचला‑दायाँ कोना पहले तीन बिंदुओं से अनुमानित होता है। |
| srcRect | RectangleF | एक RectangleF जो उस आयत का प्रतिनिधित्व करता है जिसे *destPoints* द्वारा परिभाषित समानांतर चतुर्भुज में परिवर्तित किया जाता है। |
| matrix | Matrix | एक [`Matrix`](../../matrix/) जो पथ पर लागू करने के लिए ज्यामितीय ट्रांसफ़ॉर्म निर्दिष्ट करता है। |
| warpMode | WarpMode | एक [`WarpMode`](../../warpmode/) एन्यूमरेशन जो निर्दिष्ट करता है कि यह वॉर्प ऑपरेशन परिप्रेक्ष्य मोड या द्विरैखिक मोड का उपयोग करता है या नहीं। |
| flatness | Single | 0 से 1 तक का मान जो निर्दिष्ट करता है कि परिणामी पथ कितना सपाट है। अधिक जानकारी के लिए, देखें [`Flatten`](../flatten/) मेथड्स। |

### संबंधित देखें

* struct [PointF](../../../system.drawing/pointf/)
* struct [RectangleF](../../../system.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [System.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing](../../../)


