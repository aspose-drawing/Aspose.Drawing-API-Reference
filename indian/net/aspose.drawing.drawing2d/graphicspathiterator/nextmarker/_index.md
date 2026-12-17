---
title: "GraphicsPathIterator.NextMarker"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "GraphicsPathIterator मेथड। GraphicsPathIterator को पाथ में अगले मार्कर तक बढ़ाता है और आउट पैरामीटर के माध्यम से प्रारंभ और समाप्ति इंडेक्स लौटाता है।"
type: docs
weight: 80
url: /hi/net/aspose.drawing.drawing2d/graphicspathiterator/nextmarker/
---
## NextMarker(out int, out int) {#nextmarker_1}

[`GraphicsPathIterator`](../) को पाथ में अगले मार्कर तक बढ़ाता है और [out] पैरामीटर के माध्यम से प्रारंभ और समाप्ति इंडेक्स लौटाता है।

```csharp
public int NextMarker(out int startIndex, out int endIndex)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| startIndex | Int32& | [out] इस पैरामीटर को प्रदान किया गया पूर्णांक संदर्भ उपपथ को शुरू करने वाले बिंदु का सूचकांक प्राप्त करता है. |
| endIndex | Int32& | [out] इस पैरामीटर को प्रदान किया गया पूर्णांक संदर्भ उस बिंदु का सूचकांक प्राप्त करता है जो उस उपपथ को समाप्त करता है, जिसके लिए startIndex संकेत करता है. |

### रिटर्न मान

इस मार्कर और अगले के बीच पॉइंट्स की संख्या।

### संबंधित देखें

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextMarker(GraphicsPath) {#nextmarker}

यह [`GraphicsPathIterator`](../) ऑब्जेक्ट एक जुड़े हुए [`GraphicsPath`](../../graphicspath/) ऑब्जेक्ट को रखता है। यह मेथड जुड़े हुए [`GraphicsPath`](../../graphicspath/) को उसके पाथ में अगले मार्कर तक बढ़ाता है और वर्तमान मार्कर और अगले मार्कर (या पाथ के अंत) के बीच सभी पॉइंट्स को पैरामीटर में पास किए गए दूसरे [`GraphicsPath`](../../graphicspath/) ऑब्जेक्ट में कॉपी करता है।

```csharp
public int NextMarker(GraphicsPath path)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| path | GraphicsPath | वह [`GraphicsPath`](../../graphicspath/) ऑब्जेक्ट जिसमें पॉइंट्स कॉपी किए जाएंगे। |

### रिटर्न मान

इस मार्कर और अगले के बीच पॉइंट्स की संख्या।

### संबंधित देखें

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


