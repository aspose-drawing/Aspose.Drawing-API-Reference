---
title: "结构 SizeF"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "System.Drawing.SizeF 结构。存储一对有序的浮点数，通常表示矩形的宽度和高度。"
type: docs
weight: 1050
url: /zh/net/system.drawing/sizef/
---
## SizeF structure

存储一对浮点数，通常表示矩形的宽度和高度。

```csharp
public struct SizeF : IEquatable<SizeF>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [SizeF](sizef/#constructor_1)(PointF) | 初始化 `SizeF` 结构的新实例。 |
| [SizeF](sizef/#constructor_2)(SizeF) | 初始化 `SizeF` 结构的新实例。 |
| [SizeF](sizef/#constructor)(float, float) | 根据指定的尺寸初始化 SizeF 结构的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Height](../../system.drawing/sizef/height/) { get; set; } | 获取或设置此 SizeF 结构的垂直分量。 |
| [IsEmpty](../../system.drawing/sizef/isempty/) { get; } | 获取一个值，指示此 SizeF 结构的宽度和高度是否为零。 |
| [Width](../../system.drawing/sizef/width/) { get; set; } | 获取或设置此 SizeF 结构的水平分量。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [Add](../../system.drawing/sizef/add/)(SizeF, SizeF) | 将一个 SizeF 结构的宽度和高度加到另一个 SizeF 结构的宽度和高度上。 |
| static [Subtract](../../system.drawing/sizef/subtract/)(SizeF, SizeF) | 从另一个 SizeF 结构的宽度和高度中减去一个 SizeF 结构的宽度和高度。 |
| override [Equals](../../system.drawing/sizef/equals/#equals_1)(object) | 测试指定的对象是否为具有与此 SizeF 结构相同尺寸的 SizeF 结构。 |
| [Equals](../../system.drawing/sizef/equals/#equals)(SizeF) | 测试 other `SizeF` 结构是否具有与此 `SizeF` 结构相同的大小。 |
| override [GetHashCode](../../system.drawing/sizef/gethashcode/)() | 返回此 SizeF 结构的哈希码。 |
| [ToPointF](../../system.drawing/sizef/topointf/)() | 将 SizeF 结构转换为 PointF 结构。 |
| [ToSize](../../system.drawing/sizef/tosize/)() | 将 SizeF 结构转换为 Size 结构。 |
| override [ToString](../../system.drawing/sizef/tostring/)() | 将此 `SizeF` 的属性转换为可读的字符串。 |
| [operator +](../../system.drawing/sizef/op_addition/) | 将一个 SizeF 结构的宽度和高度加到另一个 SizeF 结构的宽度和高度上。 |
| [operator /](../../system.drawing/sizef/op_division/) | 将 `SizeF` 除以 Single，生成 `SizeF`。 |
| [operator ==](../../system.drawing/sizef/op_equality/) | 测试两个 SizeF 结构是否相等。 |
| [explicit operator](../../system.drawing/sizef/op_explicit/) | 将指定的 `SizeF` 转换为 [`PointF`](../pointf/)。 |
| [operator !=](../../system.drawing/sizef/op_inequality/) | 测试两个 SizeF 结构是否不同。 |
| [operator *](../../system.drawing/sizef/op_multiply/#op_multiply) | 将 `SizeF` 乘以 Single，生成 `SizeF`。（2 个运算符） |
| [operator -](../../system.drawing/sizef/op_subtraction/) | 从另一个 SizeF 结构的宽度和高度中减去一个 SizeF 结构的宽度和高度。 |

## 字段

| 名称 | 描述 |
| --- | --- |
| static readonly [Empty](../../system.drawing/sizef/empty/) | 获取一个 Height 和 Width 值为 0 的 SizeF 结构。 |

### 另请参阅

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


