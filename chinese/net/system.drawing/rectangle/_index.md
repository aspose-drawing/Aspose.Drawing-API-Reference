---
title: "结构体 Rectangle"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "System.Drawing.Rectangle 结构体。存储一组四个整数，表示矩形的位置和大小。"
type: docs
weight: 1000
url: /zh/net/system.drawing/rectangle/
---
## Rectangle structure

存储四个整数，表示矩形的位置和大小。

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Rectangle](rectangle/#constructor_1)(Point, Size) | 使用指定的位置和大小初始化 `Rectangle` 结构体的新实例。 |
| [Rectangle](rectangle/#constructor)(int, int, int, int) | 使用指定的位置和大小初始化 Rectangle 结构的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Bottom](../../system.drawing/rectangle/bottom/) { get; } | 获取此 Rectangle 结构体的 Y 坐标，该坐标为 Y 属性值与 Height 属性值之和。 |
| [Height](../../system.drawing/rectangle/height/) { get; set; } | 获取或设置此 Rectangle 结构体的高度。 |
| [IsEmpty](../../system.drawing/rectangle/isempty/) { get; } | 获取一个值，指示此 `Rectangle` 的所有数值属性是否为零。 |
| [Left](../../system.drawing/rectangle/left/) { get; } | 获取此 Rectangle 结构体左边缘的 X 坐标。 |
| [Location](../../system.drawing/rectangle/location/) { get; set; } | 获取或设置此 Rectangle 结构体左上角的坐标。 |
| [Right](../../system.drawing/rectangle/right/) { get; } | 获取此 Rectangle 结构体的 X 坐标，该坐标为 X 属性值与 Width 属性值之和。 |
| [Size](../../system.drawing/rectangle/size/) { get; set; } | 获取或设置此 Rectangle 的大小。 |
| [Top](../../system.drawing/rectangle/top/) { get; } | 获取此 Rectangle 结构体顶部边缘的 Y 坐标。 |
| [Width](../../system.drawing/rectangle/width/) { get; set; } | 获取或设置此 Rectangle 结构体的宽度。 |
| [X](../../system.drawing/rectangle/x/) { get; set; } | 获取或设置此 Rectangle 结构体左上角的 X 坐标。 |
| [Y](../../system.drawing/rectangle/y/) { get; set; } | 获取或设置此 Rectangle 结构体左上角的 Y 坐标。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [Ceiling](../../system.drawing/rectangle/ceiling/)(RectangleF) | 通过将 RectangleF 值向上取整为更大的整数，将指定的 RectangleF 结构体转换为 Rectangle 结构体。 |
| static [FromLTRB](../../system.drawing/rectangle/fromltrb/)(int, int, int, int) | 使用指定的边缘位置创建 Rectangle 结构体。 |
| static [Inflate](../../system.drawing/rectangle/inflate/)(Rectangle, int, int) | 创建一个按指定量膨胀的 `Rectangle`。 |
| static [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle, Rectangle) | 返回第三个 Rectangle 结构体，表示两个其他 Rectangle 结构体的交集。如果没有交集，则返回一个空的 Rectangle。 |
| static [Round](../../system.drawing/rectangle/round/)(RectangleF) | 通过将指定的 RectangleF 值四舍五入到最近的整数，将其转换为 Rectangle。 |
| static [Truncate](../../system.drawing/rectangle/truncate/)(RectangleF) | 通过截断 RectangleF 的值，将指定的 RectangleF 转换为 Rectangle。 |
| static [Union](../../system.drawing/rectangle/union/)(Rectangle, Rectangle) | 获取包含两个 Rectangle 结构并集的 Rectangle 结构。 |
| [Contains](../../system.drawing/rectangle/contains/#contains_1)(Point) | 确定指定的点是否位于此 Rectangle 结构内部。 |
| [Contains](../../system.drawing/rectangle/contains/#contains_2)(Rectangle) | 确定由 *rect* 表示的矩形区域是否完全包含在由此 `Rectangle` 表示的矩形区域中。 |
| [Contains](../../system.drawing/rectangle/contains/#contains)(int, int) | 确定指定的点是否位于此 Rectangle 结构内部。 |
| override [Equals](../../system.drawing/rectangle/equals/#equals_1)(object) | 测试 obj 是否为具有与此 Rectangle 结构相同位置和大小的 Rectangle 结构。 |
| [Equals](../../system.drawing/rectangle/equals/#equals)(Rectangle) | 测试 other `Rectangle` 结构是否具有与此 `Rectangle` 结构相同的位置和大小。 |
| override [GetHashCode](../../system.drawing/rectangle/gethashcode/)() | 返回此 Rectangle 结构的哈希码。有关哈希码使用的信息，请参阅 GetHashCode。 |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate_1)(Size) | 按指定的量放大此 Rectangle。 |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate)(int, int) | 按指定的量放大此 Rectangle。 |
| [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle) | 用此 Rectangle 与指定 Rectangle 的交集替换此 Rectangle。 |
| [IntersectsWith](../../system.drawing/rectangle/intersectswith/)(Rectangle) | 确定此矩形是否与 *rect* 相交。 |
| [Offset](../../system.drawing/rectangle/offset/#offset_1)(Point) | 按指定量调整此矩形的位置。 |
| [Offset](../../system.drawing/rectangle/offset/#offset)(int, int) | 按指定量调整此矩形的位置。 |
| override [ToString](../../system.drawing/rectangle/tostring/)() | 将此 `Rectangle` 的属性转换为可读的字符串。 |
| [operator ==](../../system.drawing/rectangle/op_equality/) | 测试两个 Rectangle 结构的位置和大小是否相等。 |
| [operator !=](../../system.drawing/rectangle/op_inequality/) | 测试两个 Rectangle 结构的位置或大小是否不同。 |

## 字段

| 名称 | 描述 |
| --- | --- |
| static readonly [Empty](../../system.drawing/rectangle/empty/) | 表示一个属性未初始化的 Rectangle 结构。 |

### 另请参阅

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


