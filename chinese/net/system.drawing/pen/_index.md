---
title: "类 Pen"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "System.Drawing.Pen 类。定义用于绘制直线和曲线的对象"
type: docs
weight: 880
url: /zh/net/system.drawing/pen/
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
| [Alignment](../../system.drawing/pen/alignment/) { get; set; } | 获取或设置此 Pen 的对齐方式。 |
| [Brush](../../system.drawing/pen/brush/) { get; set; } | 获取或设置决定此 Pen 属性的 Brush。 |
| [Color](../../system.drawing/pen/color/) { get; set; } | 获取或设置此 Pen 的颜色。 |
| [CompoundArray](../../system.drawing/pen/compoundarray/) { get; set; } | 获取或设置指定复合笔的值数组。复合笔绘制由平行线和间隔组成的复合线。 |
| [CustomEndCap](../../system.drawing/pen/customendcap/) { get; set; } | 获取或设置使用此 Pen 绘制的线条末端的自定义端帽。 |
| [CustomStartCap](../../system.drawing/pen/customstartcap/) { get; set; } | 获取或设置使用此 Pen 绘制的线条起始端的自定义端帽。 |
| [DashCap](../../system.drawing/pen/dashcap/) { get; set; } | 获取或设置此 Pen 绘制的虚线末端的端帽样式。 |
| [DashOffset](../../system.drawing/pen/dashoffset/) { get; set; } | 获取或设置从线条起点到破折号模式起始位置的距离。 |
| [DashPattern](../../system.drawing/pen/dashpattern/) { get; set; } | 获取或设置自定义破折号和间隔的数组。 |
| [DashStyle](../../system.drawing/pen/dashstyle/) { get; set; } | 获取或设置此 Pen 绘制的虚线的样式。 |
| [EndCap](../../system.drawing/pen/endcap/) { get; set; } | 获取或设置使用此 Pen 绘制的线条末端的帽子样式。 |
| [LineJoin](../../system.drawing/pen/linejoin/) { get; set; } | 获取或设置使用此 Pen 绘制的两条连续线段末端的连接样式。 |
| [MiterLimit](../../system.drawing/pen/miterlimit/) { get; set; } | 获取或设置斜接角处连接的厚度限制。 |
| [PenType](../../system.drawing/pen/pentype/) { get; } | 获取使用此 Pen 绘制的线条样式。 |
| [StartCap](../../system.drawing/pen/startcap/) { get; set; } | 获取或设置使用此 Pen 绘制的线条起始端的帽子样式。 |
| [Transform](../../system.drawing/pen/transform/) { get; set; } | 获取或设置此 Pen 的几何变换的副本。 |
| [Width](../../system.drawing/pen/width/) { get; set; } | 获取或设置此 Pen 的宽度，单位为用于绘图的 Graphics 对象的单位。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Clone](../../system.drawing/pen/clone/)() | 创建此 Pen 的精确副本。 |
| [Dispose](../../system.drawing/pen/dispose/)() | 释放此 Pen 使用的所有资源。 |
| [MultiplyTransform](../../system.drawing/pen/multiplytransform/#multiplytransform)(Matrix) | 将此 Pen 的变换矩阵乘以指定的 Matrix。 |
| [MultiplyTransform](../../system.drawing/pen/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | 按指定顺序将此 Pen 的变换矩阵乘以指定的 Matrix。 |
| [ResetTransform](../../system.drawing/pen/resettransform/)() | 将此 Pen 的几何变换矩阵重置为单位矩阵。 |
| [RotateTransform](../../system.drawing/pen/rotatetransform/#rotatetransform)(float) | 按指定角度旋转局部几何变换。此方法将在变换前添加旋转。 |
| [RotateTransform](../../system.drawing/pen/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | 按指定顺序将局部几何变换按指定角度旋转。 |
| [ScaleTransform](../../system.drawing/pen/scaletransform/#scaletransform)(float, float) | 按指定因子缩放局部几何变换。此方法将在变换前添加缩放矩阵。 |
| [ScaleTransform](../../system.drawing/pen/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | 按指定顺序将局部几何变换按指定因子缩放。 |
| [SetLineCap](../../system.drawing/pen/setlinecap/)(LineCap, LineCap, DashCap) | 设置决定此 `Pen` 绘制的线条末端使用的帽子样式的值。 |
| [TranslateTransform](../../system.drawing/pen/translatetransform/#translatetransform)(float, float) | 按指定尺寸平移局部几何变换。此方法将在变换前添加平移。 |
| [TranslateTransform](../../system.drawing/pen/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | 按指定顺序将局部几何变换按指定尺寸平移。 |

### 另请参阅

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


