---
title: "类 Image"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Image 类。一个抽象基类，提供 Bitmap 和 Metafile 派生类的功能。"
type: docs
weight: 550
url: /zh/net/aspose.drawing/image/
---
## Image class

一个抽象基类，提供对 Bitmap 和 Metafile 派生类的功能。

```csharp
public abstract class Image : IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Image](image/)() | 初始化 `Image` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | 获取表示此 Image 的 [`ImageFlags`](../../aspose.drawing.imaging/imageflags/) 位组合的整数。 |
| abstract [FrameDimensionsList](../../aspose.drawing/image/framedimensionslist/) { get; } | 获取一个 GUID 数组，表示此 Image 中帧的尺寸。 |
| abstract [Height](../../aspose.drawing/image/height/) { get; } | 获取此图像的高度（以像素为单位）。 |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | 获取此图像的水平分辨率（每英寸像素数）。 |
| abstract [Palette](../../aspose.drawing/image/palette/) { get; set; } | 获取或设置此图像使用的颜色调色板。 |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | 获取此图像的宽度和高度。 |
| abstract [PixelFormat](../../aspose.drawing/image/pixelformat/) { get; } | 获取此图像的像素格式。 |
| abstract [PropertyIdList](../../aspose.drawing/image/propertyidlist/) { get; } | 获取存储在此图像中的属性项的 ID。 |
| abstract [PropertyItems](../../aspose.drawing/image/propertyitems/) { get; } | 获取存储在此图像中的所有属性项（元数据）。 |
| abstract [RawFormat](../../aspose.drawing/image/rawformat/) { get; } | 获取此图像的文件格式。 |
| [Size](../../aspose.drawing/image/size/) { get; } | 获取此图像的宽度和高度（以像素为单位）。 |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | 获取或设置提供图像附加数据的对象。 |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | 获取此图像的垂直分辨率（每英寸像素数）。 |
| abstract [Width](../../aspose.drawing/image/width/) { get; } | 获取此图像的宽度（以像素为单位）。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [FromFile](../../aspose.drawing/image/fromfile/)(string) | 从指定文件创建图像。 |
| static [FromStream](../../aspose.drawing/image/fromstream/#fromstream)(Stream) | 从指定的数据流创建图像。 |
| static [FromStream](../../aspose.drawing/image/fromstream/#fromstream_1)(Stream, bool) | 从指定的数据流创建图像，可选择使用该流中嵌入的颜色管理信息。 |
| [Clone](../../aspose.drawing/image/clone/)() | 创建此图像的精确副本。 |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | 释放此图像使用的所有资源。 |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | 获取图像在指定单位下的边界。 |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | 返回指定维度的帧数。 |
| abstract [GetPropertyItem](../../aspose.drawing/image/getpropertyitem/)(int) | 获取此图像中指定的属性项。 |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | 返回此图像的缩略图。 |
| abstract [RemovePropertyItem](../../aspose.drawing/image/removepropertyitem/)(int) | 从此图像中移除指定的属性项。 |
| abstract [RotateFlip](../../aspose.drawing/image/rotateflip/)(RotateFlipType) | 此方法可旋转、翻转或同时旋转和翻转图像。 |
| [Save](../../aspose.drawing/image/save/#save_2)(string) | 将此图像保存到指定的文件或流。 |
| [Save](../../aspose.drawing/image/save/#save_1)(Stream, ImageFormat) | 将此图像以指定格式保存到指定的流。 |
| [Save](../../aspose.drawing/image/save/#save_4)(string, ImageFormat) | 将此 Image 保存到指定文件中，使用指定的格式。 |
| [Save](../../aspose.drawing/image/save/#save)(Stream, ImageCodecInfo, EncoderParameters) | 将此图像保存到指定的流中，使用指定的编码器和图像编码器参数。 |
| [Save](../../aspose.drawing/image/save/#save_3)(string, ImageCodecInfo, EncoderParameters) | 将此 Image 保存到指定文件中，使用指定的编码器和图像编码器参数。 |
| [SaveAdd](../../aspose.drawing/image/saveadd/#saveadd_1)(EncoderParameters) | 向先前调用 Image.Save(...) 方法时指定的文件或流中添加帧。使用此方法可将多帧图像中选定的帧保存到另一个多帧图像中。 |
| [SaveAdd](../../aspose.drawing/image/saveadd/#saveadd)(Image, EncoderParameters) | 向先前调用 Image.Save(...) 方法时指定的文件或流中添加帧。 |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | 选择由维度和索引指定的帧。 |
| abstract [SetPropertyItem](../../aspose.drawing/image/setpropertyitem/)(PropertyItem) | 在此 Image 中存储属性项（元数据的一部分）。 |
| static [FromHbitmap](../../aspose.drawing/image/fromhbitmap/)(IntPtr) | 从 GDI 位图的句柄创建 Bitmap。 |
| static [GetPixelFormatSize](../../aspose.drawing/image/getpixelformatsize/)(PixelFormat) | 返回指定像素格式的颜色深度（每像素位数）。 |
| static [IsAlphaPixelFormat](../../aspose.drawing/image/isalphapixelformat/)(PixelFormat) | 返回一个值，指示此 Image 的像素格式是否包含 alpha 信息。 |

## 其他成员

| 名称 | 描述 |
| --- | --- |
| delegate [GetThumbnailImageAbort](../../aspose.drawing/image.getthumbnailimageabort) | 提供一个回调方法，用于确定何时应提前取消执行 [`GetThumbnailImage`](./getthumbnailimage/) 方法。 |

### 另请参阅

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


