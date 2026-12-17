---
title: "GraphicsPath.Widen"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "GraphicsPath 方法。向路径添加额外的轮廓。"
type: docs
weight: 360
url: /zh/net/aspose.drawing.drawing2d/graphicspath/widen/
---
## Widen(Pen) {#widen}

向路径添加额外的轮廓。

```csharp
public void Widen(Pen pen)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 笔 | 笔 | 一个 Pen，用于指定原始路径轮廓与此方法创建的新轮廓之间的宽度。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| NotImplementedException | 方法未实现。 |

### 另请参阅

* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix) {#widen_1}

向 GraphicsPath 添加额外的轮廓。

```csharp
public void Widen(Pen pen, Matrix matrix)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 笔 | 笔 | 一个 Pen，用于指定原始路径轮廓与此方法创建的新轮廓之间的宽度。 |
| matrix | Matrix | 一个 Matrix，用于指定在加宽之前要应用于路径的变换。 |

### 另请参阅

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix, float) {#widen_2}

用在使用指定的 pen 绘制此路径时填充的区域所包围的曲线替换此 GraphicsPath。

```csharp
public void Widen(Pen pen, Matrix matrix, float flatness)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 笔 | 笔 | 一个 Pen，用于指定原始路径轮廓与此方法创建的新轮廓之间的宽度。 |
| matrix | Matrix | 一个 Matrix，用于指定在加宽之前要应用于路径的变换。 |
| 平滑度 | Single | 一个指定曲线平滑度的值。 |

## 备注

MS System.Drawing 实现会在 Widen() 中调用 Flatten() 或使用相同的算法。Aspose.Drawing 实现使用 Skia 算法，而不将曲线替换为线段。它会忽略 `flatness` 参数。

### 另请参阅

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


