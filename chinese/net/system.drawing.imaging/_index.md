---
title: "System.Drawing.Imaging"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Imaging 命名空间提供高级 GDI 成像功能。基本图形功能由 Drawing 命名空间提供。"
type: docs
weight: 40
url: /zh/net/system.drawing.imaging/
---
Imaging 命名空间提供先进的 GDI+ 成像功能。基本图形功能由 Drawing 命名空间提供。

## 类

| 类 | 描述 |
| --- | --- |
| [BitmapData](./bitmapdata/) | 指定位图图像的属性。BitmapData 类由 Bitmap 类的 LockBits 和 UnlockBits 方法使用。不可继承。 |
| [ColorMap](./colormap/) | 定义颜色转换映射。ImageAttributes 类的多个方法通过使用颜色重新映射表（即 ColorMap 结构数组）来调整图像颜色。不可继承。 |
| [ColorMatrix](./colormatrix/) | 定义一个 5×5 矩阵，包含 RGBA 空间的坐标。ImageAttributes 类的多个方法通过使用颜色矩阵来调整图像颜色。此类不可继承。 |
| [ColorPalette](./colorpalette/) | 定义组成调色板的颜色数组。这些颜色为 32 位 ARGB 颜色。不可继承。 |
| [Encoder](./encoder/) | Encoder 对象封装了全局唯一标识符 (GUID)，用于标识图像编码器参数的类别。 |
| [EncoderParameter](./encoderparameter/) | 用于向图像编码器传递一个值或一组值。 |
| [EncoderParameters](./encoderparameters/) | 封装了 EncoderParameter 对象的数组。 |
| [FrameDimension](./framedimension/) | 提供获取图像帧维度的属性。不可继承。 |
| [ImageAttributes](./imageattributes/) | 包含有关在渲染过程中如何操作位图和元文件颜色的信息。 |
| [ImageCodecInfo](./imagecodecinfo/) | ImageCodecInfo 类提供必要的存储成员和方法，以检索有关已安装图像编码器和解码器（称为编解码器）的所有相关信息。不可继承。 |
| [ImageFormat](./imageformat/) | 指定图像的文件格式。不可继承。 |
| [Metafile](./metafile/) | 定义图形元文件。元文件包含描述一系列图形操作的记录，这些操作可以被记录（构造）并回放（显示）。此类不可继承。 |
| [MetafileHeader](./metafileheader/) | 包含关联 Metafile 的属性。不可继承。 |
| [MetaHeader](./metaheader/) | 包含有关 Windows 格式 (WMF) 元文件的信息。 |
| [PlayRecordCallback](./playrecordcallback/) | 此委托未使用。有关枚举元文件记录的示例，请参阅 [`EnumerateMetafile`](../system.drawing/graphics/enumeratemetafile/)。 |
| [PropertyItem](./propertyitem/) | 封装要包含在图像文件中的元数据属性。不可继承。 |
| [WmfPlaceableFileHeader](./wmfplaceablefileheader/) | 定义可放置的元文件。不可继承。 |
## 枚举

| 枚举 | 描述 |
| --- | --- |
| [ColorAdjustType](./coloradjusttype/) | 指定哪些 GDI+ 对象使用颜色调整信息。 |
| [ColorChannelFlag](./colorchannelflag/) | 指定 CMYK（青色、品红、黄色、黑色）颜色空间中的各个通道。此枚举由 [`SetOutputChannel`](../system.drawing.imaging/imageattributes/setoutputchannel/) 方法使用。 |
| [ColorMatrixFlag](./colormatrixflag/) | 指定将受到 ImageAttributes 的颜色和灰度调整设置影响的图像和颜色类型。 |
| [EmfPlusRecordType](./emfplusrecordtype/) | 指定可用于元文件读取和写入图形命令的方法。 |
| [EmfType](./emftype/) | 指定放置在增强型元文件 (EMF) 文件中的记录性质。此枚举被 Metafile 类的多个构造函数使用。 |
| [EncoderValue](./encodervalue/) | 用于在使用 EncoderParameters 方法时指定传递给 JPEG 或 TIFF 图像编码器的参数值。 |
| [ImageFlags](./imageflags/) | 指定 [`Image`](../system.drawing/image/) 对象中包含的像素数据的属性。Flags 属性返回此枚举的成员。此枚举具有 FlagsAttribute 特性，允许对其成员值进行按位组合。 |
| [ImageLockMode](./imagelockmode/) | 指定传递给 [`LockBits`](../system.drawing/bitmap/lockbits/) 方法的 flags 参数的标志。[`LockBits`](../system.drawing/bitmap/lockbits/) 方法锁定图像的一部分，以便您可以读取或写入像素数据。 |
| [MetafileFrameUnit](./metafileframeunit/) | 指定用于对元文件进行尺寸和位置设置的矩形的计量单位。此单位在创建 Metafile 对象时指定。 |
| [MetafileType](./metafiletype/) | 指定元文件的类型。 |
| [PixelFormat](./pixelformat/) | 指定图像中每个像素的颜色数据格式。 |


