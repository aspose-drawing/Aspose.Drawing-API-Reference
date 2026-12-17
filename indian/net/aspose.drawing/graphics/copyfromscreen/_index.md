---
title: "Graphics.CopyFromScreen"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Graphics विधि। स्क्रीन से Graphics की ड्राइंग सतह तक पिक्सेल आयत के अनुरूप रंग डेटा का बिटब्लॉक ट्रांसफर करती है।"
type: docs
weight: 240
url: /hi/net/aspose.drawing/graphics/copyfromscreen/
---
## CopyFromScreen(Point, Point, Size) {#copyfromscreen}

स्क्रीन से ग्राफ़िक्स की ड्रॉइंग सतह तक पिक्सेल के आयत के अनुरूप रंग डेटा का बिट-ब्लॉक ट्रांसफ़र करता है।

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| upperLeftSource | Point | स्रोत आयत के ऊपरी-बाएँ कोने पर बिंदु। |
| upperLeftDestination | Point | गंतव्य आयत के ऊपरी-बाएँ कोने पर बिंदु। |
| blockRegionSize | आकार | ट्रांसफर किए जाने वाले क्षेत्र का आकार। |

### संबंधित देखें

* struct [Point](../../point/)
* struct [Size](../../size/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(int, int, int, int, Size, CopyPixelOperation) {#copyfromscreen_2}

स्क्रीन से ग्राफ़िक्स की ड्रॉइंग सतह तक पिक्सेल के आयत के अनुरूप रंग डेटा का बिट-ब्लॉक ट्रांसफ़र करता है।

```csharp
public void CopyFromScreen(int sourceX, int sourceY, int destinationX, int destinationY, 
    Size blockRegionSize, CopyPixelOperation copyPixelOperation)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| sourceX | Int32 | स्रोत आयत के ऊपरी-बाएँ कोने पर स्थित बिंदु का x-निर्देशांक। |
| sourceY | Int32 | स्रोत आयत के ऊपरी-बाएँ कोने पर स्थित बिंदु का y-निर्देशांक। |
| destinationX | Int32 | गंतव्य आयत के ऊपरी-बाएँ कोने पर स्थित बिंदु का x-निर्देशांक। |
| destinationY | Int32 | गंतव्य आयत के ऊपरी-बाएँ कोने पर स्थित बिंदु का y-निर्देशांक। |
| blockRegionSize | आकार | ट्रांसफर किए जाने वाले क्षेत्र का आकार। |
| copyPixelOperation | CopyPixelOperation | [`CopyPixelOperation`](../../copypixeloperation/) मानों में से एक। |

### संबंधित देखें

* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(Point, Point, Size, CopyPixelOperation) {#copyfromscreen_1}

स्क्रीन से ग्राफ़िक्स की ड्रॉइंग सतह तक पिक्सेल के आयत के अनुरूप रंग डेटा का बिट-ब्लॉक ट्रांसफ़र करता है।

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize, 
    CopyPixelOperation copyPixelOperation)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| upperLeftSource | Point | स्रोत आयत के ऊपरी-बाएँ कोने पर बिंदु। |
| upperLeftDestination | Point | गंतव्य आयत के ऊपरी-बाएँ कोने पर बिंदु। |
| blockRegionSize | आकार | स्थानांतरण के लिए निर्धारित क्षेत्र का आकार। |
| copyPixelOperation | CopyPixelOperation | [`CopyPixelOperation`](../../copypixeloperation/) मानों में से एक। |

### संबंधित देखें

* struct [Point](../../point/)
* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


