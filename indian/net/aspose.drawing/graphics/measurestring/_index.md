---
title: "Graphics.MeasureString"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Graphics मेथड। निर्दिष्ट Font के साथ ड्रॉ किए जाने पर निर्दिष्ट स्ट्रिंग को मापता है।"
type: docs
weight: 620
url: /hi/net/aspose.drawing/graphics/measurestring/
---
## MeasureString(string, Font) {#measurestring}

निर्दिष्ट फ़ॉन्ट के साथ खींचे जाने पर निर्दिष्ट स्ट्रिंग को मापता है।

```csharp
public SizeF MeasureString(string text, Font font)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| टेक्स्ट | String | मापने के लिए स्ट्रिंग। |
| फ़ॉन्ट | फ़ॉन्ट | फ़ॉन्ट जो स्ट्रिंग के टेक्स्ट फ़ॉर्मेट को परिभाषित करता है। |

### रिटर्न मान

यह मेथड एक SizeF संरचना लौटाता है जो PageUnit प्रॉपर्टी द्वारा निर्दिष्ट इकाइयों में, *text* पैरामीटर द्वारा निर्दिष्ट स्ट्रिंग का आकार दर्शाती है, जैसा कि *font* पैरामीटर के साथ ड्रॉ किया गया है।

### संबंधित देखें

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF) {#measurestring_2}

निर्दिष्ट फ़ॉन्ट के साथ खींचे जाने पर निर्दिष्ट स्ट्रिंग को मापता है।

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| टेक्स्ट | String | मापने के लिए स्ट्रिंग। |
| फ़ॉन्ट | फ़ॉन्ट | फ़ॉन्ट जो स्ट्रिंग के टेक्स्ट फ़ॉर्मेट को परिभाषित करता है। |
| layoutArea | SizeF | SizeF संरचना जो टेक्स्ट के लिए अधिकतम लेआउट क्षेत्र को निर्दिष्ट करती है। |

### रिटर्न मान

यह मेथड एक SizeF संरचना लौटाता है जो PageUnit प्रॉपर्टी द्वारा निर्दिष्ट इकाइयों में, *text* पैरामीटर द्वारा निर्दिष्ट स्ट्रिंग का आकार दर्शाती है, जैसा कि *font* पैरामीटर के साथ ड्रॉ किया गया है।

### संबंधित देखें

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int) {#measurestring_5}

निर्दिष्ट फ़ॉन्ट के साथ खींचे जाने पर निर्दिष्ट स्ट्रिंग को मापता है।

```csharp
public SizeF MeasureString(string text, Font font, int width)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| टेक्स्ट | String | मापने के लिए स्ट्रिंग। |
| फ़ॉन्ट | फ़ॉन्ट | फ़ॉन्ट जो स्ट्रिंग के टेक्स्ट फ़ॉर्मेट को परिभाषित करता है। |
| चौड़ाई | Int32 | पिक्सेल में स्ट्रिंग की अधिकतम चौड़ाई। |

### रिटर्न मान

यह मेथड एक SizeF संरचना लौटाता है जो PageUnit प्रॉपर्टी द्वारा निर्दिष्ट इकाइयों में, *text* पैरामीटर द्वारा निर्दिष्ट स्ट्रिंग का आकार दर्शाती है, जैसा कि *font* पैरामीटर के साथ ड्रॉ किया गया है।

### संबंधित देखें

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, PointF, StringFormat) {#measurestring_1}

निर्दिष्ट फ़ॉन्ट के साथ खींचे जाने और निर्दिष्ट StringFormat से स्वरूपित होने पर निर्दिष्ट स्ट्रिंग को मापता है।

```csharp
public SizeF MeasureString(string text, Font font, PointF origin, StringFormat stringFormat)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| टेक्स्ट | String | मापने के लिए स्ट्रिंग। |
| फ़ॉन्ट | फ़ॉन्ट | Font स्ट्रिंग के टेक्स्ट फ़ॉर्मेट को परिभाषित करता है। |
| मूल बिंदु | PointF | PointF संरचना जो स्ट्रिंग के ऊपर-बाएँ कोने का प्रतिनिधित्व करती है। |
| stringFormat | StringFormat | StringFormat जो स्ट्रिंग के लिए फ़ॉर्मेटिंग जानकारी, जैसे लाइन स्पेसिंग, को दर्शाता है। |

### रिटर्न मान

यह मेथड एक SizeF संरचना लौटाता है जो उस स्ट्रिंग का आकार दर्शाती है, जो *text* पैरामीटर द्वारा निर्दिष्ट है और *font* पैरामीटर तथा *stringFormat* पैरामीटर के साथ ड्रॉ किया गया है, आकार को PageUnit प्रॉपर्टी द्वारा निर्दिष्ट इकाइयों में दर्शाया जाता है।

### संबंधित देखें

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* struct [PointF](../../pointf/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int, StringFormat) {#measurestring_6}

निर्दिष्ट फ़ॉन्ट के साथ खींचे जाने और निर्दिष्ट StringFormat से स्वरूपित होने पर निर्दिष्ट स्ट्रिंग को मापता है।

```csharp
public SizeF MeasureString(string text, Font font, int width, StringFormat format)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| टेक्स्ट | String | मापने के लिए स्ट्रिंग। |
| फ़ॉन्ट | फ़ॉन्ट | फ़ॉन्ट जो स्ट्रिंग के टेक्स्ट फ़ॉर्मेट को परिभाषित करता है। |
| चौड़ाई | Int32 | स्ट्रिंग की अधिकतम चौड़ाई। |
| फ़ॉर्मेट | StringFormat | StringFormat जो स्ट्रिंग के लिए फ़ॉर्मेटिंग जानकारी, जैसे लाइन स्पेसिंग, को दर्शाता है। |

### रिटर्न मान

यह मेथड एक SizeF संरचना लौटाता है जो *text* पैरामीटर में निर्दिष्ट स्ट्रिंग का आकार दर्शाती है, जिसे *font* पैरामीटर और *format* पैरामीटर के साथ ड्रॉ किया गया है, आकार को PageUnit प्रॉपर्टी द्वारा निर्दिष्ट इकाइयों में दर्शाया जाता है।

### संबंधित देखें

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat) {#measurestring_3}

निर्दिष्ट फ़ॉन्ट के साथ खींचे जाने और निर्दिष्ट StringFormat से स्वरूपित होने पर निर्दिष्ट स्ट्रिंग को मापता है।

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| टेक्स्ट | String | मापने के लिए स्ट्रिंग। |
| फ़ॉन्ट | फ़ॉन्ट | Font स्ट्रिंग के टेक्स्ट फ़ॉर्मेट को परिभाषित करता है। |
| layoutArea | SizeF | SizeF संरचना जो टेक्स्ट के लिए अधिकतम लेआउट क्षेत्र को निर्दिष्ट करती है। |
| stringFormat | StringFormat | StringFormat जो स्ट्रिंग के लिए फ़ॉर्मेटिंग जानकारी, जैसे लाइन स्पेसिंग, को दर्शाता है। |

### रिटर्न मान

यह मेथड एक SizeF संरचना लौटाता है जो *text* पैरामीटर में निर्दिष्ट स्ट्रिंग का आकार दर्शाती है, जिसे *font* पैरामीटर और *stringFormat* पैरामीटर के साथ ड्रॉ किया गया है, आकार को PageUnit प्रॉपर्टी द्वारा निर्दिष्ट इकाइयों में दर्शाया जाता है।

### संबंधित देखें

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat, out int, out int) {#measurestring_4}

निर्दिष्ट फ़ॉन्ट के साथ खींचे जाने और निर्दिष्ट StringFormat से स्वरूपित होने पर निर्दिष्ट स्ट्रिंग को मापता है।

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat, 
    out int charactersFitted, out int linesFilled)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| टेक्स्ट | String | मापने के लिए स्ट्रिंग। |
| फ़ॉन्ट | फ़ॉन्ट | Font स्ट्रिंग के टेक्स्ट फ़ॉर्मेट को परिभाषित करता है। |
| layoutArea | SizeF | SizeF संरचना जो टेक्स्ट के लिए अधिकतम लेआउट क्षेत्र को निर्दिष्ट करती है। |
| stringFormat | StringFormat | StringFormat जो स्ट्रिंग के लिए फ़ॉर्मेटिंग जानकारी, जैसे लाइन स्पेसिंग, को दर्शाता है। |
| charactersFitted | Int32& | स्ट्रिंग में अक्षरों की संख्या। |
| linesFilled | Int32& | स्ट्रिंग में टेक्स्ट लाइनों की संख्या। |

### रिटर्न मान

यह मेथड एक SizeF संरचना लौटाता है जो *text* पैरामीटर में निर्दिष्ट स्ट्रिंग का आकार दर्शाती है, जिसे *font* पैरामीटर और *stringFormat* पैरामीटर के साथ ड्रॉ किया गया है, आकार को PageUnit प्रॉपर्टी द्वारा निर्दिष्ट इकाइयों में दर्शाया जाता है।

### संबंधित देखें

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


