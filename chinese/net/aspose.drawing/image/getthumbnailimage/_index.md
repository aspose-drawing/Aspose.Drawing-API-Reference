---
title: "Image.GetThumbnailImage"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Image 方法。返回此 Image 的缩略图。"
type: docs
weight: 230
url: /zh/net/aspose.drawing/image/getthumbnailimage/
---
## Image.GetThumbnailImage method

返回此图像的缩略图。

```csharp
public Image GetThumbnailImage(int thumbWidth, int thumbHeight, GetThumbnailImageAbort callback, 
    IntPtr callbackData)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| thumbWidth | Int32 | 请求的缩略图像的宽度（以像素为单位）。 |
| thumbHeight | Int32 | 请求的缩略图像的高度（以像素为单位）。 |
| callback | GetThumbnailImageAbort | 一个 [`GetThumbnailImageAbort`](../../image.getthumbnailimageabort/) 委托。注意，您必须创建一个委托并将该委托的引用作为 *callback* 参数传递，但该委托未被使用。 |
| callbackData | IntPtr | 必须为零。 |

### 返回值

一个表示缩略图的 Image。

### 另请参阅

* delegate [GetThumbnailImageAbort](../../image.getthumbnailimageabort/)
* class [Image](../)
* namespace [Aspose.Drawing](../../image/)
* assembly [Aspose.Drawing.Common](../../../)


