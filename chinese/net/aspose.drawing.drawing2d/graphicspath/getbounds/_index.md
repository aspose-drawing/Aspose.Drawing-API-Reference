---
title: "GraphicsPath.GetBounds"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "GraphicsPath 方法。返回一个包围此 GraphicsPath 的矩形"
type: docs
weight: 260
url: /zh/net/aspose.drawing.drawing2d/graphicspath/getbounds/
---
## GetBounds() {#getbounds}

返回一个包围此 GraphicsPath 的矩形。

```csharp
public RectangleF GetBounds()
```

### 返回值

表示包围此 GraphicsPath 的矩形的 RectangleF。

### 另请参阅

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## GetBounds(Matrix) {#getbounds_1}

当此路径被指定的矩阵变换时，返回一个包围此 GraphicsPath 的矩形。

```csharp
public RectangleF GetBounds(Matrix matrix)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| matrix | Matrix | 指定在计算包围矩形之前要应用于此路径的变换的 Matrix。此路径不会被永久变换；该变换仅在计算包围矩形的过程中使用。 |

### 返回值

表示包围此 GraphicsPath 的矩形的 RectangleF。

### 另请参阅

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## GetBounds(Matrix, Pen) {#getbounds_2}

当当前路径被指定的矩阵变换并使用指定的 Pen 绘制时，返回一个包围此 GraphicsPath 的矩形。

```csharp
public RectangleF GetBounds(Matrix matrix, Pen pen)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| matrix | Matrix | 指定在计算包围矩形之前要应用于此路径的变换的 Matrix。此路径不会被永久变换；该变换仅在计算包围矩形的过程中使用。 |
| 笔 | 笔 | 用于绘制 GraphicsPath 的 Pen。 |

### 返回值

表示包围此 GraphicsPath 的矩形的 RectangleF。

### 另请参阅

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


