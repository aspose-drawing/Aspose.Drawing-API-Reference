---
title: "结构体 RectangleF"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.RectangleF 结构体。存储一组四个浮点数，表示矩形的位置和大小。对于更高级的区域功能，请使用 Region 对象。"
type: docs
weight: 1010
url: /zh/net/aspose.drawing/rectanglef/
---
## RectangleF structure

存储四个浮点数，表示矩形的位置和大小。对于更高级的区域功能，请使用 Region 对象。

```csharp
public struct RectangleF : IEquatable<RectangleF>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [RectangleF](rectanglef/#constructor)(PointF, SizeF) | 使用指定的位置和大小初始化 RectangleF 结构的新实例。 |
| [RectangleF](rectanglef/#constructor_1)(float, float, float, float) | 使用指定的位置和大小初始化 RectangleF 结构的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Bottom](../../aspose.drawing/rectanglef/bottom/) { get; } | 获取此 RectangleF 结构的 Y 与 Height 之和的 y 坐标。 |
| [Height](../../aspose.drawing/rectanglef/height/) { get; set; } | 获取或设置此 RectangleF 结构的高度。 |
| [IsEmpty](../../aspose.drawing/rectanglef/isempty/) { get; } | 获取一个值，指示此 RectangleF 的 Width 或 Height 属性是否为零。 |
| [Left](../../aspose.drawing/rectanglef/left/) { get; } | 获取此 RectangleF 结构左边缘的 x 坐标。 |
| [Location](../../aspose.drawing/rectanglef/location/) { get; set; } | 获取或设置此 RectangleF 结构左上角的坐标。 |
| [Right](../../aspose.drawing/rectanglef/right/) { get; } | 获取此 RectangleF 结构的 X 与 Width 之和的 x 坐标。 |
| [Size](../../aspose.drawing/rectanglef/size/) { get; set; } | 获取或设置此 RectangleF 的大小。 |
| [Top](../../aspose.drawing/rectanglef/top/) { get; } | 获取此 RectangleF 结构顶部边缘的 y 坐标。 |
| [Width](../../aspose.drawing/rectanglef/width/) { get; set; } | 获取或设置此 RectangleF 结构的宽度。 |
| [X](../../aspose.drawing/rectanglef/x/) { get; set; } | 获取或设置此 RectangleF 结构左上角的 x 坐标。 |
| [Y](../../aspose.drawing/rectanglef/y/) { get; set; } | 获取或设置此 RectangleF 结构左上角的 x 坐标。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [FromLTRB](../../aspose.drawing/rectanglef/fromltrb/)(float, float, float, float) | 创建一个 RectangleF 结构，其左上角和右下角位于指定位置。 |
| static [Inflate](../../aspose.drawing/rectanglef/inflate/)(RectangleF, float, float) | 创建并返回指定 RectangleF 结构的膨胀副本。该副本按指定量进行膨胀。原始矩形保持不变。 |
| static [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF, RectangleF) | 返回一个表示两个矩形交集的 RectangleF 结构。如果没有交集，则返回一个空的 RectangleF。 |
| static [Union](../../aspose.drawing/rectanglef/union/)(RectangleF, RectangleF) | 创建能够容纳两个矩形并形成并集的最小可能的第三个矩形。 |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains)(PointF) | 确定指定的点是否包含在此 RectangleF 结构中。 |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_1)(RectangleF) | 确定由 *rect* 表示的矩形区域是否完全包含在此 RectangleF 结构中。 |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_2)(float, float) | 确定指定的点是否包含在此 RectangleF 结构中。 |
| override [Equals](../../aspose.drawing/rectanglef/equals/#equals_1)(object) | 确定指定的 Object 是否等于此实例。 |
| [Equals](../../aspose.drawing/rectanglef/equals/#equals)(RectangleF) | 测试另一个 `RectangleF` 结构是否具有与此 `RectangleF` 结构相同的位置和大小。 |
| override [GetHashCode](../../aspose.drawing/rectanglef/gethashcode/)() | 返回此实例的哈希码。 |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate)(SizeF) | 按指定量膨胀此 RectangleF。 |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate_1)(float, float) | 按指定量膨胀此 RectangleF 结构。 |
| [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF) | 用此 RectangleF 结构与指定 RectangleF 结构的交集替换此 RectangleF 结构。 |
| [IntersectsWith](../../aspose.drawing/rectanglef/intersectswith/)(RectangleF) | 确定此矩形是否与 *rect* 相交。 |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset)(PointF) | 按指定量调整此矩形的位置。 |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset_1)(float, float) | 按指定量调整此矩形的位置。 |
| override [ToString](../../aspose.drawing/rectanglef/tostring/)() | 将此 [`Rectangle`](../rectangle/) 的属性转换为可读的字符串。 |
| [operator ==](../../aspose.drawing/rectanglef/op_equality/) | 测试两个 RectangleF 结构是否具有相同的位置和大小。 |
| [implicit operator](../../aspose.drawing/rectanglef/op_implicit/) | 将指定的 Rectangle 结构转换为 RectangleF 结构。 |
| [operator !=](../../aspose.drawing/rectanglef/op_inequality/) | 测试两个 RectangleF 结构在位置或大小上是否不同。 |

## 字段

| 名称 | 描述 |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectanglef/empty/) | 表示一个 RectangleF 类的实例，其成员未初始化。 |

### 另请参阅

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


