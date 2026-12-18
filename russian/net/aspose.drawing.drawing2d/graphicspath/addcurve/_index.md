---
title: "GraphicsPath.AddCurve"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Метод GraphicsPath. Добавляет сплайн‑кривую к текущей фигуре. Используется кардинальная сплайн‑кривая, потому что кривая проходит через каждую точку в массиве."
type: docs
weight: 110
url: /ru/net/aspose.drawing.drawing2d/graphicspath/addcurve/
---
## AddCurve(Point[]) {#addcurve_3}

Добавляет сплайн‑кривую к текущей фигуре. Используется кардинальная сплайн‑кривая, потому что кривая проходит через каждую точку в массиве.

```csharp
public void AddCurve(Point[] points)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| точки | Point[] | Массив структур Point, представляющих точки, определяющие кривую. |

### См. также

* struct [Point](../../../aspose.drawing/point/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[]) {#addcurve}

Добавляет сплайн‑кривую к текущей фигуре. Используется кардинальная сплайн‑кривая, потому что кривая проходит через каждую точку в массиве.

```csharp
public void AddCurve(PointF[] points)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| точки | PointF[] | Массив структур PointF, представляющих точки, определяющие кривую. |

### См. также

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], float) {#addcurve_2}

Добавляет сплайн‑кривую к текущей фигуре.

```csharp
public void AddCurve(PointF[] points, float tension)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| точки | PointF[] | Массив структур PointF, представляющих точки, определяющие кривую. |
| натяжение | Single | Значение, определяющее степень изгиба кривой между управляющими точками. Значения больше 1 дают непредсказуемые результаты. |

### См. также

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], int, int, float) {#addcurve_1}

Добавляет сплайн‑кривую к текущей фигуре.

```csharp
public void AddCurve(PointF[] points, int offset, int numberOfSegments, float tension)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| точки | PointF[] | Массив структур PointF, представляющих точки, определяющие кривую. |
| смещение | Int32 | Индекс элемента в массиве *points*, используемого в качестве первой точки кривой. |
| числоСегментов | Int32 | Количество сегментов, используемых для рисования кривой. Сегмент можно рассматривать как линию, соединяющую две точки. |
| натяжение | Single | Значение, определяющее степень изгиба кривой между управляющими точками. Значения больше 1 дают непредсказуемые результаты. |

### См. также

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


