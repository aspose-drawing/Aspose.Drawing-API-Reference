---
title: "结构体 Size"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "System.Drawing.Size 结构体。存储一对有序整数，通常表示矩形的宽度和高度。"
type: docs
weight: 1040
url: /zh/net/system.drawing/size/
---
## Size structure

存储一对整数，通常表示矩形的宽度和高度。

```csharp
public struct Size : IEquatable<Size>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Size](size/#constructor_1)(Point) | 从指定的 Point 初始化 `Size` 结构体的新实例。 |
| [Size](size/#constructor)(int, int) | 从指定的尺寸初始化 `Size` 结构体的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Height](../../system.drawing/size/height/) { get; set; } | 获取或设置此 Size 的垂直分量。 |
| [IsEmpty](../../system.drawing/size/isempty/) { get; } | 获取一个值，指示此 Size 的宽度和高度是否为 0。 |
| [Width](../../system.drawing/size/width/) { get; set; } | 获取或设置此 Size 的水平分量。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [Add](../../system.drawing/size/add/)(Size, Size) | 将一个 Size 结构的宽度和高度加到另一个 Size 结构的宽度和高度上。 |
| static [Ceiling](../../system.drawing/size/ceiling/)(SizeF) | 通过将指定的 SizeF 结构的值向上取整为更大的整数，将其转换为 Size 结构。 |
| static [Round](../../system.drawing/size/round/)(SizeF) | 通过将指定的 SizeF 结构的值四舍五入为最近的整数，将其转换为 Size 结构。 |
| static [Subtract](../../system.drawing/size/subtract/)(Size, Size) | 从另一个 Size 结构的宽度和高度中减去一个 Size 结构的宽度和高度。 |
| static [Truncate](../../system.drawing/size/truncate/)(SizeF) | 通过将指定的 SizeF 结构的值截断为下一个更小的整数，将其转换为 Size 结构。 |
| override [Equals](../../system.drawing/size/equals/#equals_1)(object) | 测试指定的对象是否为具有与此 Size 相同尺寸的 Size。 |
| [Equals](../../system.drawing/size/equals/#equals)(Size) | 测试其他 `Size` 结构是否具有与此 `Size` 结构相同的大小。 |
| override [GetHashCode](../../system.drawing/size/gethashcode/)() | 返回此 Size 结构的哈希代码。 |
| override [ToString](../../system.drawing/size/tostring/)() | 将此 `Size` 的属性转换为可读的字符串。 |
| [operator +](../../system.drawing/size/op_addition/) | 将一个 Size 结构的宽度和高度加到另一个 Size 结构的宽度和高度上。 |
| [operator /](../../system.drawing/size/op_division/#op_division) | 将 `Size` 除以 Int32，生成 `Size`。（2 个运算符） |
| [operator ==](../../system.drawing/size/op_equality/) | 测试两个 Size 结构是否相等。 |
| [explicit operator](../../system.drawing/size/op_explicit/) | 将指定的 Size 转换为 Point。 |
| [implicit operator](../../system.drawing/size/op_implicit/) | 将指定的 Size 转换为 SizeF。 |
| [operator !=](../../system.drawing/size/op_inequality/) | 测试两个 Size 结构是否不同。 |
| [operator *](../../system.drawing/size/op_multiply/#op_multiply) | 将 `Size` 乘以 Int32，生成 `Size`。（4 个运算符） |
| [operator -](../../system.drawing/size/op_subtraction/) | 从另一个 Size 结构的宽度和高度中减去一个 Size 结构的宽度和高度。 |

## 字段

| 名称 | 描述 |
| --- | --- |
| static readonly [Empty](../../system.drawing/size/empty/) | 获取一个 Height 和 Width 值为 0 的 Size 结构。 |

### 另请参阅

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


