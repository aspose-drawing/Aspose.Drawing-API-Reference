---
title: "Color.FromArgb"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Color मेथड। एक Color संरचना को 32bit ARGB मान से बनाता है"
type: docs
weight: 1430
url: /hi/net/aspose.drawing/color/fromargb/
---
## FromArgb(int) {#fromargb}

32-बिट ARGB मान से एक Color संरचना बनाता है।

```csharp
public static Color FromArgb(int argb)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| argb | Int32 | 32-बिट ARGB मान निर्दिष्ट करने वाला मान। |

### रिटर्न मान

यह मेथड द्वारा बनाई गई Color संरचना।

### संबंधित देखें

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, Color) {#fromargb_1}

निर्दिष्ट Color संरचना से, लेकिन नए निर्दिष्ट अल्फा मान के साथ, एक Color संरचना बनाता है। यद्यपि यह मेथड अल्फा मान के लिए 32-बिट मान पास करने की अनुमति देता है, मान 8 बिट तक सीमित रहता है।

```csharp
public static Color FromArgb(int alpha, Color baseColor)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| alpha | Int32 | नए Color के लिए अल्फा मान। मान्य मान 0 से 255 तक हैं। |
| baseColor | Color | जिस Color से नया Color बनाया जाता है। |

### रिटर्न मान

इस विधि द्वारा निर्मित Color।

### संबंधित देखें

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int) {#fromargb_2}

निर्दिष्ट 8-बिट रंग मानों (लाल, हरा, और नीला) से एक Color संरचना बनाता है। अल्फा मान स्वचालित रूप से 255 (पूरी तरह अपारदर्शी) होता है। यद्यपि यह मेथड प्रत्येक रंग घटक के लिए 32-बिट मान पास करने की अनुमति देता है, प्रत्येक घटक का मान 8 बिट तक सीमित रहता है।

```csharp
public static Color FromArgb(int red, int green, int blue)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| लाल | Int32 | नए Color के लाल घटक का मान। मान्य मान 0 से 255 तक हैं। |
| हरा | Int32 | नए Color के हरे घटक का मान। मान्य मान 0 से 255 तक हैं। |
| नीला | Int32 | नए Color के नीले घटक का मान। मान्य मान 0 से 255 तक हैं। |

### रिटर्न मान

इस विधि द्वारा निर्मित Color।

### संबंधित देखें

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int, int) {#fromargb_3}

चार ARGB घटकों (अल्फा, लाल, हरा, और नीला) के मानों से एक Color संरचना बनाता है। यद्यपि यह मेथड प्रत्येक घटक के लिए 32-बिट मान पास करने की अनुमति देता है, प्रत्येक घटक का मान 8 बिट तक सीमित है।

```csharp
public static Color FromArgb(int alpha, int red, int green, int blue)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| alpha | Int32 | अल्फा घटक। मान्य मान 0 से 255 तक हैं। |
| लाल | Int32 | लाल घटक। मान्य मान 0 से 255 तक हैं। |
| हरा | Int32 | हरा घटक। मान्य मान 0 से 255 तक हैं। |
| नीला | Int32 | नीला घटक। मान्य मान 0 से 255 तक हैं। |

### रिटर्न मान

इस विधि द्वारा निर्मित Color।

### संबंधित देखें

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)


