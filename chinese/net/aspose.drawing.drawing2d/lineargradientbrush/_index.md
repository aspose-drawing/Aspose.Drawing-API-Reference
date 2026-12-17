---
title: "类 LinearGradientBrush"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Drawing2D.LinearGradientBrush 类。封装具有线性渐变的 Brush。此类不可被继承。"
type: docs
weight: 310
url: /zh/net/aspose.drawing.drawing2d/lineargradientbrush/
---
## LinearGradientBrush class

封装具有线性渐变的 Brush。此类不可被继承。

```csharp
public sealed class LinearGradientBrush : Brush
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [LinearGradientBrush](lineargradientbrush/#constructor)(Point, Point, Color, Color) | 使用指定的点和颜色初始化 `LinearGradientBrush` 类的新实例。 |
| [LinearGradientBrush](lineargradientbrush/#constructor_1)(PointF, PointF, Color, Color) | 使用指定的点和颜色初始化 `LinearGradientBrush` 类的新实例。 |
| [LinearGradientBrush](lineargradientbrush/#constructor_3)(Rectangle, Color, Color, float) | 基于矩形、起始和结束颜色以及方向角度，初始化 `LinearGradientBrush` 类的新实例。 |
| [LinearGradientBrush](lineargradientbrush/#constructor_2)(Rectangle, Color, Color, LinearGradientMode) | 基于矩形、起始和结束颜色以及方向，初始化 `LinearGradientBrush` 类的新实例。 |
| [LinearGradientBrush](lineargradientbrush/#constructor_6)(RectangleF, Color, Color, float) | 基于矩形、起始和结束颜色以及方向角度，初始化 `LinearGradientBrush` 类的新实例。 |
| [LinearGradientBrush](lineargradientbrush/#constructor_5)(RectangleF, Color, Color, LinearGradientMode) | 基于矩形、起始和结束颜色以及方向模式，初始化 `LinearGradientBrush` 类的新实例。 |
| [LinearGradientBrush](lineargradientbrush/#constructor_4)(Rectangle, Color, Color, float, bool) | 基于矩形、起始和结束颜色以及方向角度，初始化 `LinearGradientBrush` 类的新实例。 |
| [LinearGradientBrush](lineargradientbrush/#constructor_7)(RectangleF, Color, Color, float, bool) | 基于矩形、起始和结束颜色以及方向角度，初始化 `LinearGradientBrush` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Blend](../../aspose.drawing.drawing2d/lineargradientbrush/blend/) { get; set; } | 获取或设置一个 Blend，用于指定定义渐变自定义衰减的位置信息和因子。 |
| [GammaCorrection](../../aspose.drawing.drawing2d/lineargradientbrush/gammacorrection/) { get; set; } | 获取或设置一个值，指示是否为此 LinearGradientBrush 启用了伽马校正。 |
| [InterpolationColors](../../aspose.drawing.drawing2d/lineargradientbrush/interpolationcolors/) { get; set; } | 获取或设置一个 ColorBlend，用于定义多颜色线性渐变。 |
| [LinearColors](../../aspose.drawing.drawing2d/lineargradientbrush/linearcolors/) { get; set; } | 获取或设置渐变的起始颜色和结束颜色。 |
| [Rectangle](../../aspose.drawing.drawing2d/lineargradientbrush/rectangle/) { get; } | 获取一个矩形区域，用于定义渐变的起始点和结束点。 |
| [Transform](../../aspose.drawing.drawing2d/lineargradientbrush/transform/) { get; set; } | 获取或设置一个副本矩阵，用于定义此 LinearGradientBrush 的局部几何变换。 |
| [WrapMode](../../aspose.drawing.drawing2d/lineargradientbrush/wrapmode/) { get; set; } | 获取或设置一个 WrapMode 枚举，指示此 LinearGradientBrush 的包装模式。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [Clone](../../aspose.drawing.drawing2d/lineargradientbrush/clone/)() | 创建此 LinearGradientBrush 的精确副本。 |
| [Dispose](../../aspose.drawing/brush/dispose/)() | 释放此 Brush 对象使用的所有资源。 |
| [MultiplyTransform](../../aspose.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform)(Matrix) | 通过在前面添加指定的矩阵，将表示此 LinearGradientBrush 的局部几何变换的 Matrix 与指定的 Matrix 相乘。 |
| [MultiplyTransform](../../aspose.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | 按照指定顺序，将表示此 LinearGradientBrush 的局部几何变换的 Matrix 与指定的 Matrix 相乘。 |
| [ResetTransform](../../aspose.drawing.drawing2d/lineargradientbrush/resettransform/)() | 将 Transform 属性重置为单位矩阵。 |
| [RotateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform)(float) | 按指定的角度旋转局部几何变换。此方法将在变换前添加旋转。 |
| [RotateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | 按照指定顺序，按指定的角度旋转局部几何变换。 |
| [ScaleTransform](../../aspose.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform)(float, float) | 按指定的比例缩放局部几何变换。此方法将在变换前添加缩放矩阵。 |
| [ScaleTransform](../../aspose.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | 按照指定顺序，按指定的比例缩放局部几何变换。 |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | 创建一个线性渐变，具有中心颜色，并在两端线性衰减至单一颜色。 |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | 创建一个线性渐变，具有中心颜色，并在两端线性衰减至单一颜色。 |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape)(float) | 创建基于钟形曲线的渐变衰减。 |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | 创建基于钟形曲线的渐变衰减。 |
| [TranslateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform)(float, float) | 按指定的尺寸平移局部几何变换。此方法将在变换前添加平移。 |
| [TranslateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | 按照指定顺序，按指定的尺寸平移局部几何变换。 |

### 另请参阅

* class [Brush](../../aspose.drawing/brush/)
* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


