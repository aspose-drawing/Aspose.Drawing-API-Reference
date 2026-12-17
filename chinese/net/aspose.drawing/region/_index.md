---
title: "类 Region"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Region 类。描述由矩形和路径组成的图形形状的内部。此类不可被继承。"
type: docs
weight: 1020
url: /zh/net/aspose.drawing/region/
---
## Region class

描述由矩形和路径组成的图形形状的内部。此类不可被继承。

```csharp
public sealed class Region : IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Region](region/#constructor)() | 初始化 `Region` 类的新实例。 |
| [Region](region/#constructor_1)(GraphicsPath) | 使用指定的 GraphicsPath 初始化 `Region` 类的新实例。 |
| [Region](region/#constructor_3)(Rectangle) | 从指定的 Rectangle 结构初始化 `Region` 类的新实例。 |
| [Region](region/#constructor_4)(RectangleF) | 从指定的 RectangleF 结构初始化 `Region` 类的新实例。 |
| [Region](region/#constructor_2)(RegionData) | 从指定的数据初始化 `Region` 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Clone](../../aspose.drawing/region/clone/)() | 创建此 Region 的精确副本。 |
| [Complement](../../aspose.drawing/region/complement/#complement)(GraphicsPath) | 更新此 Region，使其包含指定 GraphicsPath 中未与此 Region 相交的部分。 |
| [Complement](../../aspose.drawing/region/complement/#complement_1)(Rectangle) | 更新此 Region，使其包含指定 Rectangle 结构中未与此 Region 相交的部分。 |
| [Complement](../../aspose.drawing/region/complement/#complement_2)(RectangleF) | 更新此 Region，使其包含指定 RectangleF 结构中未与此 Region 相交的部分。 |
| [Complement](../../aspose.drawing/region/complement/#complement_3)(Region) | 更新此 Region，使其包含指定 Region 中未与此 Region 相交的部分。 |
| [Dispose](../../aspose.drawing/region/dispose/)() | 释放此 Region 使用的所有资源。 |
| [Equals](../../aspose.drawing/region/equals/#equals)(Region, Graphics) | 测试指定的 Region 在指定的绘图表面上是否与此 Region 完全相同。 |
| [Exclude](../../aspose.drawing/region/exclude/#exclude)(GraphicsPath) | 更新此 Region，使其仅包含其内部未与指定 GraphicsPath 相交的部分。 |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_1)(Rectangle) | 更新此 Region，使其仅包含其内部未与指定 Rectangle 结构相交的部分。 |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_2)(RectangleF) | 更新此 Region，使其仅包含其内部未与指定 RectangleF 结构相交的部分。 |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_3)(Region) | 更新此 Region，使其仅包含其内部未与指定 Region 相交的部分。 |
| [GetBounds](../../aspose.drawing/region/getbounds/)(Graphics) | 获取一个 RectangleF 结构，表示在 Graphics 对象的绘图表面上界定此 Region 的矩形。 |
| [GetRegionData](../../aspose.drawing/region/getregiondata/)() | 返回一个 RegionData，表示描述此 Region 的信息。 |
| [GetRegionScans](../../aspose.drawing/region/getregionscans/)(Matrix) | 返回一个 RectangleF 结构数组，表示在应用指定矩阵变换后近似此 Region 的形状。 |
| [Intersect](../../aspose.drawing/region/intersect/#intersect)(GraphicsPath) | 更新此 Region，使其与指定 GraphicsPath 的交集。 |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_1)(Rectangle) | 更新此 Region，使其与指定 Rectangle 结构的交集。 |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_2)(RectangleF) | 更新此 Region，使其与指定 RectangleF 结构的交集。 |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_3)(Region) | 将此 Region 更新为它与指定 Region 的交集。 |
| [IsEmpty](../../aspose.drawing/region/isempty/)(Graphics) | 测试此 Region 在指定绘图表面上是否具有空的内部。 |
| [IsInfinite](../../aspose.drawing/region/isinfinite/)(Graphics) | 测试此 Region 在指定绘图表面上是否具有无限的内部。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible)(Point) | 测试指定的 Point 结构是否包含在此 Region 中。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_2)(PointF) | 测试指定的 PointF 结构是否包含在此 Region 中。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_4)(Rectangle) | 测试指定的 Rectangle 结构的任何部分是否包含在此 Region 中。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_6)(RectangleF) | 测试指定的 RectangleF 结构的任何部分是否包含在此 Region 中。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_11)(float, float) | 测试指定的点是否包含在此 Region 中。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_1)(Point, Graphics) | 测试在使用指定 Graphics 绘制时，指定的 Point 结构是否包含在此 Region 中。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_3)(PointF, Graphics) | 测试在使用指定 Graphics 绘制时，指定的 PointF 结构是否包含在此 Region 中。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_5)(Rectangle, Graphics) | 测试在使用指定 Graphics 绘制时，指定的 Rectangle 结构的任何部分是否包含在此 Region 中。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_7)(RectangleF, Graphics) | 测试在使用指定 Graphics 绘制时，指定的 RectangleF 结构的任何部分是否包含在此 Region 中。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_12)(float, float, Graphics) | 测试在使用指定 Graphics 绘制时，指定的点是否包含在此 Region 中。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_8)(int, int, Graphics) | 测试在使用指定 Graphics 对象绘制时，指定的点是否包含在此 Region 对象中。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_13)(float, float, float, float) | 测试指定的矩形的任何部分是否包含在此 Region 中。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_9)(int, int, int, int) | 测试指定的矩形的任何部分是否包含在此 Region 中。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_14)(float, float, float, float, Graphics) | 测试在使用指定 Graphics 绘制时，指定的矩形的任何部分是否包含在此 Region 中。 |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_10)(int, int, int, int, Graphics) | 测试在使用指定 Graphics 绘制时，指定的矩形的任何部分是否包含在此 Region 中。 |
| [MakeEmpty](../../aspose.drawing/region/makeempty/)() | 将此 Region 初始化为空的内部。 |
| [MakeInfinite](../../aspose.drawing/region/makeinfinite/)() | 将此 Region 对象初始化为无限的内部。 |
| [Transform](../../aspose.drawing/region/transform/)(Matrix) | 使用指定的 Matrix 对此 Region 进行变换。 |
| [Translate](../../aspose.drawing/region/translate/#translate_1)(float, float) | 按指定的量偏移此 Region 的坐标。 |
| [Translate](../../aspose.drawing/region/translate/#translate)(int, int) | 按指定的量偏移此 Region 的坐标。 |
| [Union](../../aspose.drawing/region/union/#union)(GraphicsPath) | 将此 Region 更新为它与指定 GraphicsPath 的并集。 |
| [Union](../../aspose.drawing/region/union/#union_1)(Rectangle) | 将此 Region 更新为它与指定 Rectangle 结构的并集。 |
| [Union](../../aspose.drawing/region/union/#union_2)(RectangleF) | 将此 Region 更新为它与指定 RectangleF 结构的并集。 |
| [Union](../../aspose.drawing/region/union/#union_3)(Region) | 将此 Region 更新为它与指定 Region 的并集。 |
| [Xor](../../aspose.drawing/region/xor/#xor)(GraphicsPath) | 将此 Region 更新为它与指定 GraphicsPath 的交集的差集（即并集减去交集）。 |
| [Xor](../../aspose.drawing/region/xor/#xor_1)(Rectangle) | 将此 Region 更新为它与指定的 Rectangle 结构的并集减去交集。 |
| [Xor](../../aspose.drawing/region/xor/#xor_2)(RectangleF) | 将此 Region 更新为它与指定的 RectangleF 结构的并集减去交集。 |
| [Xor](../../aspose.drawing/region/xor/#xor_3)(Region) | 将此 Region 更新为它与指定的 Region 的并集减去交集。 |

### 另请参阅

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


