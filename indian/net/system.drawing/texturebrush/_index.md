---
title: "क्लास TextureBrush"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "System.Drawing.TextureBrush क्लास। TextureBrush क्लास की प्रत्येक प्रॉपर्टी एक Brush ऑब्जेक्ट है जो किसी आकृति के अंदरूनी भाग को भरने के लिए छवि का उपयोग करता है। इस क्लास को विरासत में नहीं लिया जा सकता।"
type: docs
weight: 1210
url: /hi/net/system.drawing/texturebrush/
---
## TextureBrush class

TextureBrush वर्ग की प्रत्येक प्रॉपर्टी एक Brush ऑब्जेक्ट है जो किसी आकृति के अंदरूनी भाग को भरने के लिए छवि का उपयोग करता है। इस वर्ग को विरासत में नहीं लिया जा सकता।

```csharp
public sealed class TextureBrush : Brush
```

## निर्माता

| नाम | विवरण |
| --- | --- |
| [TextureBrush](texturebrush/#constructor)(Image) | `TextureBrush` क्लास का एक नया इंस्टेंस प्रारंभ करता है जो निर्दिष्ट छवि का उपयोग करता है। |
| [TextureBrush](texturebrush/#constructor_3)(Image, RectangleF) | `TextureBrush` क्लास का एक नया इंस्टेंस प्रारंभ करता है जो निर्दिष्ट छवि और बाउंडिंग आयत का उपयोग करता है। |
| [TextureBrush](texturebrush/#constructor_1)(Image, WrapMode) | `TextureBrush` क्लास का एक नया इंस्टेंस प्रारंभ करता है जो निर्दिष्ट छवि और रैप मोड का उपयोग करता है। |
| [TextureBrush](texturebrush/#constructor_4)(Image, RectangleF, ImageAttributes) | `TextureBrush` क्लास का एक नया इंस्टेंस प्रारंभ करता है जो निर्दिष्ट छवि, बाउंडिंग आयत, और छवि गुणों का उपयोग करता है। |
| [TextureBrush](texturebrush/#constructor_2)(Image, WrapMode, RectangleF) | `TextureBrush` क्लास का एक नया इंस्टेंस प्रारंभ करता है जो निर्दिष्ट छवि, रैप मोड, और बाउंडिंग आयत का उपयोग करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [Image](../../system.drawing/texturebrush/image/) { get; } | इस TextureBrush ऑब्जेक्ट से जुड़ी Image ऑब्जेक्ट को प्राप्त करता है। |
| [Transform](../../system.drawing/texturebrush/transform/) { get; set; } | इस TextureBrush ऑब्जेक्ट से जुड़ी छवि के लिए स्थानीय ज्यामितीय परिवर्तन को परिभाषित करने वाले Matrix ऑब्जेक्ट की एक कॉपी प्राप्त करता है या सेट करता है। |
| [WrapMode](../../system.drawing/texturebrush/wrapmode/) { get; set; } | इस TextureBrush ऑब्जेक्ट के लिए रैप मोड दर्शाने वाला WrapMode एन्यूमरेशन प्राप्त करता है या सेट करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| override [Clone](../../system.drawing/texturebrush/clone/)() | इस TextureBrush ऑब्जेक्ट की एक सटीक कॉपी बनाता है। |
| [Dispose](../../system.drawing/brush/dispose/)() | इस Brush वस्तु द्वारा उपयोग किए गए सभी संसाधनों को मुक्त करता है। |
| [MultiplyTransform](../../system.drawing/texturebrush/multiplytransform/#multiplytransform)(Matrix) | इस TextureBrush ऑब्जेक्ट के स्थानीय ज्यामितीय परिवर्तन को दर्शाने वाले Matrix ऑब्जेक्ट को निर्दिष्ट Matrix ऑब्जेक्ट से गुणा करता है, निर्दिष्ट Matrix ऑब्जेक्ट को पहले जोड़कर। |
| [MultiplyTransform](../../system.drawing/texturebrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | इस TextureBrush ऑब्जेक्ट के स्थानीय ज्यामितीय परिवर्तन को दर्शाने वाले Matrix ऑब्जेक्ट को निर्दिष्ट क्रम में निर्दिष्ट Matrix ऑब्जेक्ट से गुणा करता है। |
| [ResetTransform](../../system.drawing/texturebrush/resettransform/)() | इस TextureBrush ऑब्जेक्ट की Transform प्रॉपर्टी को पहचान पर रीसेट करता है। |
| [RotateTransform](../../system.drawing/texturebrush/rotatetransform/#rotatetransform)(float) | इस TextureBrush ऑब्जेक्ट के स्थानीय ज्यामितीय ट्रांसफ़ॉर्मेशन को निर्दिष्ट मात्रा से घुमाता है। यह मेथड घुमाव को ट्रांसफ़ॉर्मेशन के पहले जोड़ता है। |
| [RotateTransform](../../system.drawing/texturebrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | इस TextureBrush ऑब्जेक्ट के स्थानीय ज्यामितीय ट्रांसफ़ॉर्मेशन को निर्दिष्ट मात्रा के अनुसार निर्दिष्ट क्रम में घुमाता है। |
| [ScaleTransform](../../system.drawing/texturebrush/scaletransform/#scaletransform)(float, float) | इस TextureBrush ऑब्जेक्ट के स्थानीय ज्यामितीय ट्रांसफ़ॉर्मेशन को निर्दिष्ट मात्राओं से स्केल करता है। यह मेथड स्केलिंग मैट्रिक्स को ट्रांसफ़ॉर्मेशन के पहले जोड़ता है। |
| [ScaleTransform](../../system.drawing/texturebrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | इस TextureBrush ऑब्जेक्ट के स्थानीय ज्यामितीय ट्रांसफ़ॉर्मेशन को निर्दिष्ट क्रम में निर्दिष्ट मात्राओं से स्केल करता है। |
| [TranslateTransform](../../system.drawing/texturebrush/translatetransform/#translatetransform)(float, float) | इस TextureBrush ऑब्जेक्ट के स्थानीय ज्यामितीय ट्रांसफ़ॉर्मेशन को निर्दिष्ट आयामों से ट्रांसलेट करता है। यह मेथड ट्रांसलेशन को ट्रांसफ़ॉर्मेशन के पहले जोड़ता है। |
| [TranslateTransform](../../system.drawing/texturebrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | इस TextureBrush ऑब्जेक्ट के स्थानीय ज्यामितीय ट्रांसफ़ॉर्मेशन को निर्दिष्ट क्रम में निर्दिष्ट आयामों से ट्रांसलेट करता है। |

### संबंधित देखें

* class [Brush](../brush/)
* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


