---
title: "ImageAttributes.SetWrapMode"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "ImageAttributes मेथड। रैप मोड सेट करता है जिसका उपयोग यह तय करने के लिए किया जाता है कि टेक्सचर को किसी आकार के ऊपर या आकार की सीमाओं पर कैसे टाइल किया जाए। जब टेक्सचर आकार से छोटा हो तो उसे भरने के लिए आकार के ऊपर टाइल किया जाता है।"
type: docs
weight: 240
url: /hi/net/aspose.drawing.imaging/imageattributes/setwrapmode/
---
## SetWrapMode(WrapMode) {#setwrapmode}

रैप मोड सेट करता है जिसका उपयोग यह तय करने के लिए किया जाता है कि टेक्सचर को किसी आकार के ऊपर या आकार की सीमाओं पर कैसे टाइल किया जाए। जब टेक्सचर आकार से छोटा हो तो उसे भरने के लिए आकार के ऊपर टाइल किया जाता है।

```csharp
public void SetWrapMode(WrapMode mode)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मोड | WrapMode | WrapMode का एक तत्व जो यह निर्दिष्ट करता है कि किसी छवि की दोहराई गई प्रतियों का उपयोग क्षेत्र को टाइल करने के लिए कैसे किया जाता है। |

### संबंधित देखें

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color) {#setwrapmode_1}

रैप मोड और रंग सेट करता है जिसका उपयोग यह तय करने के लिए किया जाता है कि टेक्सचर को आकार के ऊपर या आकार की सीमाओं पर कैसे टाइल किया जाए। जब टेक्सचर आकार से छोटा हो तो इसे भरने के लिए आकार के ऊपर टाइल किया जाता है।

```csharp
public void SetWrapMode(WrapMode mode, Color color)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मोड | WrapMode | WrapMode का एक तत्व जो यह निर्दिष्ट करता है कि किसी छवि की दोहराई गई प्रतियों का उपयोग क्षेत्र को टाइल करने के लिए कैसे किया जाता है। |
| color | Color | एक Color ऑब्जेक्ट जो रेंडर की गई इमेज के बाहर पिक्सेल के रंग को निर्दिष्ट करता है। यह रंग तब दिखाई देता है जब मोड पैरामीटर को Clamp पर सेट किया गया हो और स्रोत आयत (`[`DrawImage`](../../../aspose.drawing/graphics/drawimage/) को पास किया गया) इमेज से बड़ी हो। |

### संबंधित देखें

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color, bool) {#setwrapmode_2}

रैप मोड और रंग सेट करता है जिसका उपयोग यह तय करने के लिए किया जाता है कि टेक्सचर को आकार के ऊपर या आकार की सीमाओं पर कैसे टाइल किया जाए। जब टेक्सचर आकार से छोटा हो तो इसे भरने के लिए आकार के ऊपर टाइल किया जाता है।

```csharp
public void SetWrapMode(WrapMode mode, Color color, bool clamp)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मोड | WrapMode | WrapMode का एक तत्व जो यह निर्दिष्ट करता है कि किसी छवि की दोहराई गई प्रतियों का उपयोग क्षेत्र को टाइल करने के लिए कैसे किया जाता है। |
| color | Color | एक रंग ऑब्जेक्ट जो रेंडर की गई इमेज के बाहर पिक्सेल के रंग को निर्दिष्ट करता है। यह रंग तब दिखाई देता है जब मोड पैरामीटर Clamp पर सेट हो और स्रोत आयत (`[`DrawImage`](../../../aspose.drawing/graphics/drawimage/) को पास किया गया) इमेज से बड़ी हो। |
| क्लैम्प | Boolean | इस पैरामीटर का कोई प्रभाव नहीं है। इसे false सेट करें। |

### संबंधित देखें

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)


