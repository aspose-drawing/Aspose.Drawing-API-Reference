---
title: "क्लास PathGradientBrush"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Aspose.Drawing.Drawing2D.PathGradientBrush क्लास। यह एक ब्रश ऑब्जेक्ट को संलग्न करता है जो एक GraphicsPath ऑब्जेक्ट के अंदरूनी भाग को ग्रेडिएंट से भरता है। यह क्लास विरासत में नहीं ली जा सकती।"
type: docs
weight: 360
url: /hi/net/aspose.drawing.drawing2d/pathgradientbrush/
---
## PathGradientBrush class

एक Brush ऑब्जेक्ट को संलग्न करता है जो GraphicsPath ऑब्जेक्ट के अंदरूनी हिस्से को ग्रेडिएंट से भरता है। यह क्लास विरासत में नहीं ली जा सकती।

```csharp
public sealed class PathGradientBrush : Brush
```

## निर्माता

| नाम | विवरण |
| --- | --- |
| [PathGradientBrush](pathgradientbrush/#constructor)(GraphicsPath) | निर्दिष्ट पथ के साथ `PathGradientBrush` क्लास का एक नया इंस्टेंस प्रारंभ करता है। |
| [PathGradientBrush](pathgradientbrush/#constructor_1)(PointF[]) | निर्दिष्ट बिंदुओं के साथ `PathGradientBrush` क्लास का एक नया इंस्टेंस प्रारंभ करता है। |
| [PathGradientBrush](pathgradientbrush/#constructor_3)(Point[]) | निर्दिष्ट बिंदुओं के साथ `PathGradientBrush` क्लास का एक नया इंस्टेंस प्रारंभ करता है। |
| [PathGradientBrush](pathgradientbrush/#constructor_2)(PointF[], WrapMode) | निर्दिष्ट बिंदुओं और रैप मोड के साथ `PathGradientBrush` क्लास का एक नया इंस्टेंस प्रारंभ करता है। |
| [PathGradientBrush](pathgradientbrush/#constructor_4)(Point[], WrapMode) | निर्दिष्ट बिंदुओं और रैप मोड के साथ `PathGradientBrush` क्लास का एक नया इंस्टेंस प्रारंभ करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [Blend](../../aspose.drawing.drawing2d/pathgradientbrush/blend/) { get; set; } | ग्रेडिएंट के लिए एक कस्टम फॉलऑफ़ को परिभाषित करने वाले स्थितियों और कारकों को निर्दिष्ट करने वाले Blend को प्राप्त करता है या सेट करता है। |
| [CenterColor](../../aspose.drawing.drawing2d/pathgradientbrush/centercolor/) { get; set; } | पथ ग्रेडिएंट के केंद्र पर रंग प्राप्त करता है या सेट करता है। |
| [CenterPoint](../../aspose.drawing.drawing2d/pathgradientbrush/centerpoint/) { get; set; } | पथ ग्रेडिएंट के केंद्र बिंदु को प्राप्त करता है या सेट करता है। |
| [FocusScales](../../aspose.drawing.drawing2d/pathgradientbrush/focusscales/) { get; set; } | ग्रेडिएंट फॉलऑफ़ के लिए फोकस बिंदु को प्राप्त करता है या सेट करता है। |
| [InterpolationColors](../../aspose.drawing.drawing2d/pathgradientbrush/interpolationcolors/) { get; set; } | एक बहु‑रंगी रैखिक ग्रेडिएंट को परिभाषित करने वाले ColorBlend को प्राप्त करता है या सेट करता है। |
| [Rectangle](../../aspose.drawing.drawing2d/pathgradientbrush/rectangle/) { get; } | इस PathGradientBrush के लिए एक बाउंडिंग आयत प्राप्त करता है। |
| [SurroundColors](../../aspose.drawing.drawing2d/pathgradientbrush/surroundcolors/) { get; set; } | उस रंगों की एक एरे प्राप्त करता या सेट करता है जो इस PathGradientBrush द्वारा भरे गए पथ के बिंदुओं से मेल खाते हैं। |
| [Transform](../../aspose.drawing.drawing2d/pathgradientbrush/transform/) { get; set; } | इस PathGradientBrush के लिए स्थानीय ज्यामितीय रूपांतरण निर्धारित करने वाले मैट्रिक्स की एक कॉपी प्राप्त करता या सेट करता है। |
| [WrapMode](../../aspose.drawing.drawing2d/pathgradientbrush/wrapmode/) { get; set; } | इस PathGradientBrush के लिए रैप मोड दर्शाने वाला WrapMode प्राप्त करता या सेट करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| override [Clone](../../aspose.drawing.drawing2d/pathgradientbrush/clone/)() | इस PathGradientBrush की एक सटीक कॉपी बनाता है। |
| [Dispose](../../aspose.drawing/brush/dispose/)() | इस Brush वस्तु द्वारा उपयोग किए गए सभी संसाधनों को मुक्त करता है। |
| [MultiplyTransform](../../aspose.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform)(Matrix) | ब्रश के ट्रांसफ़ॉर्मेशन मैट्रिक्स को ब्रश के ट्रांसफ़ॉर्मेशन मैट्रिक्स को दूसरे मैट्रिक्स से गुणा करके प्राप्त उत्पाद से अपडेट करता है। |
| [MultiplyTransform](../../aspose.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | ब्रश के ट्रांसफ़ॉर्मेशन मैट्रिक्स को ब्रश के ट्रांसफ़ॉर्मेशन मैट्रिक्स को दूसरे मैट्रिक्स से गुणा करके प्राप्त उत्पाद से अपडेट करता है। |
| [ResetTransform](../../aspose.drawing.drawing2d/pathgradientbrush/resettransform/)() | Transform प्रॉपर्टी को पहचान (identity) पर रीसेट करता है। |
| [RotateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform)(float) | स्थानीय ज्यामितीय रूपांतरण को निर्दिष्ट मात्रा से घुमाता है। यह विधि घूर्णन को रूपांतरण के पहले जोड़ती है। |
| [RotateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | निर्दिष्ट क्रम में निर्दिष्ट मात्रा द्वारा स्थानीय ज्यामितीय रूपांतरण को घुमाता है। |
| [ScaleTransform](../../aspose.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform)(float, float) | स्थानीय ज्यामितीय रूपांतरण को निर्दिष्ट मानों द्वारा स्केल करता है। यह विधि स्केलिंग मैट्रिक्स को रूपांतरण के पहले जोड़ती है। |
| [ScaleTransform](../../aspose.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | निर्दिष्ट क्रम में निर्दिष्ट मात्रा द्वारा स्थानीय ज्यामितीय रूपांतरण को स्केल करता है। |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | एक ग्रेडिएंट बनाता है जिसमें केंद्र रंग और एक आसपास के रंग तक रैखिक फॉलऑफ़ होता है। |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | एक ग्रेडिएंट बनाता है जिसमें केंद्र रंग और प्रत्येक आसपास के रंग तक एक रैखिक गिरावट होती है। |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape)(float) | एक ग्रेडिएंट ब्रश बनाता है जो पथ के केंद्र से शुरू होकर पथ की सीमा तक रंग बदलता है। एक रंग से दूसरे रंग में परिवर्तन बेल-आकार की वक्र पर आधारित है। |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | एक ग्रेडिएंट ब्रश बनाता है जो पथ के केंद्र से शुरू होकर पथ की सीमा तक रंग बदलता है। एक रंग से दूसरे रंग में परिवर्तन बेल-आकार की वक्र पर आधारित है। |
| [TranslateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform)(float, float) | निर्दिष्ट अनुवाद को स्थानीय ज्यामितीय ट्रांसफ़ॉर्म पर लागू करता है। यह मेथड अनुवाद को ट्रांसफ़ॉर्म के पहले जोड़ता है। |
| [TranslateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | निर्दिष्ट क्रम में स्थानीय ज्यामितीय ट्रांसफ़ॉर्म पर निर्दिष्ट अनुवाद लागू करता है। |

### संबंधित देखें

* class [Brush](../../aspose.drawing/brush/)
* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


