---
title: "类 Pen"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Pen 类。定义用于绘制直线和曲线的对象。"
type: docs
weight: 880
url: /zh/net/aspose.drawing/pen/
---
## Pen class

定义用于绘制直线和曲线的对象。

```csharp
public class Pen : IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Pen](pen/#constructor)(Brush) | 使用指定的 Brush 初始化 `Pen` 类的新实例。 |
| [Pen](pen/#constructor_2)(Color) | 使用指定的 Color 初始化 `Pen` 类的新实例。 |
| [Pen](pen/#constructor_1)(Brush, float) | 使用指定的 Brush 和 Width 初始化 Pen 类的新实例。 |
| [Pen](pen/#constructor_3)(Color, float) | 使用指定的 Color 和 Width 属性初始化 Pen 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Alignment](../../aspose.drawing/pen/alignment/) { get; set; } | 获取或设置此 Pen 的对齐方式。 |
| [Brush](../../aspose.drawing/pen/brush/) { get; set; } | 获取或设置决定此 Pen 属性的 Brush。 |
| [Color](../../aspose.drawing/pen/color/) { get; set; } | 获取或设置此 Pen 的颜色。 |
| [CompoundArray](../../aspose.drawing/pen/compoundarray/) { get; set; } | 获取或设置指定复合笔的值数组。复合笔绘制由平行线和间隔组成的复合线。 |
| [CustomEndCap](../../aspose.drawing/pen/customendcap/) { get; set; } | 获取或设置使用此 Pen 绘制的线条末端的自定义端帽。 |
| [CustomStartCap](../../aspose.drawing/pen/customstartcap/) { get; set; } | 获取或设置使用此 Pen 绘制的线条起始端的自定义端帽。 |
| [DashCap](../../aspose.drawing/pen/dashcap/) { get; set; } | 获取或设置此 Pen 绘制的虚线末端的端帽样式。 |
| [DashOffset](../../aspose.drawing/pen/dashoffset/) { get; set; } | 获取或设置从线条起点到破折号模式起始位置的距离。 |
| [DashPattern](../../aspose.drawing/pen/dashpattern/) { get; set; } | 获取或设置自定义破折号和间隔的数组。 |
| [DashStyle](../../aspose.drawing/pen/dashstyle/) { get; set; } | 获取或设置此 Pen 绘制的虚线的样式。 |
| [EndCap](../../aspose.drawing/pen/endcap/) { get; set; } | 获取或设置使用此 Pen 绘制的线条末端的帽子样式。 |
| [LineJoin](../../aspose.drawing/pen/linejoin/) { get; set; } | 获取或设置使用此 Pen 绘制的两条连续线段末端的连接样式。 |
| [MiterLimit](../../aspose.drawing/pen/miterlimit/) { get; set; } | 获取或设置斜接角处连接的厚度限制。 |
| [PenType](../../aspose.drawing/pen/pentype/) { get; } | 获取使用此 Pen 绘制的线条样式。 |
| [StartCap](../../aspose.drawing/pen/startcap/) { get; set; } | 获取或设置使用此 Pen 绘制的线条起始端的帽子样式。 |
| [Transform](../../aspose.drawing/pen/transform/) { get; set; } | 获取或设置此 Pen 的几何变换的副本。 |
| [Width](../../aspose.drawing/pen/width/) { get; set; } | 获取或设置此 Pen 的宽度，单位为用于绘图的 Graphics 对象的单位。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Clone](../../aspose.drawing/pen/clone/)() | 创建此 Pen 的精确副本。 |
| [Dispose](../../aspose.drawing/pen/dispose/)() | 释放此 Pen 使用的所有资源。 |
| [MultiplyTransform](../../aspose.drawing/pen/multiplytransform/#multiplytransform)(Matrix) | 将此 Pen 的变换矩阵乘以指定的 Matrix。 |
| [MultiplyTransform](../../aspose.drawing/pen/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | 按指定顺序将此 Pen 的变换矩阵乘以指定的 Matrix。 |
| [ResetTransform](../../aspose.drawing/pen/resettransform/)() | 将此 Pen 的几何变换矩阵重置为单位矩阵。 |
| [RotateTransform](../../aspose.drawing/pen/rotatetransform/#rotatetransform)(float) | 按指定角度旋转局部几何变换。此方法将在变换前添加旋转。 |
| [RotateTransform](../../aspose.drawing/pen/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | 按指定顺序将局部几何变换按指定角度旋转。 |
| [ScaleTransform](../../aspose.drawing/pen/scaletransform/#scaletransform)(float, float) | 按指定因子缩放局部几何变换。此方法将在变换前添加缩放矩阵。 |
| [ScaleTransform](../../aspose.drawing/pen/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | 按指定顺序将局部几何变换按指定因子缩放。 |
| [SetLineCap](../../aspose.drawing/pen/setlinecap/)(LineCap, LineCap, DashCap) | 设置决定此 `Pen` 绘制的线条末端使用的帽子样式的值。 |
| [TranslateTransform](../../aspose.drawing/pen/translatetransform/#translatetransform)(float, float) | 按指定尺寸平移局部几何变换。此方法将在变换前添加平移。 |
| [TranslateTransform](../../aspose.drawing/pen/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | 按指定顺序将局部几何变换按指定尺寸平移。 |

### 另请参阅

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


