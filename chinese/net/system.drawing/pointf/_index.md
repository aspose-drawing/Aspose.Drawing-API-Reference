---
title: "结构体 PointF"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "System.Drawing.PointF 结构体。表示一对有序的浮点数 x 和 y 坐标，定义二维平面上的一个点。"
type: docs
weight: 910
url: /zh/net/system.drawing/pointf/
---
## PointF structure

表示一对浮点数 x 和 y 坐标，定义二维平面上的一点。

```csharp
public struct PointF : IEquatable<PointF>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [PointF](pointf/)(float, float) | 使用指定坐标初始化 PointF 结构的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [IsEmpty](../../system.drawing/pointf/isempty/) { get; } | 获取一个值，指示此 PointF 是否为空。 |
| [X](../../system.drawing/pointf/x/) { get; set; } | 获取或设置此 PointF 的 x 坐标。 |
| [Y](../../system.drawing/pointf/y/) { get; set; } | 获取或设置此 PointF 的 y 坐标。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [Add](../../system.drawing/pointf/add/#add)(PointF, Size) | 按指定的 SizeF 平移给定的 PointF。 |
| static [Add](../../system.drawing/pointf/add/#add_1)(PointF, SizeF) | 按指定的 SizeF 平移给定的 PointF。 |
| static [Subtract](../../system.drawing/pointf/subtract/#subtract)(PointF, Size) | 通过给定的 [`Size`](../size/) 的相反值平移 `PointF`。 |
| static [Subtract](../../system.drawing/pointf/subtract/#subtract_1)(PointF, SizeF) | 通过给定的 [`Size`](../size/) 的相反值平移 `PointF`。 |
| override [Equals](../../system.drawing/pointf/equals/#equals_1)(object) | 指定此 PointF 是否包含与指定对象相同的坐标。 |
| [Equals](../../system.drawing/pointf/equals/#equals)(PointF) | 测试另一个 `PointF` 结构是否具有与此 `PointF` 结构相同的位置。 |
| override [GetHashCode](../../system.drawing/pointf/gethashcode/)() | 返回此实例的哈希码。 |
| override [ToString](../../system.drawing/pointf/tostring/)() | 将此 `PointF` 的属性转换为可读的字符串。 |
| [operator +](../../system.drawing/pointf/op_addition/#op_addition) | 通过给定的 [`Size`](../size/) 平移 `PointF`。（两个运算符） |
| [operator ==](../../system.drawing/pointf/op_equality/) | 比较两个 PointF 结构。结果指示这两个 PointF 结构的 X 和 Y 属性值是否相等。 |
| [operator !=](../../system.drawing/pointf/op_inequality/) | 确定指定点的坐标是否不相等。 |
| [operator -](../../system.drawing/pointf/op_subtraction/#op_subtraction) | 通过给定的 [`Size`](../size/) 的负值平移 `PointF`。（两个运算符） |

## 字段

| 名称 | 描述 |
| --- | --- |
| static readonly [Empty](../../system.drawing/pointf/empty/) | 表示一个新的 PointF 类实例，其成员数据保持未初始化。 |

### 另请参阅

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


