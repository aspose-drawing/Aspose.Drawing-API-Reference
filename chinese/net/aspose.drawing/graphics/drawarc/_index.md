---
title: "Graphics.DrawArc"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Graphics 方法。绘制由 RectangleF 结构指定的椭圆的一部分弧线。"
type: docs
weight: 260
url: /zh/net/aspose.drawing/graphics/drawarc/
---
## DrawArc(Pen, RectangleF, float, float) {#drawarc}

绘制由 RectangleF 结构指定的椭圆部分的弧线。

```csharp
public void DrawArc(Pen pen, RectangleF rect, float startAngle, float sweepAngle)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 笔 | 笔 | 用于确定弧线颜色、宽度和样式的 Pen。 |
| rect | RectangleF | 定义椭圆边界的 RectangleF 结构。 |
| startAngle | Single | 从 x 轴顺时针测量到弧线起始点的角度（单位：度）。 |
| sweepAngle | Single | 从 startAngle 参数顺时针测量到弧线终点的角度（单位：度）。 |

### 另请参阅

* class [Pen](../../pen/)
* struct [RectangleF](../../rectanglef/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## DrawArc(Pen, float, float, float, float, float, float) {#drawarc_1}

绘制由一对坐标、宽度和高度指定的椭圆部分的弧线。

```csharp
public void DrawArc(Pen pen, float x, float y, float width, float height, float startAngle, 
    float sweepAngle)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 笔 | 笔 | 用于确定弧线颜色、宽度和样式的 Pen。 |
| x | Single | 定义椭圆的矩形左上角的 x 坐标。 |
| y | Single | 定义椭圆的矩形左上角的 y 坐标。 |
| width | Single | 定义椭圆的矩形的宽度。 |
| height | Single | 定义椭圆的矩形的高度。 |
| startAngle | Single | 从 x 轴顺时针测量到弧线起始点的角度（单位：度）。 |
| sweepAngle | Single | 从 startAngle 参数顺时针测量到弧线终点的角度（单位：度）。 |

### 另请参阅

* class [Pen](../../pen/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


