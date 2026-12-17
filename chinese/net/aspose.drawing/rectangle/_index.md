---
title: "结构体 Rectangle"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Rectangle 结构体。存储一组四个整数，表示矩形的位置和大小。"
type: docs
weight: 1000
url: /zh/net/aspose.drawing/rectangle/
---
## Rectangle structure

存储四个整数，表示矩形的位置和大小。

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Rectangle](rectangle/#constructor)(Point, Size) | 使用指定的位置和大小初始化 `Rectangle` 结构体的新实例。 |
| [Rectangle](rectangle/#constructor_1)(int, int, int, int) | 使用指定的位置和大小初始化 Rectangle 结构的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Bottom](../../aspose.drawing/rectangle/bottom/) { get; } | 获取此 Rectangle 结构体的 Y 坐标，该坐标为 Y 属性值与 Height 属性值之和。 |
| [Height](../../aspose.drawing/rectangle/height/) { get; set; } | 获取或设置此 Rectangle 结构体的高度。 |
| [IsEmpty](../../aspose.drawing/rectangle/isempty/) { get; } | 获取一个值，指示此 `Rectangle` 的所有数值属性是否为零。 |
| [Left](../../aspose.drawing/rectangle/left/) { get; } | 获取此 Rectangle 结构体左边缘的 X 坐标。 |
| [Location](../../aspose.drawing/rectangle/location/) { get; set; } | 获取或设置此 Rectangle 结构体左上角的坐标。 |
| [Right](../../aspose.drawing/rectangle/right/) { get; } | 获取此 Rectangle 结构体的 X 坐标，该坐标为 X 属性值与 Width 属性值之和。 |
| [Size](../../aspose.drawing/rectangle/size/) { get; set; } | 获取或设置此 Rectangle 的大小。 |
| [Top](../../aspose.drawing/rectangle/top/) { get; } | 获取此 Rectangle 结构体顶部边缘的 Y 坐标。 |
| [Width](../../aspose.drawing/rectangle/width/) { get; set; } | 获取或设置此 Rectangle 结构体的宽度。 |
| [X](../../aspose.drawing/rectangle/x/) { get; set; } | 获取或设置此 Rectangle 结构体左上角的 X 坐标。 |
| [Y](../../aspose.drawing/rectangle/y/) { get; set; } | 获取或设置此 Rectangle 结构体左上角的 Y 坐标。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [Ceiling](../../aspose.drawing/rectangle/ceiling/)(RectangleF) | 通过将 RectangleF 值向上取整为更大的整数，将指定的 RectangleF 结构体转换为 Rectangle 结构体。 |
| static [FromLTRB](../../aspose.drawing/rectangle/fromltrb/)(int, int, int, int) | 使用指定的边缘位置创建 Rectangle 结构体。 |
| static [Inflate](../../aspose.drawing/rectangle/inflate/)(Rectangle, int, int) | 创建一个按指定量膨胀的 `Rectangle`。 |
| static [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle, Rectangle) | 返回第三个 Rectangle 结构体，表示两个其他 Rectangle 结构体的交集。如果没有交集，则返回一个空的 Rectangle。 |
| static [Round](../../aspose.drawing/rectangle/round/)(RectangleF) | 通过将指定的 RectangleF 值四舍五入到最近的整数，将其转换为 Rectangle。 |
| static [Truncate](../../aspose.drawing/rectangle/truncate/)(RectangleF) | 通过截断 RectangleF 的值，将指定的 RectangleF 转换为 Rectangle。 |
| static [Union](../../aspose.drawing/rectangle/union/)(Rectangle, Rectangle) | 获取包含两个 Rectangle 结构并集的 Rectangle 结构。 |
| [Contains](../../aspose.drawing/rectangle/contains/#contains)(Point) | 确定指定的点是否位于此 Rectangle 结构内部。 |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_1)(Rectangle) | 确定由 *rect* 表示的矩形区域是否完全包含在由此 `Rectangle` 表示的矩形区域中。 |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_2)(int, int) | 确定指定的点是否位于此 Rectangle 结构内部。 |
| override [Equals](../../aspose.drawing/rectangle/equals/#equals_1)(object) | 测试 obj 是否为具有与此 Rectangle 结构相同位置和大小的 Rectangle 结构。 |
| [Equals](../../aspose.drawing/rectangle/equals/#equals)(Rectangle) | 测试 other `Rectangle` 结构是否具有与此 `Rectangle` 结构相同的位置和大小。 |
| override [GetHashCode](../../aspose.drawing/rectangle/gethashcode/)() | 返回此 Rectangle 结构的哈希码。有关哈希码使用的信息，请参阅 GetHashCode。 |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate)(Size) | 按指定的量放大此 Rectangle。 |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate_1)(int, int) | 按指定的量放大此 Rectangle。 |
| [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle) | 用此 Rectangle 与指定 Rectangle 的交集替换此 Rectangle。 |
| [IntersectsWith](../../aspose.drawing/rectangle/intersectswith/)(Rectangle) | 确定此矩形是否与 *rect* 相交。 |
| [Offset](../../aspose.drawing/rectangle/offset/#offset)(Point) | 按指定量调整此矩形的位置。 |
| [Offset](../../aspose.drawing/rectangle/offset/#offset_1)(int, int) | 按指定量调整此矩形的位置。 |
| override [ToString](../../aspose.drawing/rectangle/tostring/)() | 将此 `Rectangle` 的属性转换为可读的字符串。 |
| [operator ==](../../aspose.drawing/rectangle/op_equality/) | 测试两个 Rectangle 结构的位置和大小是否相等。 |
| [operator !=](../../aspose.drawing/rectangle/op_inequality/) | 测试两个 Rectangle 结构的位置或大小是否不同。 |

## 字段

| 名称 | 描述 |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectangle/empty/) | 表示一个属性未初始化的 Rectangle 结构。 |

### 另请参阅

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


