---
title: "类 Image"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "System.Drawing.Image 类。一个抽象基类，提供对 Bitmap 和 Metafile 派生类的功能。"
type: docs
weight: 570
url: /zh/net/system.drawing/image/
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
| [Flags](../../system.drawing/image/flags/) { get; } | 获取表示此 Image 的 [`ImageFlags`](../../system.drawing.imaging/imageflags/) 位组合的整数。 |
| abstract [FrameDimensionsList](../../system.drawing/image/framedimensionslist/) { get; } | 获取一个 GUID 数组，表示此 Image 中帧的尺寸。 |
| abstract [Height](../../system.drawing/image/height/) { get; } | 获取此图像的高度（以像素为单位）。 |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | 获取此图像的水平分辨率（每英寸像素数）。 |
| abstract [Palette](../../system.drawing/image/palette/) { get; set; } | 获取或设置此图像使用的颜色调色板。 |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | 获取此图像的宽度和高度。 |
| abstract [PixelFormat](../../system.drawing/image/pixelformat/) { get; } | 获取此图像的像素格式。 |
| abstract [PropertyIdList](../../system.drawing/image/propertyidlist/) { get; } | 获取存储在此图像中的属性项的 ID。 |
| abstract [PropertyItems](../../system.drawing/image/propertyitems/) { get; } | 获取存储在此图像中的所有属性项（元数据）。 |
| abstract [RawFormat](../../system.drawing/image/rawformat/) { get; } | 获取此图像的文件格式。 |
| [Size](../../system.drawing/image/size/) { get; } | 获取此图像的宽度和高度（以像素为单位）。 |
| [Tag](../../system.drawing/image/tag/) { get; set; } | 获取或设置提供图像附加数据的对象。 |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | 获取此图像的垂直分辨率（每英寸像素数）。 |
| abstract [Width](../../system.drawing/image/width/) { get; } | 获取此图像的宽度（以像素为单位）。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [FromFile](../../system.drawing/image/fromfile/)(string) | 从指定文件创建图像。 |
| static [FromStream](../../system.drawing/image/fromstream/#fromstream)(Stream) | 从指定的数据流创建图像。 |
| static [FromStream](../../system.drawing/image/fromstream/#fromstream_1)(Stream, bool) | 从指定的数据流创建图像，可选择使用该流中嵌入的颜色管理信息。 |
| [Clone](../../system.drawing/image/clone/)() | 创建此图像的精确副本。 |
| virtual [Dispose](../../system.drawing/image/dispose/)() | 释放此图像使用的所有资源。 |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | 获取图像在指定单位下的边界。 |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | 返回指定维度的帧数。 |
| abstract [GetPropertyItem](../../system.drawing/image/getpropertyitem/)(int) | 获取此图像中指定的属性项。 |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | 返回此图像的缩略图。 |
| abstract [RemovePropertyItem](../../system.drawing/image/removepropertyitem/)(int) | 从此图像中移除指定的属性项。 |
| abstract [RotateFlip](../../system.drawing/image/rotateflip/)(RotateFlipType) | 此方法可旋转、翻转或同时旋转和翻转图像。 |
| [Save](../../system.drawing/image/save/#save_2)(string) | 将此图像保存到指定的文件或流。 |
| [Save](../../system.drawing/image/save/#save_1)(Stream, ImageFormat) | 将此图像以指定格式保存到指定的流。 |
| [Save](../../system.drawing/image/save/#save_4)(string, ImageFormat) | 将此 Image 保存到指定文件中，使用指定的格式。 |
| [Save](../../system.drawing/image/save/#save)(Stream, ImageCodecInfo, EncoderParameters) | 将此图像保存到指定的流中，使用指定的编码器和图像编码器参数。 |
| [Save](../../system.drawing/image/save/#save_3)(string, ImageCodecInfo, EncoderParameters) | 将此 Image 保存到指定文件中，使用指定的编码器和图像编码器参数。 |
| [SaveAdd](../../system.drawing/image/saveadd/#saveadd_1)(EncoderParameters) | 向先前调用 Image.Save(...) 方法时指定的文件或流中添加帧。使用此方法可将多帧图像中选定的帧保存到另一个多帧图像中。 |
| [SaveAdd](../../system.drawing/image/saveadd/#saveadd)(Image, EncoderParameters) | 向先前调用 Image.Save(...) 方法时指定的文件或流中添加帧。 |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | 选择由维度和索引指定的帧。 |
| abstract [SetPropertyItem](../../system.drawing/image/setpropertyitem/)(PropertyItem) | 在此 Image 中存储属性项（元数据的一部分）。 |
| static [FromHbitmap](../../system.drawing/image/fromhbitmap/)(IntPtr) | 从 GDI 位图的句柄创建 Bitmap。 |
| static [GetPixelFormatSize](../../system.drawing/image/getpixelformatsize/)(PixelFormat) | 返回指定像素格式的颜色深度（每像素位数）。 |
| static [IsAlphaPixelFormat](../../system.drawing/image/isalphapixelformat/)(PixelFormat) | 返回一个值，指示此 Image 的像素格式是否包含 alpha 信息。 |

## 其他成员

| 名称 | 描述 |
| --- | --- |
| delegate [GetThumbnailImageAbort](../../system.drawing/image.getthumbnailimageabort) | 提供一个回调方法，用于确定何时应提前取消执行 [`GetThumbnailImage`](./getthumbnailimage/) 方法。 |

### 另请参阅

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


