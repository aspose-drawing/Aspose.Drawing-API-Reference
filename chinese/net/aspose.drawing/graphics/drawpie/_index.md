---
title: "Graphics.DrawPie"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Graphics 方法。绘制由 RectangleF 结构指定的椭圆和两条径向线定义的饼形。"
type: docs
weight: 400
url: /zh/net/aspose.drawing/graphics/drawpie/
---
## DrawPie(Pen, RectangleF, float, float) {#drawpie}

绘制由 RectangleF 结构指定的椭圆和两条径向线定义的饼形。

```csharp
public void DrawPie(Pen pen, RectangleF rect, float startAngle, float sweepAngle)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 笔 | 笔 | 决定饼形颜色、宽度和样式的 Pen。 |
| rect | RectangleF | 表示定义饼形所在椭圆的边界矩形的 RectangleF 结构。 |
| startAngle | Single | 从 x 轴顺时针测量到饼形第一边的角度（以度为单位）。 |
| sweepAngle | Single | 从 startAngle 参数顺时针测量到饼形第二边的角度（以度为单位）。 |

### 另请参阅

* class [Pen](../../pen/)
* struct [RectangleF](../../rectanglef/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## DrawPie(Pen, float, float, float, float, float, float) {#drawpie_1}

绘制由坐标对、宽度、高度和两条径向线指定的椭圆定义的饼形。

```csharp
public void DrawPie(Pen pen, float x, float y, float width, float height, float startAngle, 
    float sweepAngle)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 笔 | 笔 | 决定饼形颜色、宽度和样式的 Pen。 |
| x | Single | 定义饼形所在椭圆的边界矩形左上角的 x 坐标。 |
| y | Single | 定义饼形所在椭圆的边界矩形左上角的 y 坐标。 |
| width | Single | 定义饼形所在椭圆的边界矩形的宽度。 |
| height | Single | 定义饼形所在椭圆的边界矩形的高度。 |
| startAngle | Single | 从 x 轴顺时针测量到饼形第一边的角度（以度为单位）。 |
| sweepAngle | Single | 从 startAngle 参数顺时针测量到饼形第二边的角度（以度为单位）。 |

### 另请参阅

* class [Pen](../../pen/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


