---
title: "类 Metafile"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Imaging.Metafile 类。定义图形元文件。元文件包含描述一系列图形操作的记录，这些操作可以被记录、构建并回放显示。此类不可继承。"
type: docs
weight: 770
url: /zh/net/aspose.drawing.imaging/metafile/
---
## Metafile class

定义图形元文件。元文件包含描述一系列图形操作的记录，这些操作可以被记录（构造）并回放（显示）。此类不可继承。

```csharp
public sealed class Metafile : Image
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Metafile](metafile/#constructor_2)(Stream) | 从指定的数据流初始化 `Metafile` 类的新实例。 |
| [Metafile](metafile/#constructor_6)(string) | 从指定的文件名初始化 `Metafile` 类的新实例。 |
| [Metafile](metafile/#constructor_1)(IntPtr, bool) | 从指定的句柄初始化 `Metafile` 类的新实例。 |
| [Metafile](metafile/#constructor)(IntPtr, EmfType) | 从指定的设备上下文句柄和指定的 EmfType 枚举（用于指定 Metafile 的格式）初始化 `Metafile` 类的新实例。 |
| [Metafile](metafile/#constructor_3)(Stream, IntPtr) | 从指定的数据流和 Windows 设备上下文句柄初始化 `Metafile` 类的新实例。 /&gt;. |
| [Metafile](metafile/#constructor_7)(string, IntPtr) | 从指定的文件名初始化 `Metafile` 类的新实例。 |
| [Metafile](metafile/#constructor_4)(Stream, IntPtr, EmfType) | 从指定的数据流、Windows 设备上下文句柄和指定的 EmfType 枚举（用于指定 Metafile 的格式）初始化 `Metafile` 类的新实例。 |
| [Metafile](metafile/#constructor_5)(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) | 从指定的数据流、Windows 设备上下文句柄和指定的 EmfType 枚举（用于指定 Metafile 的格式）初始化 `Metafile` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | 获取表示此 Image 的位组合的整数，组合来自 [`ImageFlags`](../imageflags/)。 |
| override [FrameDimensionsList](../../aspose.drawing.imaging/metafile/framedimensionslist/) { get; } | 获取一个 GUID 数组，表示此 Image 中帧的尺寸。 |
| override [Height](../../aspose.drawing.imaging/metafile/height/) { get; } | 获取此 Metafile 的高度（像素）。 |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | 获取此图像的水平分辨率（每英寸像素数）。 |
| override [Palette](../../aspose.drawing.imaging/metafile/palette/) { get; set; } | 获取或设置此图像使用的颜色调色板。 |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | 获取此图像的宽度和高度。 |
| override [PixelFormat](../../aspose.drawing.imaging/metafile/pixelformat/) { get; } | 获取此图像的像素格式。 |
| override [PropertyIdList](../../aspose.drawing.imaging/metafile/propertyidlist/) { get; } | 获取存储在此图像中的属性项的 ID。 |
| override [PropertyItems](../../aspose.drawing.imaging/metafile/propertyitems/) { get; } | 获取存储在此图像中的所有属性项（元数据）。 |
| override [RawFormat](../../aspose.drawing.imaging/metafile/rawformat/) { get; } | 获取此图像的文件格式。 |
| [Size](../../aspose.drawing/image/size/) { get; } | 获取此图像的宽度和高度（以像素为单位）。 |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | 获取或设置提供图像附加数据的对象。 |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | 获取此图像的垂直分辨率（每英寸像素数）。 |
| override [Width](../../aspose.drawing.imaging/metafile/width/) { get; } | 获取此 Metafile 的宽度（像素）。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | 创建此图像的精确副本。 |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | 释放此图像使用的所有资源。 |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | 获取图像在指定单位下的边界。 |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | 返回指定维度的帧数。 |
| [GetHenhmetafile](../../aspose.drawing.imaging/metafile/gethenhmetafile/)() | 返回指向增强 Metafile 的 Windows 句柄。 |
| [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/)() | 返回与此 Metafile 关联的 MetafileHeader。 |
| override [GetPropertyItem](../../aspose.drawing.imaging/metafile/getpropertyitem/)(int) | 获取此图像中指定的属性项。 |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | 返回此图像的缩略图。 |
| [PlayRecord](../../aspose.drawing.imaging/metafile/playrecord/)(EmfPlusRecordType, int, int, byte[]) | 播放单个 metafile 记录。 |
| override [RemovePropertyItem](../../aspose.drawing.imaging/metafile/removepropertyitem/)(int) | 从此图像中移除指定的属性项。 |
| override [RotateFlip](../../aspose.drawing.imaging/metafile/rotateflip/)(RotateFlipType) | 此方法可旋转、翻转或同时旋转和翻转图像。 |
| [Save](../../aspose.drawing/image/save/)(string) | 将此图像保存到指定的文件或流。 |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | 将此图像以指定格式保存到指定的流。 |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | 将此 Image 保存到指定文件中，使用指定的格式。 |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | 将此图像保存到指定的流中，使用指定的编码器和图像编码器参数。 |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | 将此 Image 保存到指定文件中，使用指定的编码器和图像编码器参数。 |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | 向先前调用 Image.Save(...) 方法时指定的文件或流中添加帧。使用此方法可将多帧图像中选定的帧保存到另一个多帧图像中。 |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | 向先前调用 Image.Save(...) 方法时指定的文件或流中添加帧。 |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | 选择由维度和索引指定的帧。 |
| override [SetPropertyItem](../../aspose.drawing.imaging/metafile/setpropertyitem/)(PropertyItem) | 在此 Image 中存储属性项（元数据的一部分）。 |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader)(Stream) | 返回与指定 Metafile 关联的 MetafileHeader。 |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader_1)(string) | 返回与指定 Metafile 关联的 MetafileHeader。 |

### 另请参阅

* class [Image](../../aspose.drawing/image/)
* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


