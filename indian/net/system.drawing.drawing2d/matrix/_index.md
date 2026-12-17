---
title: "क्लास Matrix"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "System.Drawing.Drawing2D.Matrix क्लास। एक 3x3 अफाइन मैट्रिक्स को संलग्न करता है जो एक ज्यामितीय रूपांतरण का प्रतिनिधित्व करता है। यह क्लास विरासत में नहीं ली जा सकती।"
type: docs
weight: 360
url: /hi/net/system.drawing.drawing2d/matrix/
---
## Matrix class

एक 3x3 अफाइन मैट्रिक्स को संलग्न करता है जो एक ज्यामितीय परिवर्तन का प्रतिनिधित्व करता है। इस क्लास को विरासत में नहीं लिया जा सकता।

```csharp
public sealed class Matrix : IDisposable
```

## निर्माता

| नाम | विवरण |
| --- | --- |
| [Matrix](matrix/#constructor)() | Matrix क्लास का एक नया इंस्टेंस पहचान मैट्रिक्स के रूप में आरंभ करता है। |
| [Matrix](matrix/#constructor_2)(Rectangle, Point[]) | `Matrix` क्लास का एक नया इंस्टेंस निर्दिष्ट आयत और बिंदुओं के एरे द्वारा परिभाषित ज्यामितीय रूपांतरण के लिए इनिशियलाइज़ करता है। |
| [Matrix](matrix/#constructor_3)(RectangleF, PointF[]) | `Matrix` क्लास का एक नया इंस्टेंस निर्दिष्ट आयत और बिंदुओं के एरे द्वारा परिभाषित ज्यामितीय रूपांतरण के लिए इनिशियलाइज़ करता है। |
| [Matrix](matrix/#constructor_1)(float, float, float, float, float, float) | Matrix क्लास का एक नया इंस्टेंस निर्दिष्ट तत्वों के साथ आरंभ करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [Elements](../../system.drawing.drawing2d/matrix/elements/) { get; } | इस मैट्रिक्स के तत्वों का प्रतिनिधित्व करने वाले फ्लोटिंग-पॉइंट मानों की एक एरे प्राप्त करता है। |
| [IsIdentity](../../system.drawing.drawing2d/matrix/isidentity/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि यह मैट्रिक्स पहचान मैट्रिक्स है या नहीं। |
| [IsInvertible](../../system.drawing.drawing2d/matrix/isinvertible/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि यह मैट्रिक्स उलटनीय है या नहीं। |
| [OffsetX](../../system.drawing.drawing2d/matrix/offsetx/) { get; } | इस Matrix का x translation मान (dx मान, या तीसरी पंक्ति और पहले कॉलम का तत्व) प्राप्त करता है। |
| [OffsetY](../../system.drawing.drawing2d/matrix/offsety/) { get; } | इस Matrix का y translation मान (`dy` मान, या तीसरी पंक्ति और दूसरे कॉलम का तत्व) प्राप्त करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [Clone](../../system.drawing.drawing2d/matrix/clone/)() | इस Matrix की एक सटीक प्रति बनाता है। |
| [Dispose](../../system.drawing.drawing2d/matrix/dispose/)() | इस Matrix द्वारा उपयोग किए गए सभी संसाधनों को मुक्त करता है। |
| [Invert](../../system.drawing.drawing2d/matrix/invert/)() | यदि यह उलटने योग्य है, तो इस Matrix को उलटता है। |
| [Multiply](../../system.drawing.drawing2d/matrix/multiply/#multiply)(Matrix) | इस Matrix को *matrix* पैरामीटर में निर्दिष्ट मैट्रिक्स से गुणा करता है, निर्दिष्ट Matrix को पहले जोड़कर। |
| [Multiply](../../system.drawing.drawing2d/matrix/multiply/#multiply_1)(Matrix, MatrixOrder) | इस Matrix को *matrix* पैरामीटर में निर्दिष्ट मैट्रिक्स से गुणा करता है, और *order* पैरामीटर में निर्दिष्ट क्रम में। |
| [Reset](../../system.drawing.drawing2d/matrix/reset/)() | इस Matrix को पहचान (identity) मैट्रिक्स के तत्वों के साथ रीसेट करता है। |
| [Rotate](../../system.drawing.drawing2d/matrix/rotate/#rotate)(float) | इस Matrix में मूल बिंदु के चारों ओर और निर्दिष्ट कोण द्वारा एक घड़ी की दिशा में घूर्णन को पहले जोड़ता है। |
| [Rotate](../../system.drawing.drawing2d/matrix/rotate/#rotate_1)(float, MatrixOrder) | इस Matrix के लिए मूल बिंदु (शून्य x और y निर्देशांक) के चारों ओर angle पैरामीटर में निर्दिष्ट मात्रा का घड़ी की दिशा में घूर्णन लागू करता है। |
| [RotateAt](../../system.drawing.drawing2d/matrix/rotateat/#rotateat)(float, PointF) | point पैरामीटर में निर्दिष्ट बिंदु के चारों ओर इस Matrix पर घड़ी की दिशा में घूर्णन लागू करता है, और घूर्णन को पहले जोड़कर। |
| [RotateAt](../../system.drawing.drawing2d/matrix/rotateat/#rotateat_1)(float, PointF, MatrixOrder) | निर्दिष्ट बिंदु के बारे में इस Matrix पर घड़ी की दिशा में घूर्णन को निर्दिष्ट क्रम में लागू करता है। |
| [Scale](../../system.drawing.drawing2d/matrix/scale/#scale)(float, float) | निर्दिष्ट scale वेक्टर को इस Matrix पर scale वेक्टर को पहले जोड़कर लागू करता है। |
| [Scale](../../system.drawing.drawing2d/matrix/scale/#scale_1)(float, float, MatrixOrder) | निर्दिष्ट scale वेक्टर (scaleX और scaleY) को इस Matrix पर निर्दिष्ट क्रम का उपयोग करके लागू करता है। |
| [Shear](../../system.drawing.drawing2d/matrix/shear/#shear)(float, float) | निर्दिष्ट shear वेक्टर को इस Matrix पर shear रूपांतरण को पहले जोड़कर लागू करता है। |
| [Shear](../../system.drawing.drawing2d/matrix/shear/#shear_1)(float, float, MatrixOrder) | निर्दिष्ट shear वेक्टर को इस Matrix पर निर्दिष्ट क्रम में लागू करता है। |
| [TransformPoints](../../system.drawing.drawing2d/matrix/transformpoints/#transformpoints)(PointF[]) | इस Matrix द्वारा प्रतिनिधित्व किए गए ज्यामितीय रूपांतरण को निर्दिष्ट बिंदुओं के एरे पर लागू करता है। |
| [TransformPoints](../../system.drawing.drawing2d/matrix/transformpoints/#transformpoints_1)(Point[]) | इस Matrix द्वारा प्रतिनिधित्व किए गए ज्यामितीय रूपांतरण को निर्दिष्ट बिंदुओं के एरे पर लागू करता है। |
| [TransformVectors](../../system.drawing.drawing2d/matrix/transformvectors/)(PointF[]) | एक सरणी में प्रत्येक वेक्टर को मैट्रिक्स से गुणा करता है। इस मैट्रिक्स के अनुवाद तत्व (तीसरी पंक्ति) को नजरअंदाज किया जाता है। |
| [Translate](../../system.drawing.drawing2d/matrix/translate/#translate)(float, float) | निर्दिष्ट translation वेक्टर (offsetX और offsetY) को इस Matrix पर translation वेक्टर को पहले जोड़कर लागू करता है। |
| [Translate](../../system.drawing.drawing2d/matrix/translate/#translate_1)(float, float, MatrixOrder) | निर्दिष्ट translation वेक्टर को इस Matrix पर निर्दिष्ट क्रम में लागू करता है। |

### संबंधित देखें

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


