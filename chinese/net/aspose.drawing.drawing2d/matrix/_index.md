---
title: "类 Matrix"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Drawing2D.Matrix 类。封装表示几何变换的 3×3 仿射矩阵。此类不可被继承。"
type: docs
weight: 330
url: /zh/net/aspose.drawing.drawing2d/matrix/
---
## Matrix class

封装表示几何变换的 3×3 仿射矩阵。此类不可被继承。

```csharp
public sealed class Matrix : IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Matrix](matrix/#constructor)() | 将 Matrix 类的新实例初始化为单位矩阵。 |
| [Matrix](matrix/#constructor_1)(Rectangle, Point[]) | 将 `Matrix` 类的新实例初始化为由指定矩形和点数组定义的几何变换。 |
| [Matrix](matrix/#constructor_2)(RectangleF, PointF[]) | 将 `Matrix` 类的新实例初始化为由指定矩形和点数组定义的几何变换。 |
| [Matrix](matrix/#constructor_3)(float, float, float, float, float, float) | 使用指定的元素初始化 Matrix 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Elements](../../aspose.drawing.drawing2d/matrix/elements/) { get; } | 获取一个浮点值数组，表示此 Matrix 的元素。 |
| [IsIdentity](../../aspose.drawing.drawing2d/matrix/isidentity/) { get; } | 获取一个值，指示此 Matrix 是否为单位矩阵。 |
| [IsInvertible](../../aspose.drawing.drawing2d/matrix/isinvertible/) { get; } | 获取一个值，指示此 Matrix 是否可逆。 |
| [OffsetX](../../aspose.drawing.drawing2d/matrix/offsetx/) { get; } | 获取此矩阵的 x 平移值（dx 值，或第三行第一列的元素）。 |
| [OffsetY](../../aspose.drawing.drawing2d/matrix/offsety/) { get; } | 获取此矩阵的 y 平移值（`dy` 值，或第三行第二列的元素）。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Clone](../../aspose.drawing.drawing2d/matrix/clone/)() | 创建此矩阵的精确副本。 |
| [Dispose](../../aspose.drawing.drawing2d/matrix/dispose/)() | 释放此矩阵使用的所有资源。 |
| [Invert](../../aspose.drawing.drawing2d/matrix/invert/)() | 如果此矩阵可逆，则对其求逆。 |
| [Multiply](../../aspose.drawing.drawing2d/matrix/multiply/#multiply)(Matrix) | 通过在前面添加指定的矩阵，将此矩阵乘以 *matrix* 参数中指定的矩阵。 |
| [Multiply](../../aspose.drawing.drawing2d/matrix/multiply/#multiply_1)(Matrix, MatrixOrder) | 将此矩阵乘以 *matrix* 参数中指定的矩阵，并按照 *order* 参数中指定的顺序进行。 |
| [Reset](../../aspose.drawing.drawing2d/matrix/reset/)() | 将此矩阵重置为单位矩阵的元素。 |
| [Rotate](../../aspose.drawing.drawing2d/matrix/rotate/#rotate)(float) | 在此矩阵前添加一次顺时针旋转，围绕原点并使用指定的角度。 |
| [Rotate](../../aspose.drawing.drawing2d/matrix/rotate/#rotate_1)(float, MatrixOrder) | 对该矩阵在原点（x、y 坐标为零）周围应用角度参数指定的顺时针旋转。 |
| [RotateAt](../../aspose.drawing.drawing2d/matrix/rotateat/#rotateat)(float, PointF) | 围绕 point 参数中指定的点，对此矩阵应用顺时针旋转，并在前面添加该旋转。 |
| [RotateAt](../../aspose.drawing.drawing2d/matrix/rotateat/#rotateat_1)(float, PointF, MatrixOrder) | 按照指定的顺序，对此矩阵围绕指定点应用顺时针旋转。 |
| [Scale](../../aspose.drawing.drawing2d/matrix/scale/#scale)(float, float) | 通过在前面添加缩放向量，将指定的缩放向量应用于此矩阵。 |
| [Scale](../../aspose.drawing.drawing2d/matrix/scale/#scale_1)(float, float, MatrixOrder) | 使用指定的顺序，将指定的缩放向量（scaleX 和 scaleY）应用于此矩阵。 |
| [Shear](../../aspose.drawing.drawing2d/matrix/shear/#shear)(float, float) | 通过在前面添加剪切变换，将指定的剪切向量应用于此矩阵。 |
| [Shear](../../aspose.drawing.drawing2d/matrix/shear/#shear_1)(float, float, MatrixOrder) | 按照指定的顺序，将指定的剪切向量应用于此矩阵。 |
| [TransformPoints](../../aspose.drawing.drawing2d/matrix/transformpoints/#transformpoints)(PointF[]) | 将此矩阵表示的几何变换应用于指定的点数组。 |
| [TransformPoints](../../aspose.drawing.drawing2d/matrix/transformpoints/#transformpoints_1)(Point[]) | 将此矩阵表示的几何变换应用于指定的点数组。 |
| [TransformVectors](../../aspose.drawing.drawing2d/matrix/transformvectors/)(PointF[]) | 将数组中的每个向量乘以该矩阵。此矩阵的平移元素（第三行）将被忽略。 |
| [Translate](../../aspose.drawing.drawing2d/matrix/translate/#translate)(float, float) | 通过在前面添加平移向量，将指定的平移向量（offsetX 和 offsetY）应用于此矩阵。 |
| [Translate](../../aspose.drawing.drawing2d/matrix/translate/#translate_1)(float, float, MatrixOrder) | 按照指定的顺序，将指定的平移向量应用于此矩阵。 |

### 另请参阅

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


