---
title: "结构体 Point"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Point 结构体。表示整数 x 和 y 坐标的有序对，定义二维平面上的一点。"
type: docs
weight: 900
url: /zh/net/aspose.drawing/point/
---
## Point structure

表示一对整数 x 和 y 坐标，定义二维平面上的一点。

```csharp
public struct Point : IEquatable<Point>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Point](point/#constructor_1)(int) | 使用整数值指定的坐标初始化 `Point` 结构体的新实例。 |
| [Point](point/#constructor)(Size) | 从 [`Size`](../size/) 初始化 `Point` 结构体的新实例。 |
| [Point](point/#constructor_2)(int, int) | 使用指定的坐标初始化 `Point` 结构体的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [IsEmpty](../../aspose.drawing/point/isempty/) { get; } | 获取一个值，指示此 Point 是否为空。 |
| [X](../../aspose.drawing/point/x/) { get; set; } | 获取或设置此 Point 的 x 坐标。 |
| [Y](../../aspose.drawing/point/y/) { get; set; } | 获取或设置此 Point 的 y 坐标。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [Add](../../aspose.drawing/point/add/)(Point, Size) | 将指定的 Size 添加到指定的 Point。 |
| static [Ceiling](../../aspose.drawing/point/ceiling/)(PointF) | 通过对所有坐标执行向上取整操作，将 [`PointF`](../pointf/) 转换为 `Point`。 |
| static [Round](../../aspose.drawing/point/round/)(PointF) | 通过将 Point 值四舍五入到最近的整数，将指定的 PointF 转换为 Point 对象。 |
| static [Subtract](../../aspose.drawing/point/subtract/)(Point, Size) | 通过给定 [`Size`](../size/) 的负值平移 `Point`。 |
| static [Truncate](../../aspose.drawing/point/truncate/)(PointF) | 通过对所有坐标执行截断操作，将 PointF 转换为 Point。 |
| override [Equals](../../aspose.drawing/point/equals/#equals_1)(object) | 指定此 Point 是否包含与指定对象相同的坐标。 |
| [Equals](../../aspose.drawing/point/equals/#equals)(Point) | 测试另一个 `Point` 结构是否具有与此 `Point` 结构相同的位置。 |
| override [GetHashCode](../../aspose.drawing/point/gethashcode/)() | 返回此 Point 的哈希码。 |
| [Offset](../../aspose.drawing/point/offset/#offset)(Point) | 通过指定的 Point 平移此 Point。 |
| [Offset](../../aspose.drawing/point/offset/#offset_1)(int, int) | 通过指定的量平移此 Point。 |
| override [ToString](../../aspose.drawing/point/tostring/)() | 将此 `Point` 的属性转换为可读的字符串。 |
| [operator +](../../aspose.drawing/point/op_addition/) | 通过给定的 [`Size`](../size/) 平移 `Point`。 |
| [operator ==](../../aspose.drawing/point/op_equality/) | 比较两个 Point 对象。结果指定两个 Point 对象的 X 和 Y 属性的值是否相等。 |
| [explicit operator](../../aspose.drawing/point/op_explicit/) | 使用指定 `Point` 的坐标创建一个 [`Size`](../size/)。 |
| [implicit operator](../../aspose.drawing/point/op_implicit/) | 将指定的 Point 结构转换为 PointF 结构。 |
| [operator !=](../../aspose.drawing/point/op_inequality/) | 比较两个 Point 对象。结果指定两个 Point 对象的 X 或 Y 属性的值是否不相等。 |
| [operator -](../../aspose.drawing/point/op_subtraction/) | 通过给定 [`Size`](../size/) 的负值平移 `Point`。 |

## 字段

| 名称 | 描述 |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/point/empty/) | 表示一个 X 和 Y 值均为零的 Point。 |

### 另请参阅

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


