---
title: "类 PathGradientBrush"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "System.Drawing.Drawing2D.PathGradientBrush 类。封装一个 Brush 对象，用渐变填充 GraphicsPath 对象的内部。此类不可被继承。"
type: docs
weight: 390
url: /zh/net/system.drawing.drawing2d/pathgradientbrush/
---
## PathGradientBrush class

封装一个 Brush 对象，用渐变填充 GraphicsPath 对象的内部。此类不可被继承。

```csharp
public sealed class PathGradientBrush : Brush
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [PathGradientBrush](pathgradientbrush/#constructor)(GraphicsPath) | 使用指定的路径初始化 `PathGradientBrush` 类的新实例。 |
| [PathGradientBrush](pathgradientbrush/#constructor_1)(PointF[]) | 使用指定的点初始化 `PathGradientBrush` 类的新实例。 |
| [PathGradientBrush](pathgradientbrush/#constructor_3)(Point[]) | 使用指定的点初始化 `PathGradientBrush` 类的新实例。 |
| [PathGradientBrush](pathgradientbrush/#constructor_2)(PointF[], WrapMode) | 使用指定的点和包装模式初始化 `PathGradientBrush` 类的新实例。 |
| [PathGradientBrush](pathgradientbrush/#constructor_4)(Point[], WrapMode) | 使用指定的点和包装模式初始化 `PathGradientBrush` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Blend](../../system.drawing.drawing2d/pathgradientbrush/blend/) { get; set; } | 获取或设置一个 Blend，用于指定定义渐变自定义衰减的位置信息和因子。 |
| [CenterColor](../../system.drawing.drawing2d/pathgradientbrush/centercolor/) { get; set; } | 获取或设置路径渐变中心的颜色。 |
| [CenterPoint](../../system.drawing.drawing2d/pathgradientbrush/centerpoint/) { get; set; } | 获取或设置路径渐变的中心点。 |
| [FocusScales](../../system.drawing.drawing2d/pathgradientbrush/focusscales/) { get; set; } | 获取或设置渐变衰减的焦点。 |
| [InterpolationColors](../../system.drawing.drawing2d/pathgradientbrush/interpolationcolors/) { get; set; } | 获取或设置一个 ColorBlend，用于定义多颜色线性渐变。 |
| [Rectangle](../../system.drawing.drawing2d/pathgradientbrush/rectangle/) { get; } | 获取此 PathGradientBrush 的边界矩形。 |
| [SurroundColors](../../system.drawing.drawing2d/pathgradientbrush/surroundcolors/) { get; set; } | 获取或设置与此 PathGradientBrush 填充的路径点对应的颜色数组。 |
| [Transform](../../system.drawing.drawing2d/pathgradientbrush/transform/) { get; set; } | 获取或设置定义此 PathGradientBrush 本地几何变换的 Matrix 的副本。 |
| [WrapMode](../../system.drawing.drawing2d/pathgradientbrush/wrapmode/) { get; set; } | 获取或设置指示此 PathGradientBrush 包装模式的 WrapMode。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [Clone](../../system.drawing.drawing2d/pathgradientbrush/clone/)() | 创建此 PathGradientBrush 的精确副本。 |
| [Dispose](../../system.drawing/brush/dispose/)() | 释放此 Brush 对象使用的所有资源。 |
| [MultiplyTransform](../../system.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform)(Matrix) | 使用刷子的变换矩阵乘以另一个矩阵的乘积来更新刷子的变换矩阵。 |
| [MultiplyTransform](../../system.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | 使用刷子的变换矩阵乘以另一个矩阵的乘积来更新刷子的变换矩阵。 |
| [ResetTransform](../../system.drawing.drawing2d/pathgradientbrush/resettransform/)() | 将 Transform 属性重置为单位矩阵。 |
| [RotateTransform](../../system.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform)(float) | 按指定的角度旋转局部几何变换。此方法将在变换前添加旋转。 |
| [RotateTransform](../../system.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | 按照指定顺序，按指定的角度旋转局部几何变换。 |
| [ScaleTransform](../../system.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform)(float, float) | 按指定的比例缩放局部几何变换。此方法将在变换前添加缩放矩阵。 |
| [ScaleTransform](../../system.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | 按照指定顺序，按指定的比例缩放局部几何变换。 |
| [SetBlendTriangularShape](../../system.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | 创建一个以中心颜色为起点、线性衰减到一种周围颜色的渐变。 |
| [SetBlendTriangularShape](../../system.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | 创建一个以中心颜色为起点、线性衰减到每种周围颜色的渐变。 |
| [SetSigmaBellShape](../../system.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape)(float) | 创建一种渐变画刷，从路径中心向外到路径边界改变颜色。颜色之间的过渡基于钟形曲线。 |
| [SetSigmaBellShape](../../system.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | 创建一种渐变画刷，从路径中心向外到路径边界改变颜色。颜色之间的过渡基于钟形曲线。 |
| [TranslateTransform](../../system.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform)(float, float) | 将指定的平移应用于本地几何变换。此方法在变换前置平移。 |
| [TranslateTransform](../../system.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | 按照指定顺序将指定的平移应用于本地几何变换。 |

### 另请参阅

* class [Brush](../../system.drawing/brush/)
* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


