---
title: "GraphicsPathIterator.NextSubpath"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "GraphicsPathIterator मेथड। GraphicsPathIterator को पाथ में अगले सबपाथ पर ले जाता है। अगले सबपाथ का प्रारंभिक इंडेक्स और समाप्ति इंडेक्स आउट पैरामीटर में शामिल होते हैं।"
type: docs
weight: 100
url: /hi/net/aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/
---
## NextSubpath(out int, out int, out bool) {#nextsubpath_1}

[`GraphicsPathIterator`](../) को पाथ में अगले सबपाथ पर ले जाता है। अगले सबपाथ का प्रारंभिक इंडेक्स और समाप्ति इंडेक्स [out] पैरामीटर में शामिल होते हैं।

```csharp
public int NextSubpath(out int startIndex, out int endIndex, out bool isClosed)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| startIndex | Int32& | [out] अगले उपपथ के प्रारंभिक सूचकांक को प्राप्त करता है। |
| endIndex | Int32& | [out] अगले उपपथ के समाप्ति सूचकांक को प्राप्त करता है। |
| isClosed | Boolean& | [out] दर्शाता है कि उपपथ बंद है या नहीं। |

### रिटर्न मान

प्राप्त किए गए फ़िगर (सबपाथ) में डेटा पॉइंट्स की संख्या। यदि और कोई फ़िगर प्राप्त करने के लिए नहीं है, तो शून्य लौटाया जाता है।

### संबंधित देखें

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextSubpath(GraphicsPath, out bool) {#nextsubpath}

इस [`GraphicsPathIterator`](../) के जुड़े पाथ से अगले फ़िगर (सबपाथ) को प्राप्त करता है।

```csharp
public int NextSubpath(GraphicsPath path, out bool isClosed)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| path | GraphicsPath | एक [`GraphicsPath`](../../graphicspath/) जिसका डेटा पॉइंट्स इस इटररेटर के लिए प्राप्त किए गए फ़िगर (सबपाथ) के डेटा पॉइंट्स से मेल खाने के लिए सेट किया जाएगा। |
| isClosed | Boolean& | [out] दर्शाता है कि वर्तमान उपपथ बंद है या नहीं। यदि आकृति बंद है तो यह true है, अन्यथा false। |

### रिटर्न मान

प्राप्त किए गए फ़िगर (सबपाथ) में डेटा पॉइंट्स की संख्या। यदि और कोई फ़िगर प्राप्त करने के लिए नहीं है, तो शून्य लौटाया जाता है।

### संबंधित देखें

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


