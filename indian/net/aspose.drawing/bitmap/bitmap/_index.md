---
title: "Bitmap.Bitmap"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Bitmap कंस्ट्रक्टर। निर्दिष्ट आकार के साथ Bitmap क्लास का नया इंस्टेंस इनिशियलाइज़ करता है"
type: docs
weight: 10
url: /hi/net/aspose.drawing/bitmap/bitmap/
---
## Bitmap(int, int) {#constructor_3}

निर्दिष्ट आकार के साथ [`Bitmap`](../) क्लास का नया इंस्टेंस इनिशियलाइज़ करता है।

```csharp
public Bitmap(int width, int height)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| चौड़ाई | Int32 | नए Bitmap की चौड़ाई, पिक्सेल में। |
| ऊँचाई | Int32 | नए Bitmap की ऊँचाई, पिक्सेल में। |

## टिप्पणियाँ

वर्तमान में समर्थित एकमात्र आंतरिक bitmap फ़ॉर्मेट `PixelFormat.Format32bppPArgb` के बराबर है।

### संबंधित देखें

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string) {#constructor_8}

निर्दिष्ट फ़ाइल से [`Bitmap`](../) क्लास का नया इंस्टेंस इनिशियलाइज़ करता है।

```csharp
public Bitmap(string filename)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| filename | String | bitmap फ़ाइल का नाम। |

### संबंधित देखें

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string, bool) {#constructor_9}

निर्दिष्ट फ़ाइल से [`Bitmap`](../) क्लास का नया इंस्टेंस इनिशियलाइज़ करता है।

```csharp
public Bitmap(string filename, bool useIcm)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| filename | String | bitmap फ़ाइल का नाम। |
| useIcm | Boolean | true का उपयोग इस Bitmap के लिए रंग सुधार करने के लिए करें; अन्यथा, false। |

### संबंधित देखें

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream) {#constructor_6}

निर्दिष्ट डेटा स्ट्रीम से [`Bitmap`](../) वर्ग का एक नया उदाहरण आरंभ करता है।

```csharp
public Bitmap(Stream stream)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| stream | Stream | इमेज लोड करने के लिए उपयोग किया गया डेटा स्ट्रीम। |

### संबंधित देखें

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream, bool) {#constructor_7}

निर्दिष्ट डेटा स्ट्रीम से [`Bitmap`](../) वर्ग का एक नया उदाहरण आरंभ करता है।

```csharp
public Bitmap(Stream stream, bool useIcm)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| stream | Stream | इमेज लोड करने के लिए उपयोग किया गया डेटा स्ट्रीम। |
| useIcm | Boolean | `true` का उपयोग इस Bitmap के लिए रंग सुधार करने के लिए करें; अन्यथा, `false`। |

### संबंधित देखें

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, PixelFormat) {#constructor_4}

निर्दिष्ट आकार और फ़ॉर्मेट के साथ [`Bitmap`](../) वर्ग का एक नया उदाहरण आरंभ करता है।

```csharp
public Bitmap(int width, int height, PixelFormat format)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| चौड़ाई | Int32 | नए Bitmap की चौड़ाई, पिक्सेल में। |
| ऊँचाई | Int32 | नए Bitmap की ऊँचाई, पिक्सेल में। |
| फ़ॉर्मेट | PixelFormat | नए Bitmap के लिए PixelFormat एन्यूमरेशन। |

### संबंधित देखें

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, int, PixelFormat, int[]) {#constructor_5}

निर्दिष्ट आकार और पिक्सेल डेटा के साथ [`Bitmap`](../) वर्ग का एक नया उदाहरण आरंभ करता है।

```csharp
public Bitmap(int width, int height, int stride, PixelFormat format, int[] data)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| चौड़ाई | Int32 | नए Bitmap की चौड़ाई, पिक्सेल में। |
| ऊँचाई | Int32 | नए Bitmap की ऊँचाई, पिक्सेल में। |
| stride | Int32 | एक स्कैन लाइन की शुरुआत और अगली के बीच बाइट ऑफ़सेट, जो चार का गुणज होना चाहिए। |
| फ़ॉर्मेट | PixelFormat | नए Bitmap के लिए PixelFormat एन्यूमरेशन। |
| data | Int32[] | पिक्सेल डेटा। |

### संबंधित देखें

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image) {#constructor}

निर्दिष्ट मौजूदा इमेज से [`Bitmap`](../) वर्ग का एक नया उदाहरण आरंभ करता है।

```csharp
public Bitmap(Image original)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| original | Image | इमेज जिससे नया Bitmap बनाया जाता है। |

### संबंधित देखें

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, Size) {#constructor_1}

निर्दिष्ट मौजूदा इमेज से, निर्दिष्ट आकार में स्केल किया हुआ, [`Bitmap`](../) वर्ग का एक नया उदाहरण आरंभ करता है।

```csharp
public Bitmap(Image original, Size newSize)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| original | Image | इमेज जिससे नया Bitmap बनाया जाता है |
| newSize | आकार | Size संरचना जो नए Bitmap का आकार दर्शाती है। |

### संबंधित देखें

* class [Image](../../image/)
* struct [Size](../../size/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, int, int) {#constructor_2}

निर्दिष्ट मौजूदा इमेज से, निर्दिष्ट आकार में स्केल किया हुआ, [`Bitmap`](../) वर्ग का एक नया उदाहरण आरंभ करता है।

```csharp
public Bitmap(Image original, int width, int height)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| original | Image | इमेज जिससे नया Bitmap बनाया जाता है। |
| चौड़ाई | Int32 | नए Bitmap की चौड़ाई, पिक्सेल में। |
| ऊँचाई | Int32 | नए Bitmap की ऊँचाई, पिक्सेल में। |

### संबंधित देखें

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


