---
title: "क्लास GraphicsPathIterator"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Aspose.Drawing.Drawing2D.GraphicsPathIterator क्लास। यह GraphicsPath में उपपथों के माध्यम से इटररेट करने और प्रत्येक उपपथ में शामिल आकारों के प्रकारों का परीक्षण करने की क्षमता प्रदान करता है। यह क्लास विरासत में नहीं ली जा सकती।"
type: docs
weight: 240
url: /hi/net/aspose.drawing.drawing2d/graphicspathiterator/
---
## GraphicsPathIterator class

GraphicsPath में उपपथों के माध्यम से इटरेट करने और प्रत्येक उपपथ में मौजूद आकारों के प्रकारों का परीक्षण करने की क्षमता प्रदान करता है। यह क्लास विरासत में नहीं ली जा सकती।

```csharp
public sealed class GraphicsPathIterator : IDisposable
```

## निर्माता

| नाम | विवरण |
| --- | --- |
| [GraphicsPathIterator](graphicspathiterator/)(GraphicsPath) | `GraphicsPathIterator` क्लास का एक नया इंस्टेंस प्रारंभ करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [Count](../../aspose.drawing.drawing2d/graphicspathiterator/count/) { get; } | पथ में बिंदुओं की संख्या प्राप्त करता है। |
| [SubpathCount](../../aspose.drawing.drawing2d/graphicspathiterator/subpathcount/) { get; } | पथ में उपमार्गों की संख्या प्राप्त करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [CopyData](../../aspose.drawing.drawing2d/graphicspathiterator/copydata/)(ref PointF[], ref byte[], int, int) | संबंधित [`GraphicsPath`](../graphicspath/) की GraphicsPath.PathPoints प्रॉपर्टी और GraphicsPath.PathTypes प्रॉपर्टी एरे को दो निर्दिष्ट एरे में कॉपी करता है। |
| [Dispose](../../aspose.drawing.drawing2d/graphicspathiterator/dispose/)() | अनुप्रयोग-परिभाषित कार्यों को निष्पादित करता है जो अनमैनेज्ड संसाधनों को मुक्त करने, जारी करने या रीसेट करने से संबंधित होते हैं। |
| [Enumerate](../../aspose.drawing.drawing2d/graphicspathiterator/enumerate/)(ref PointF[], ref byte[]) | संबंधित [`GraphicsPath`](../graphicspath/) की GraphicsPath.PathPoints प्रॉपर्टी और GraphicsPath.PathTypes प्रॉपर्टी एरे को दो निर्दिष्ट एरे में कॉपी करता है। |
| [HasCurve](../../aspose.drawing.drawing2d/graphicspathiterator/hascurve/)() | यह संकेत देता है कि इस `GraphicsPathIterator` से जुड़ा पाथ एक कर्व शामिल करता है या नहीं। |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker)(GraphicsPath) | इस `GraphicsPathIterator` ऑब्जेक्ट के साथ एक [`GraphicsPath`](../graphicspath/) ऑब्जेक्ट जुड़ा हुआ है। यह मेथड संबंधित [`GraphicsPath`](../graphicspath/) को उसके पाथ में अगले मार्कर तक बढ़ाता है और वर्तमान मार्कर और अगले मार्कर (या पाथ के अंत) के बीच मौजूद सभी बिंदुओं को पैरामीटर में पास किए गए दूसरे [`GraphicsPath`](../graphicspath/) ऑब्जेक्ट में कॉपी करता है। |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker_1)(out int, out int) | Increments the `GraphicsPathIterator` को पथ में अगले मार्कर तक बढ़ाता है और [out] पैरामीटर के माध्यम से प्रारंभ और समाप्ति सूचकांक लौटाता है। |
| [NextPathType](../../aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/)(out byte, out int, out int) | सभी समान प्रकार के अगले डेटा बिंदुओं के समूह के प्रारंभिक और समाप्ति सूचकांक प्राप्त करता है। |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath)(GraphicsPath, out bool) | Gets the next figure (subpath) इस `GraphicsPathIterator` के संबंधित पथ से अगला आकृति (सबपाथ) प्राप्त करता है। |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath_1)(out int, out int, out bool) | Moves the `GraphicsPathIterator` को पथ में अगले सबपाथ तक ले जाता है। अगले सबपाथ का प्रारंभ सूचकांक और समाप्ति सूचकांक [out] पैरामीटर में शामिल होते हैं। |
| [Rewind](../../aspose.drawing.drawing2d/graphicspathiterator/rewind/)() | Rewinds this `GraphicsPathIterator` को उसके संबंधित पथ की शुरुआत में रीवाइंड करता है। |

### संबंधित देखें

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


