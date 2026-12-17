---
title: "Graphics.EnumerateMetafile"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Graphics विधि। निर्दिष्ट Metafile में रिकॉर्ड्स को एक-एक करके एक कॉलबैक मेथड को भेजता है, ताकि निर्दिष्ट बिंदु पर निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके।"
type: docs
weight: 460
url: /hi/net/aspose.drawing/graphics/enumeratemetafile/
---
## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_11}

निर्दिष्ट [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड्स को एक-एक करके एक कॉलबैक मेथड को भेजता है, ताकि निर्दिष्ट बिंदु पर निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoint | PointF | [`PointF`](../../pointf/) संरचना जो खींचे गए Metafile के ऊपरी-बाएँ कोने का स्थान निर्दिष्ट करती है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |
| imageAttr | ImageAttributes | ड्रॉ की गई इमेज के लिए इमेज एट्रिब्यूट जानकारी निर्दिष्ट करने वाला [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_10}

निर्दिष्ट [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड्स को एक-एक करके एक कॉलबैक मेथड को भेजता है, ताकि निर्दिष्ट बिंदु पर प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoint | PointF | [`PointF`](../../pointf/) संरचना जो खींचे गए Metafile के ऊपरी-बाएँ कोने का स्थान निर्दिष्ट करती है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc) {#enumeratemetafile_15}

निर्दिष्ट [`Metafile`](../../../aspose.drawing.imaging/metafile/) में रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट समानांतर चतुर्भुज में प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoints | PointF[] | तीन [`PointF`](../../pointf/) संरचनाओं की सरणी जो एक समानांतर चतुर्भुज को परिभाषित करती हैं जो खींचे गए मेटाफाइल का आकार और स्थान निर्धारित करती है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc) {#enumeratemetafile_3}

निर्दिष्ट [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड्स को एक-एक करके एक कॉलबैक मेथड को भेजता है, ताकि निर्दिष्ट बिंदु पर प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoint | Point | [`Point`](../../point/) संरचना जो खींचे गए मेटाफाइल के ऊपर-बाएँ कोने का स्थान निर्दिष्ट करती है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_4}

निर्दिष्ट [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड्स को एक-एक करके एक कॉलबैक मेथड को भेजता है, ताकि निर्दिष्ट बिंदु पर प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoint | Point | [`Point`](../../point/) संरचना जो खींचे गए मेटाफाइल के ऊपर-बाएँ कोने का स्थान निर्दिष्ट करती है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_5}

निर्दिष्ट [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड्स को एक-एक करके एक कॉलबैक मेथड को भेजता है, ताकि निर्दिष्ट बिंदु पर निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoint | Point | [`Point`](../../point/) संरचना जो खींचे गए मेटाफाइल के ऊपर-बाएँ कोने का स्थान निर्दिष्ट करती है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |
| imageAttr | ImageAttributes | ड्रॉ की गई इमेज के लिए इमेज एट्रिब्यूट जानकारी निर्दिष्ट करने वाला [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc) {#enumeratemetafile_33}

निर्दिष्ट [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट आयत में प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) संरचना जो खींचे गए मेटाफाइल का स्थान और आकार निर्दिष्ट करती है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_34}

निर्दिष्ट [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट आयत में प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) संरचना जो खींचे गए मेटाफाइल का स्थान और आकार निर्दिष्ट करती है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_35}

निर्दिष्ट [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट आयत में निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) संरचना जो खींचे गए मेटाफाइल का स्थान और आकार निर्दिष्ट करती है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |
| imageAttr | ImageAttributes | ड्रॉ की गई इमेज के लिए इमेज एट्रिब्यूट जानकारी निर्दिष्ट करने वाला [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc) {#enumeratemetafile_27}

निर्दिष्ट [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट आयत में प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, EnumerateMetafileProc callback)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) संरचना जो खींचे गए मेटाफाइल का स्थान और आकार निर्दिष्ट करती है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc) {#enumeratemetafile_9}

निर्दिष्ट [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड्स को एक-एक करके एक कॉलबैक मेथड को भेजता है, ताकि निर्दिष्ट बिंदु पर प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoint | PointF | [`PointF`](../../pointf/) संरचना जो खींचे गए Metafile के ऊपरी-बाएँ कोने का स्थान निर्दिष्ट करती है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_16}

निर्दिष्ट [`Metafile`](../../../aspose.drawing.imaging/metafile/) में रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट समानांतर चतुर्भुज में प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoints | PointF[] | तीन [`PointF`](../../pointf/) संरचनाओं की सरणी जो एक समानांतर चतुर्भुज को परिभाषित करती हैं जो खींचे गए मेटाफाइल का आकार और स्थान निर्धारित करती है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_22}

निर्दिष्ट [`Metafile`](../../../aspose.drawing.imaging/metafile/) में रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट समानांतर चतुर्भुज में प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoints | Point[] | तीन [`Point`](../../point/) संरचनाओं की सरणी जो एक समानांतर चतुर्भुज को परिभाषित करती हैं जो खींचे गए मेटाफाइल का आकार और स्थान निर्धारित करती है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc) {#enumeratemetafile_21}

निर्दिष्ट [`Metafile`](../../../aspose.drawing.imaging/metafile/) में रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट समानांतर चतुर्भुज में प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, EnumerateMetafileProc callback)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoints | Point[] | तीन [`Point`](../../point/) संरचनाओं की सरणी जो एक समानांतर चतुर्भुज को परिभाषित करती हैं जो खींचे गए मेटाफाइल का आकार और स्थान निर्धारित करती है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_20}

एक चयनित आयत से [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट समानांतर चतुर्भुज में निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoints | Point[] | तीन [`Point`](../../point/) संरचनाओं की सरणी जो एक समानांतर चतुर्भुज को परिभाषित करती हैं जो खींचे गए मेटाफाइल का आकार और स्थान निर्धारित करती है। |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) संरचना जो मेटाफाइल के उस भाग को निर्दिष्ट करती है, जो उसके ऊपर-बाएँ कोने के सापेक्ष है, जिसे खींचना है। |
| unit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) enumeration का सदस्य जो उस माप इकाई को निर्दिष्ट करता है जिसका उपयोग यह निर्धारित करने के लिए किया जाता है कि मेटाफाइल का वह भाग जो *srcRect* पैरामीटर द्वारा निर्दिष्ट आयत में है, कितना है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |
| imageAttr | ImageAttributes | ड्रॉ की गई इमेज के लिए इमेज एट्रिब्यूट जानकारी निर्दिष्ट करने वाला [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_19}

एक चयनित आयत से [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट समानांतर चतुर्भुज में प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoints | Point[] | तीन [`Point`](../../point/) संरचनाओं की सरणी जो एक समानांतर चतुर्भुज को परिभाषित करती हैं जो खींचे गए मेटाफाइल का आकार और स्थान निर्धारित करती है। |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) संरचना जो मेटाफाइल के उस भाग को निर्दिष्ट करती है, जो उसके ऊपर-बाएँ कोने के सापेक्ष है, जिसे खींचना है। |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) enumeration का सदस्य जो उस माप इकाई को निर्दिष्ट करता है जिसका उपयोग यह निर्धारित करने के लिए किया जाता है कि मेटाफाइल का वह भाग जो *srcRect* पैरामीटर द्वारा निर्दिष्ट आयत में है, कितना है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_18}

एक चयनित आयत से [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट समानांतर चतुर्भुज में प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoints | Point[] | तीन [`Point`](../../point/) संरचनाओं की सरणी जो एक समानांतर चतुर्भुज को परिभाषित करती हैं जो खींचे गए मेटाफाइल का आकार और स्थान निर्धारित करती है। |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) संरचना जो मेटाफाइल के उस भाग को निर्दिष्ट करती है, जो उसके ऊपर-बाएँ कोने के सापेक्ष है, जिसे खींचना है। |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) enumeration का सदस्य जो उस माप इकाई को निर्दिष्ट करता है जिसका उपयोग यह निर्धारित करने के लिए किया जाता है कि मेटाफाइल का वह भाग जो *srcRect* पैरामीटर द्वारा निर्दिष्ट आयत में है, कितना है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_14}

एक चयनित आयत से [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट समानांतर चतुर्भुज में निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoints | PointF[] | तीन [`PointF`](../../pointf/) संरचनाओं की सरणी जो एक समानांतर चतुर्भुज को परिभाषित करती हैं जो खींचे गए मेटाफाइल का आकार और स्थान निर्धारित करती है। |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) संरचना जो मेटाफाइल के उस भाग को निर्दिष्ट करती है, जो उसके ऊपर-बाएँ कोने के सापेक्ष है, जिसे खींचना है। |
| unit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) enumeration का सदस्य जो उस माप इकाई को निर्दिष्ट करता है जिसका उपयोग यह निर्धारित करने के लिए किया जाता है कि मेटाफाइल का वह भाग जो *srcRect* पैरामीटर द्वारा निर्दिष्ट आयत में है, कितना है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |
| imageAttr | ImageAttributes | ड्रॉ की गई इमेज के लिए इमेज एट्रिब्यूट जानकारी निर्दिष्ट करने वाला [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_13}

एक चयनित आयत से [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट समानांतर चतुर्भुज में प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoints | PointF[] | तीन [`PointF`](../../pointf/) संरचनाओं की सरणी जो एक समानांतर चतुर्भुज को परिभाषित करती हैं जो खींचे गए मेटाफाइल का आकार और स्थान निर्धारित करती है। |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) संरचना जो मेटाफाइल के उस भाग को निर्दिष्ट करती है, जो उसके ऊपर-बाएँ कोने के सापेक्ष है, जिसे खींचना है। |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) enumeration का सदस्य जो उस माप इकाई को निर्दिष्ट करता है जिसका उपयोग यह निर्धारित करने के लिए किया जाता है कि मेटाफाइल का वह भाग जो *srcRect* पैरामीटर द्वारा निर्दिष्ट आयत में है, कितना है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_12}

एक चयनित आयत से S[`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट समानांतर चतुर्भुज में प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoints | PointF[] | तीन [`PointF`](../../pointf/) संरचनाओं की सरणी जो एक समानांतर चतुर्भुज को परिभाषित करती हैं जो खींचे गए मेटाफाइल का आकार और स्थान निर्धारित करती है। |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) संरचना जो मेटाफाइल के उस भाग को निर्दिष्ट करती है, जो उसके ऊपर-बाएँ कोने के सापेक्ष है, जिसे खींचना है। |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) enumeration का सदस्य जो उस माप इकाई को निर्दिष्ट करता है जिसका उपयोग यह निर्धारित करने के लिए किया जाता है कि मेटाफाइल का वह भाग जो *srcRect* पैरामीटर द्वारा निर्दिष्ट आयत में है, कितना है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_26}

एक चयनित आयत से [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट आयत में निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) संरचना जो खींचे गए मेटाफाइल का स्थान और आकार निर्दिष्ट करती है। |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) संरचना जो मेटाफाइल के उस भाग को निर्दिष्ट करती है, जो उसके ऊपर-बाएँ कोने के सापेक्ष है, जिसे खींचना है। |
| unit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) enumeration का सदस्य जो उस माप इकाई को निर्दिष्ट करता है जिसका उपयोग यह निर्धारित करने के लिए किया जाता है कि मेटाफाइल का वह भाग जो *srcRect* पैरामीटर द्वारा निर्दिष्ट आयत में है, कितना है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |
| imageAttr | ImageAttributes | ड्रॉ की गई इमेज के लिए इमेज एट्रिब्यूट जानकारी निर्दिष्ट करने वाला [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_25}

एक चयनित आयत से [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट आयत में प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) संरचना जो खींचे गए मेटाफाइल का स्थान और आकार निर्दिष्ट करती है। |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) संरचना जो मेटाफाइल के उस भाग को निर्दिष्ट करती है, जो उसके ऊपर-बाएँ कोने के सापेक्ष है, जिसे खींचना है। |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) enumeration का सदस्य जो उस माप इकाई को निर्दिष्ट करता है जिसका उपयोग यह निर्धारित करने के लिए किया जाता है कि मेटाफाइल का वह भाग जो *srcRect* पैरामीटर द्वारा निर्दिष्ट आयत में है, कितना है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_24}

एक चयनित आयत से [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट आयत में प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) संरचना जो खींचे गए मेटाफाइल का स्थान और आकार निर्दिष्ट करती है। |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) संरचना जो मेटाफाइल के उस भाग को निर्दिष्ट करती है, जो उसके ऊपर-बाएँ कोने के सापेक्ष है, जिसे खींचना है। |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) enumeration का सदस्य जो उस माप इकाई को निर्दिष्ट करता है जिसका उपयोग यह निर्धारित करने के लिए किया जाता है कि मेटाफाइल का वह भाग जो *srcRect* पैरामीटर द्वारा निर्दिष्ट आयत में है, कितना है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_17}

निर्दिष्ट [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट समानांतर चतुर्भुज में निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoints | PointF[] | तीन [`PointF`](../../pointf/) संरचनाओं की सरणी जो एक समानांतर चतुर्भुज को परिभाषित करती हैं जो खींचे गए मेटाफाइल का आकार और स्थान निर्धारित करती है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |
| imageAttr | ImageAttributes | ड्रॉ की गई इमेज के लिए इमेज एट्रिब्यूट जानकारी निर्दिष्ट करने वाला [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_32}

एक चयनित आयत से [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट आयत में निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) संरचना जो खींचे गए मेटाफाइल का स्थान और आकार निर्दिष्ट करती है। |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) संरचना जो मेटाफाइल के उस भाग को निर्दिष्ट करती है, जो उसके ऊपर-बाएँ कोने के सापेक्ष है, जिसे खींचना है। |
| unit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) enumeration का सदस्य जो उस माप इकाई को निर्दिष्ट करता है जिसका उपयोग यह निर्धारित करने के लिए किया जाता है कि मेटाफाइल का वह भाग जो *srcRect* पैरामीटर द्वारा निर्दिष्ट आयत में है, कितना है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |
| imageAttr | ImageAttributes | ड्रॉ की गई इमेज के लिए इमेज एट्रिब्यूट जानकारी निर्दिष्ट करने वाला [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_30}

एक चयनित आयत से [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट आयत में प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) संरचना जो खींचे गए मेटाफाइल का स्थान और आकार निर्दिष्ट करती है। |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) संरचना जो मेटाफाइल के उस भाग को निर्दिष्ट करती है, जो उसके ऊपर-बाएँ कोने के सापेक्ष है, जिसे खींचना है। |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) enumeration का सदस्य जो उस माप इकाई को निर्दिष्ट करता है जिसका उपयोग यह निर्धारित करने के लिए किया जाता है कि मेटाफाइल का वह भाग जो *srcRect* पैरामीटर द्वारा निर्दिष्ट आयत में है, कितना है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_2}

एक चयनित आयत से [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट बिंदु पर निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoint | Point | [`Point`](../../point/) संरचना जो खींचे गए मेटाफाइल के ऊपर-बाएँ कोने का स्थान निर्दिष्ट करती है। |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) संरचना जो मेटाफाइल के उस भाग को निर्दिष्ट करती है, जो उसके ऊपर-बाएँ कोने के सापेक्ष है, जिसे खींचना है। |
| unit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) enumeration का सदस्य जो उस माप इकाई को निर्दिष्ट करता है जिसका उपयोग यह निर्धारित करने के लिए किया जाता है कि मेटाफाइल का वह भाग जो *srcRect* पैरामीटर द्वारा निर्दिष्ट आयत में है, कितना है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |
| imageAttr | ImageAttributes | ड्रॉ की गई इमेज के लिए इमेज एट्रिब्यूट जानकारी निर्दिष्ट करने वाला [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_1}

एक चयनित आयत से [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट बिंदु पर प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoint | Point | [`Point`](../../point/) संरचना जो खींचे गए मेटाफाइल के ऊपर-बाएँ कोने का स्थान निर्दिष्ट करती है। |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) संरचना जो मेटाफाइल के उस भाग को निर्दिष्ट करती है, जो उसके ऊपर-बाएँ कोने के सापेक्ष है, जिसे खींचना है। |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) enumeration का सदस्य जो उस माप इकाई को निर्दिष्ट करता है जिसका उपयोग यह निर्धारित करने के लिए किया जाता है कि मेटाफाइल का वह भाग जो *srcRect* पैरामीटर द्वारा निर्दिष्ट आयत में है, कितना है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile}

एक चयनित आयत से [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट बिंदु पर प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoint | Point | [`Point`](../../point/) संरचना जो खींचे गए मेटाफाइल के ऊपर-बाएँ कोने का स्थान निर्दिष्ट करती है। |
| srcRect | Rectangle | [`Rectangle`](../../rectangle/) संरचना जो मेटाफाइल के उस भाग को निर्दिष्ट करती है, जो उसके ऊपर-बाएँ कोने के सापेक्ष है, जिसे खींचना है। |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) enumeration का सदस्य जो उस माप इकाई को निर्दिष्ट करता है जिसका उपयोग यह निर्धारित करने के लिए किया जाता है कि मेटाफाइल का वह भाग जो *srcRect* पैरामीटर द्वारा निर्दिष्ट आयत में है, कितना है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_28}

निर्दिष्ट [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट आयत में प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destRect | Rectangle | [`RectangleF`](../../rectanglef/) संरचना जो खींचे गए मेटाफाइल का स्थान और आकार निर्दिष्ट करती है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_8}

एक चयनित आयत से [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट बिंदु पर निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoint | PointF | [`PointF`](../../pointf/) संरचना जो खींचे गए Metafile के ऊपरी-बाएँ कोने का स्थान निर्दिष्ट करती है। |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) संरचना जो मेटाफाइल के उस भाग को निर्दिष्ट करती है, जो उसके ऊपर-बाएँ कोने के सापेक्ष है, जिसे खींचना है। |
| unit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) enumeration का सदस्य जो उस माप इकाई को निर्दिष्ट करता है जिसका उपयोग यह निर्धारित करने के लिए किया जाता है कि मेटाफाइल का वह भाग जो *srcRect* पैरामीटर द्वारा निर्दिष्ट आयत में है, कितना है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |
| imageAttr | ImageAttributes | ड्रॉ की गई इमेज के लिए इमेज एट्रिब्यूट जानकारी निर्दिष्ट करने वाला [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_7}

एक चयनित आयत से [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट बिंदु पर प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoint | PointF | [`PointF`](../../pointf/) संरचना जो खींचे गए Metafile के ऊपरी-बाएँ कोने का स्थान निर्दिष्ट करती है। |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) संरचना जो मेटाफाइल के उस भाग को निर्दिष्ट करती है, जो उसके ऊपर-बाएँ कोने के सापेक्ष है, जिसे खींचना है। |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) enumeration का सदस्य जो उस माप इकाई को निर्दिष्ट करता है जिसका उपयोग यह निर्धारित करने के लिए किया जाता है कि मेटाफाइल का वह भाग जो *srcRect* पैरामीटर द्वारा निर्दिष्ट आयत में है, कितना है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_6}

एक चयनित आयत से [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट बिंदु पर प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoint | PointF | [`PointF`](../../pointf/) संरचना जो खींचे गए Metafile के ऊपरी-बाएँ कोने का स्थान निर्दिष्ट करती है। |
| srcRect | RectangleF | System.Drawing.RectangleF संरचना जो मेटाफाइल के उस भाग को निर्दिष्ट करती है, जो उसके ऊपर-बाएँ कोने के सापेक्ष है, जिसे खींचना है। |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) enumeration का सदस्य जो उस माप इकाई को निर्दिष्ट करता है जिसका उपयोग यह निर्धारित करने के लिए किया जाता है कि मेटाफाइल का वह भाग जो *srcRect* पैरामीटर द्वारा निर्दिष्ट आयत में है, कितना है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_23}

निर्दिष्ट [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट समानांतर चतुर्भुज में निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destPoints | Point[] | तीन [`Point`](../../point/) संरचनाओं की सरणी जो एक समानांतर चतुर्भुज को परिभाषित करती हैं जो खींचे गए मेटाफाइल का आकार और स्थान निर्धारित करती है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |
| imageAttr | ImageAttributes | ड्रॉ की गई इमेज के लिए इमेज एट्रिब्यूट जानकारी निर्दिष्ट करने वाला [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_31}

एक चयनित आयत से [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट आयत में प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destRect | RectangleF | [`RectangleF`](../../rectanglef/) संरचना जो खींचे गए मेटाफाइल का स्थान और आकार निर्दिष्ट करती है। |
| srcRect | RectangleF | [`RectangleF`](../../rectanglef/) संरचना जो मेटाफाइल के उस भाग को निर्दिष्ट करती है, जो उसके ऊपर-बाएँ कोने के सापेक्ष है, जिसे खींचना है। |
| srcUnit | GraphicsUnit | [`GraphicsUnit`](../../graphicsunit/) enumeration का सदस्य जो उस माप इकाई को निर्दिष्ट करता है जिसका उपयोग यह निर्धारित करने के लिए किया जाता है कि मेटाफाइल का वह भाग जो *srcRect* पैरामीटर द्वारा निर्दिष्ट आयत में है, कितना है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_29}

निर्दिष्ट [`Metafile`](../../../aspose.drawing.imaging/metafile/) के रिकॉर्ड को एक-एक करके, एक कॉलबैक मेथड को भेजता है ताकि निर्दिष्ट आयत में निर्दिष्ट इमेज एट्रिब्यूट्स का उपयोग करके प्रदर्शित किया जा सके।

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) को सूचीबद्ध करने के लिए। |
| destRect | Rectangle | [`Rectangle`](../../rectangle/) संरचना जो खींचे गए मेटाफाइल का स्थान और आकार निर्दिष्ट करती है। |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) डेलीगेट जो उस मेथड को निर्दिष्ट करता है जहाँ Metafile रिकॉर्ड्स भेजे जाते हैं। |
| callbackData | IntPtr | आवश्यक लेकिन अनदेखा किया गया आंतरिक पॉइंटर। आप इस पैरामीटर के लिए शून्य पास कर सकते हैं। |
| imageAttr | ImageAttributes | ड्रॉ की गई इमेज के लिए इमेज एट्रिब्यूट जानकारी निर्दिष्ट करने वाला [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/)। |

### संबंधित देखें

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


