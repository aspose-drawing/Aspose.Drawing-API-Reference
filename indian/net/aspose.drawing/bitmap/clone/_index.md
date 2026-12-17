---
title: "Bitmap.Clone"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Bitmap मेथड। Rectangle संरचना द्वारा परिभाषित इस Bitmap के सेक्शन की एक कॉपी बनाता है और निर्दिष्ट PixelFormat एन्उमरेशन के साथ"
type: docs
weight: 100
url: /hi/net/aspose.drawing/bitmap/clone/
---
## Clone(Rectangle, PixelFormat) {#clone}

Rectangle संरचना द्वारा परिभाषित और निर्दिष्ट PixelFormat enumeration के साथ इस `Bitmap` के भाग की एक प्रति बनाता है।

```csharp
public Bitmap Clone(Rectangle rect, PixelFormat format)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| rect | Rectangle | कॉपी करने के लिए इस Bitmap का भाग परिभाषित करता है। निर्देशांक इस Bitmap के सापेक्ष होते हैं। |
| फ़ॉर्मेट | PixelFormat | गंतव्य Bitmap के लिए PixelFormat एन्उमरेशन निर्दिष्ट करता है। |

### रिटर्न मान

यह मेथड द्वारा बनाया गया नया Bitmap।

### संबंधित देखें

* struct [Rectangle](../../rectangle/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Clone(RectangleF, PixelFormat) {#clone_1}

निर्दिष्ट PixelFormat enumeration के साथ इस `Bitmap` के भाग की एक प्रति बनाता है।

```csharp
public Bitmap Clone(RectangleF rect, PixelFormat format)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| rect | RectangleF | कॉपी करने के लिए इस Bitmap का भाग परिभाषित करता है। |
| फ़ॉर्मेट | PixelFormat | गंतव्य Bitmap के लिए PixelFormat एन्उमरेशन निर्दिष्ट करता है। |

### रिटर्न मान

यह मेथड द्वारा बनाया गया Bitmap।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| OutOfMemoryException | *rect* स्रोत bitmap की सीमाओं के बाहर है। |
| ArgumentException | *rect* की ऊँचाई या चौड़ाई 0 है। |

### संबंधित देखें

* struct [RectangleF](../../rectanglef/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


