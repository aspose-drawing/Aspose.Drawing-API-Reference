---
title: "Image.GetThumbnailImage"
second_title: "Aspose.Drawing के लिए .NET API संदर्भ"
description: "Image method. इस Image के लिए थंबनेल लौटाता है।"
type: docs
weight: 230
url: /hi/net/aspose.drawing/image/getthumbnailimage/
---
## Image.GetThumbnailImage method

इस Image के लिए एक थंबनेल लौटाता है।

```csharp
public Image GetThumbnailImage(int thumbWidth, int thumbHeight, GetThumbnailImageAbort callback, 
    IntPtr callbackData)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| thumbWidth | Int32 | अनुरोधित थंबनेल छवि की चौड़ाई, पिक्सेल में। |
| thumbHeight | Int32 | अनुरोधित थंबनेल छवि की ऊँचाई, पिक्सेल में। |
| callback | GetThumbnailImageAbort | एक [`GetThumbnailImageAbort`](../../image.getthumbnailimageabort/) डेलीगेट। नोट आपको एक डेलीगेट बनाना होगा और डेलीगेट का रेफ़रेंस *callback* पैरामीटर के रूप में पास करना होगा, लेकिन डेलीगेट का उपयोग नहीं किया जाता। |
| callbackData | IntPtr | शून्य होना चाहिए। |

### रिटर्न मान

एक Image जो थंबनेल का प्रतिनिधित्व करता है।

### संबंधित देखें

* delegate [GetThumbnailImageAbort](../../image.getthumbnailimageabort/)
* class [Image](../)
* namespace [Aspose.Drawing](../../image/)
* assembly [Aspose.Drawing.Common](../../../)


