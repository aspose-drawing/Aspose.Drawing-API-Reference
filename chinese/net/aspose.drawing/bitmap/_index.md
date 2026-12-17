---
title: "类 Bitmap"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Bitmap 类。封装由图形图像的像素数据及其属性组成的位图。Bitmap 是用于处理像素数据定义的图像的对象。"
type: docs
weight: 10
url: /zh/net/aspose.drawing/bitmap/
---
## Bitmap class

封装了位图，该位图由图形图像的像素数据及其属性组成。`Bitmap` 是用于处理像素数据定义的图像的对象。

```csharp
public class Bitmap : Image
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Bitmap](bitmap/#constructor)(Image) | 从指定的现有图像初始化 `Bitmap` 类的新实例。 |
| [Bitmap](bitmap/#constructor_6)(Stream) | 从指定的数据流初始化 `Bitmap` 类的新实例。 |
| [Bitmap](bitmap/#constructor_8)(string) | 从指定的文件初始化 `Bitmap` 类的新实例。 |
| [Bitmap](bitmap/#constructor_1)(Image, Size) | 从指定的现有图像初始化 `Bitmap` 类的新实例，并按指定大小进行缩放。 |
| [Bitmap](bitmap/#constructor_3)(int, int) | 使用指定的大小初始化 `Bitmap` 类的新实例。 |
| [Bitmap](bitmap/#constructor_7)(Stream, bool) | 从指定的数据流初始化 `Bitmap` 类的新实例。 |
| [Bitmap](bitmap/#constructor_9)(string, bool) | 从指定的文件初始化 `Bitmap` 类的新实例。 |
| [Bitmap](bitmap/#constructor_2)(Image, int, int) | 从指定的现有图像初始化 `Bitmap` 类的新实例，并按指定大小进行缩放。 |
| [Bitmap](bitmap/#constructor_4)(int, int, PixelFormat) | 使用指定的大小和格式初始化 `Bitmap` 类的新实例。 |
| [Bitmap](bitmap/#constructor_5)(int, int, int, PixelFormat, int[]) | 使用指定的大小和像素数据初始化 `Bitmap` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | 获取表示此 Image 的 [`ImageFlags`](../../aspose.drawing.imaging/imageflags/) 位组合的整数。 |
| override [FrameDimensionsList](../../aspose.drawing/bitmap/framedimensionslist/) { get; } | 获取一个 GUID 数组，表示此 Image 中帧的尺寸。 |
| override [Height](../../aspose.drawing/bitmap/height/) { get; } | 获取此 Bitmap 的高度（像素）。 |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | 获取此图像的水平分辨率（每英寸像素数）。 |
| override [Palette](../../aspose.drawing/bitmap/palette/) { get; set; } | 获取或设置此图像使用的颜色调色板。 |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | 获取此图像的宽度和高度。 |
| override [PixelFormat](../../aspose.drawing/bitmap/pixelformat/) { get; } | 获取此图像的像素格式。 |
| override [PropertyIdList](../../aspose.drawing/bitmap/propertyidlist/) { get; } | 获取存储在此图像中的属性项的 ID。 |
| override [PropertyItems](../../aspose.drawing/bitmap/propertyitems/) { get; } | 获取存储在此图像中的所有属性项（元数据）。 |
| override [RawFormat](../../aspose.drawing/bitmap/rawformat/) { get; } | 获取此图像的文件格式。 |
| [Size](../../aspose.drawing/image/size/) { get; } | 获取此图像的宽度和高度（以像素为单位）。 |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | 获取或设置提供图像附加数据的对象。 |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | 获取此图像的垂直分辨率（每英寸像素数）。 |
| override [Width](../../aspose.drawing/bitmap/width/) { get; } | 获取此 Bitmap 的宽度（像素）。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | 创建此图像的精确副本。 |
| [Clone](../../aspose.drawing/bitmap/clone/#clone)(Rectangle, PixelFormat) | 创建此 Bitmap 中由 Rectangle 结构定义且具有指定 PixelFormat 枚举的区域的副本。 |
| [Clone](../../aspose.drawing/bitmap/clone/#clone_1)(RectangleF, PixelFormat) | 创建此 Bitmap 中使用指定 PixelFormat 枚举定义的区域的副本。 |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | 释放此图像使用的所有资源。 |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | 获取图像在指定单位下的边界。 |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | 返回指定维度的帧数。 |
| [GetPixel](../../aspose.drawing/bitmap/getpixel/)(int, int) | 获取此 Bitmap 中指定像素的颜色。 |
| override [GetPropertyItem](../../aspose.drawing/bitmap/getpropertyitem/)(int) | 获取此图像中指定的属性项。 |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | 返回此图像的缩略图。 |
| [LockBits](../../aspose.drawing/bitmap/lockbits/)(Rectangle, ImageLockMode, PixelFormat) | 将 Bitmap 锁定到系统内存中。 |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent)() | 使此 Bitmap 的指定颜色变为透明。 |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent_1)(Color) | 使此 Bitmap 的指定颜色变为透明。 |
| [ReadArgb32Pixels](../../aspose.drawing/bitmap/readargb32pixels/)(int[]) | 以 ARGB32 格式读取位图像素到给定数组中。 |
| override [RemovePropertyItem](../../aspose.drawing/bitmap/removepropertyitem/)(int) | 从此图像中移除指定的属性项。 |
| override [RotateFlip](../../aspose.drawing/bitmap/rotateflip/)(RotateFlipType) | 此方法可旋转、翻转或同时旋转和翻转图像。 |
| [Save](../../aspose.drawing/image/save/)(string) | 将此图像保存到指定的文件或流。 |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | 将此图像以指定格式保存到指定的流。 |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | 将此 Image 保存到指定文件中，使用指定的格式。 |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | 将此图像保存到指定的流中，使用指定的编码器和图像编码器参数。 |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | 将此 Image 保存到指定文件中，使用指定的编码器和图像编码器参数。 |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | 向先前调用 Image.Save(...) 方法时指定的文件或流中添加帧。使用此方法可将多帧图像中选定的帧保存到另一个多帧图像中。 |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | 向先前调用 Image.Save(...) 方法时指定的文件或流中添加帧。 |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | 选择由维度和索引指定的帧。 |
| [SetPixel](../../aspose.drawing/bitmap/setpixel/)(int, int, Color) | 设置此 Bitmap 中指定像素的颜色。 |
| override [SetPropertyItem](../../aspose.drawing/bitmap/setpropertyitem/)(PropertyItem) | 在此 Image 中存储属性项（元数据的一部分）。 |
| [SetResolution](../../aspose.drawing/bitmap/setresolution/)(float, float) | 设置此 Bitmap 的分辨率。 |
| [UnlockBits](../../aspose.drawing/bitmap/unlockbits/)(BitmapData) | 从系统内存中解锁此 Bitmap。 |
| [WriteArgb32Pixels](../../aspose.drawing/bitmap/writeargb32pixels/)(int[]) | 将像素写入位图。 |

### 另请参阅

* class [Image](../image/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


