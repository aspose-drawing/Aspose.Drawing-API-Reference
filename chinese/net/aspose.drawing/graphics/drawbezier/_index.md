---
title: "Graphics.DrawBezier"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Graphics 方法。绘制由四个 PointF 结构定义的 Bézier 样条。"
type: docs
weight: 270
url: /zh/net/aspose.drawing/graphics/drawbezier/
---
## DrawBezier(Pen, PointF, PointF, PointF, PointF) {#drawbezier}

绘制由四个 PointF 结构定义的贝塞尔样条曲线。

```csharp
public void DrawBezier(Pen pen, PointF pt1, PointF pt2, PointF pt3, PointF pt4)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 笔 | 笔 | 决定曲线颜色、宽度和样式的笔。 |
| pt1 | PointF | PointF 结构，表示曲线的起始点。 |
| pt2 | PointF | PointF 结构，表示曲线的第一个控制点。 |
| pt3 | PointF | PointF 结构表示曲线的第二个控制点。 |
| pt4 | PointF | PointF 结构表示曲线的结束点。 |

### 另请参阅

* class [Pen](../../pen/)
* struct [PointF](../../pointf/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## DrawBezier(Pen, float, float, float, float, float, float, float, float) {#drawbezier_1}

绘制由四个表示点的有序坐标对定义的贝塞尔样条曲线。

```csharp
public void DrawBezier(Pen pen, float x1, float y1, float x2, float y2, float x3, float y3, 
    float x4, float y4)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 笔 | 笔 | 决定曲线颜色、宽度和样式的笔。 |
| x1 | Single | 曲线起点的 x 坐标。 |
| y1 | Single | 曲线起点的 y 坐标。 |
| x2 | Single | 曲线第一个控制点的 x 坐标。 |
| y2 | Single | 曲线第一个控制点的 y 坐标。 |
| x3 | Single | 曲线第二个控制点的 x 坐标。 |
| y3 | Single | 曲线第二个控制点的 y 坐标。 |
| x4 | Single | 曲线结束点的 x 坐标。 |
| y4 | Single | 曲线结束点的 y 坐标。 |

### 另请参阅

* class [Pen](../../pen/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


