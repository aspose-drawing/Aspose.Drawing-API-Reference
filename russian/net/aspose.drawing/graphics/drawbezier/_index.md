---
title: "Graphics.DrawBezier"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Метод Graphics. Рисует сплайн Безье, определённый четырьмя структурами PointF"
type: docs
weight: 270
url: /ru/net/aspose.drawing/graphics/drawbezier/
---
## DrawBezier(Pen, PointF, PointF, PointF, PointF) {#drawbezier}

Рисует сплайн Безье, определённый четырьмя структурами PointF.

```csharp
public void DrawBezier(Pen pen, PointF pt1, PointF pt2, PointF pt3, PointF pt4)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| pen | Pen | Pen, определяющий цвет, ширину и стиль кривой. |
| pt1 | PointF | Структура PointF, представляющая начальную точку кривой. |
| pt2 | PointF | Структура PointF, представляющая первую контрольную точку кривой. |
| pt3 | PointF | Структура PointF, представляющая вторую контрольную точку кривой. |
| pt4 | PointF | Структура PointF, представляющая конечную точку кривой. |

### См. также

* class [Pen](../../pen/)
* struct [PointF](../../pointf/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## DrawBezier(Pen, float, float, float, float, float, float, float, float) {#drawbezier_1}

Рисует сплайн Безье, определённый четырьмя упорядоченными парами координат, представляющими точки.

```csharp
public void DrawBezier(Pen pen, float x1, float y1, float x2, float y2, float x3, float y3, 
    float x4, float y4)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| pen | Pen | Pen, определяющий цвет, ширину и стиль кривой. |
| x1 | Single | Координата x начальной точки кривой. |
| y1 | Single | Y-координата начальной точки кривой. |
| x2 | Single | X-координата первой управляющей точки кривой. |
| y2 | Single | Y-координата первой управляющей точки кривой. |
| x3 | Single | X-координата второй управляющей точки кривой. |
| y3 | Single | Y-координата второй управляющей точки кривой. |
| x4 | Single | X-координата конечной точки кривой. |
| y4 | Single | Y-координата конечной точки кривой. |

### См. также

* class [Pen](../../pen/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


