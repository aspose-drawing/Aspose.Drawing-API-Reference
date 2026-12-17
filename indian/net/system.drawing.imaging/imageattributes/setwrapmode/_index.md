---
title: "ImageAttributes.SetWrapMode"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "ImageAttributes मेथड। रैप मोड सेट करता है जिसका उपयोग यह तय करने के लिए किया जाता है कि टेक्सचर को किसी आकार के ऊपर या आकार की सीमाओं पर कैसे टाइल किया जाए। जब टेक्सचर आकार से छोटा हो तो उसे भरने के लिए आकार के ऊपर टाइल किया जाता है।"
type: docs
weight: 240
url: /hi/net/system.drawing.imaging/imageattributes/setwrapmode/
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

* enum [WrapMode](../../../system.drawing.drawing2d/wrapmode/)
* class [ImageAttributes](../)
* namespace [System.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing](../../../)

---

## SetWrapMode(WrapMode, Color) {#setwrapmode_1}

रैप मोड और रंग सेट करता है जिसका उपयोग यह तय करने के लिए किया जाता है कि टेक्सचर को आकार के ऊपर या आकार की सीमाओं पर कैसे टाइल किया जाए। जब टेक्सचर आकार से छोटा हो तो इसे भरने के लिए आकार के ऊपर टाइल किया जाता है।

```csharp
public void SetWrapMode(WrapMode mode, Color color)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मोड | WrapMode | WrapMode का एक तत्व जो यह निर्दिष्ट करता है कि किसी छवि की दोहराई गई प्रतियों का उपयोग क्षेत्र को टाइल करने के लिए कैसे किया जाता है। |
| color | Color | एक Color ऑब्जेक्ट जो रेंडर की गई छवि के बाहर के पिक्सेल का रंग निर्दिष्ट करता है। यह रंग तब दिखाई देता है जब मोड पैरामीटर को Clamp पर सेट किया जाता है और स्रोत आयत जो [`DrawImage`](../../../system.drawing/graphics/drawimage/) को पास किया जाता है, छवि से बड़ी होती है। |

### संबंधित देखें

* enum [WrapMode](../../../system.drawing.drawing2d/wrapmode/)
* struct [Color](../../../system.drawing/color/)
* class [ImageAttributes](../)
* namespace [System.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing](../../../)

---

## SetWrapMode(WrapMode, Color, bool) {#setwrapmode_2}

रैप मोड और रंग सेट करता है जिसका उपयोग यह तय करने के लिए किया जाता है कि टेक्सचर को आकार के ऊपर या आकार की सीमाओं पर कैसे टाइल किया जाए। जब टेक्सचर आकार से छोटा हो तो इसे भरने के लिए आकार के ऊपर टाइल किया जाता है।

```csharp
public void SetWrapMode(WrapMode mode, Color color, bool clamp)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| मोड | WrapMode | WrapMode का एक तत्व जो यह निर्दिष्ट करता है कि किसी छवि की दोहराई गई प्रतियों का उपयोग क्षेत्र को टाइल करने के लिए कैसे किया जाता है। |
| color | Color | एक रंग ऑब्जेक्ट जो रेंडर की गई छवि के बाहर के पिक्सेल का रंग निर्दिष्ट करता है। यह रंग तब दिखाई देता है जब मोड पैरामीटर को Clamp पर सेट किया जाता है और स्रोत आयत जो [`DrawImage`](../../../system.drawing/graphics/drawimage/) को पास किया जाता है, छवि से बड़ी होती है। |
| क्लैम्प | Boolean | इस पैरामीटर का कोई प्रभाव नहीं है। इसे false सेट करें। |

### संबंधित देखें

* enum [WrapMode](../../../system.drawing.drawing2d/wrapmode/)
* struct [Color](../../../system.drawing/color/)
* class [ImageAttributes](../)
* namespace [System.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing](../../../)


