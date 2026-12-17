---
title: "类 ImageAttributes"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Imaging.ImageAttributes 类。包含有关在渲染期间如何操作位图和元文件颜色的信息"
type: docs
weight: 710
url: /zh/net/aspose.drawing.imaging/imageattributes/
---
## ImageAttributes class

包含有关在渲染过程中如何操作位图和元文件颜色的信息。

```csharp
public sealed class ImageAttributes : IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ImageAttributes](imageattributes/)() | 初始化 `ImageAttributes` 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [ClearBrushRemapTable](../../aspose.drawing.imaging/imageattributes/clearbrushremaptable/)() | 清除此 ImageAttributes 对象的画笔颜色映射表。 |
| [ClearColorKey](../../aspose.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey)() | 清除默认类别的颜色键（透明度范围）。 |
| [ClearColorKey](../../aspose.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey_1)(ColorAdjustType) | 清除指定类别的颜色键（透明度范围）。 |
| [ClearColorMatrix](../../aspose.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix)() | 清除默认类别的颜色调整矩阵。 |
| [ClearColorMatrix](../../aspose.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix_1)(ColorAdjustType) | 清除指定类别的颜色调整矩阵。 |
| [ClearGamma](../../aspose.drawing.imaging/imageattributes/cleargamma/#cleargamma)() | 禁用默认类别的伽马校正。 |
| [ClearGamma](../../aspose.drawing.imaging/imageattributes/cleargamma/#cleargamma_1)(ColorAdjustType) | 禁用指定类别的伽马校正。 |
| [ClearNoOp](../../aspose.drawing.imaging/imageattributes/clearnoop/#clearnoop)() | 清除默认类别的 NoOp 设置。 |
| [ClearNoOp](../../aspose.drawing.imaging/imageattributes/clearnoop/#clearnoop_1)(ColorAdjustType) | 清除指定类别的 NoOp 设置。 |
| [ClearOutputChannel](../../aspose.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel)() | 清除默认类别的 CMYK（青色-品红-黄色-黑色）输出通道设置。 |
| [ClearOutputChannel](../../aspose.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel_1)(ColorAdjustType) | 清除指定类别的（青色-品红-黄色-黑色）输出通道设置。 |
| [ClearOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile)() | 清除默认类别的输出通道颜色配置文件设置。 |
| [ClearOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile_1)(ColorAdjustType) | 清除指定类别的输出通道颜色配置文件设置。 |
| [ClearRemapTable](../../aspose.drawing.imaging/imageattributes/clearremaptable/#clearremaptable)() | 清除默认类别的颜色映射表。 |
| [ClearRemapTable](../../aspose.drawing.imaging/imageattributes/clearremaptable/#clearremaptable_1)(ColorAdjustType) | 清除指定类别的颜色映射表。 |
| [ClearThreshold](../../aspose.drawing.imaging/imageattributes/clearthreshold/#clearthreshold)() | 清除默认类别的阈值。 |
| [ClearThreshold](../../aspose.drawing.imaging/imageattributes/clearthreshold/#clearthreshold_1)(ColorAdjustType) | 清除指定类别的阈值。 |
| [Clone](../../aspose.drawing.imaging/imageattributes/clone/)() | 创建此 ImageAttributes 对象的精确副本。 |
| [Dispose](../../aspose.drawing.imaging/imageattributes/dispose/)() | 释放此 ImageAttributes 对象使用的所有资源。 |
| [GetAdjustedPalette](../../aspose.drawing.imaging/imageattributes/getadjustedpalette/)(ColorPalette, ColorAdjustType) | 根据指定类别的调整设置调整调色板中的颜色。 |
| [SetBrushRemapTable](../../aspose.drawing.imaging/imageattributes/setbrushremaptable/)(ColorMap[]) | 设置画笔类别的颜色映射表。 |
| [SetColorKey](../../aspose.drawing.imaging/imageattributes/setcolorkey/#setcolorkey)(Color, Color) | 设置默认类别的颜色键。 |
| [SetColorKey](../../aspose.drawing.imaging/imageattributes/setcolorkey/#setcolorkey_1)(Color, Color, ColorAdjustType) | 设置指定类别的颜色键（透明度范围）。 |
| [SetColorMatrices](../../aspose.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices)(ColorMatrix, ColorMatrix) | 为默认类别设置颜色调整矩阵和灰度调整矩阵。 |
| [SetColorMatrices](../../aspose.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_1)(ColorMatrix, ColorMatrix, ColorMatrixFlag) | 为默认类别设置颜色调整矩阵和灰度调整矩阵。 |
| [SetColorMatrices](../../aspose.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_2)(ColorMatrix, ColorMatrix, ColorMatrixFlag, ColorAdjustType) | 为指定类别设置颜色调整矩阵和灰度调整矩阵。 |
| [SetColorMatrix](../../aspose.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix)(ColorMatrix) | 为默认类别设置颜色调整矩阵。 |
| [SetColorMatrix](../../aspose.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_1)(ColorMatrix, ColorMatrixFlag) | 为默认类别设置颜色调整矩阵。 |
| [SetColorMatrix](../../aspose.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_2)(ColorMatrix, ColorMatrixFlag, ColorAdjustType) | 为指定类别设置颜色调整矩阵。 |
| [SetGamma](../../aspose.drawing.imaging/imageattributes/setgamma/#setgamma)(float) | 为默认类别设置伽马值。 |
| [SetGamma](../../aspose.drawing.imaging/imageattributes/setgamma/#setgamma_1)(float, ColorAdjustType) | 为指定类别设置伽马值。 |
| [SetNoOp](../../aspose.drawing.imaging/imageattributes/setnoop/#setnoop)() | 关闭默认类别的颜色调整。您可以调用[`ClearNoOp`](./clearnoop/)方法来恢复在调用[`SetNoOp`](./setnoop/)方法之前的颜色调整设置。 |
| [SetNoOp](../../aspose.drawing.imaging/imageattributes/setnoop/#setnoop_1)(ColorAdjustType) | 关闭指定类别的颜色调整。您可以调用[`ClearNoOp`](./clearnoop/)方法来恢复在调用[`SetNoOp`](./setnoop/)方法之前的颜色调整设置。 |
| [SetOutputChannel](../../aspose.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel)(ColorChannelFlag) | 为默认类别设置 CMYK（青-品红-黄-黑）输出通道。 |
| [SetOutputChannel](../../aspose.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel_1)(ColorChannelFlag, ColorAdjustType) | 为指定类别设置 CMYK（青-品红-黄-黑）输出通道。 |
| [SetOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile)(string) | 为默认类别设置输出通道的色彩配置文件。 |
| [SetOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile_1)(string, ColorAdjustType) | 为指定类别设置输出通道的色彩配置文件。 |
| [SetRemapTable](../../aspose.drawing.imaging/imageattributes/setremaptable/#setremaptable)(ColorMap[]) | 为默认类别设置颜色映射表。 |
| [SetRemapTable](../../aspose.drawing.imaging/imageattributes/setremaptable/#setremaptable_1)(ColorMap[], ColorAdjustType) | 为指定类别设置颜色映射表。 |
| [SetThreshold](../../aspose.drawing.imaging/imageattributes/setthreshold/#setthreshold)(float) | 为默认类别设置阈值（透明度范围）。 |
| [SetThreshold](../../aspose.drawing.imaging/imageattributes/setthreshold/#setthreshold_1)(float, ColorAdjustType) | 为指定类别设置阈值（透明度范围）。 |
| [SetWrapMode](../../aspose.drawing.imaging/imageattributes/setwrapmode/#setwrapmode)(WrapMode) | 设置用于决定如何在形状上或形状边界处平铺纹理的包装模式。当纹理小于要填充的形状时，纹理会在形状上平铺以填充它。 |
| [SetWrapMode](../../aspose.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_1)(WrapMode, Color) | 设置用于决定如何在形状上或形状边界处平铺纹理的包装模式和颜色。当纹理小于要填充的形状时，纹理会在形状上平铺以填充它。 |
| [SetWrapMode](../../aspose.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_2)(WrapMode, Color, bool) | 设置用于决定如何在形状上或形状边界处平铺纹理的包装模式和颜色。当纹理小于要填充的形状时，纹理会在形状上平铺以填充它。 |

### 另请参阅

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


