---
title: "GraphicsPath.GetBounds"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Метод GraphicsPath. Возвращает прямоугольник, ограничивающий этот GraphicsPath."
type: docs
weight: 260
url: /ru/net/aspose.drawing.drawing2d/graphicspath/getbounds/
---
## GetBounds() {#getbounds}

Возвращает прямоугольник, ограничивающий этот GraphicsPath.

```csharp
public RectangleF GetBounds()
```

### Возвращаемое значение

Прямоугольник RectangleF, представляющий прямоугольник, ограничивающий этот GraphicsPath.

### См. также

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## GetBounds(Matrix) {#getbounds_1}

Возвращает прямоугольник, ограничивающий этот GraphicsPath, когда этот путь трансформируется указанной матрицей.

```csharp
public RectangleF GetBounds(Matrix matrix)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| матрица | Matrix | Матрица Matrix, определяющая преобразование, применяемое к этому пути перед вычислением ограничивающего прямоугольника. Этот путь не преобразуется постоянно; преобразование используется только в процессе вычисления ограничивающего прямоугольника. |

### Возвращаемое значение

Прямоугольник RectangleF, представляющий прямоугольник, ограничивающий этот GraphicsPath.

### См. также

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## GetBounds(Matrix, Pen) {#getbounds_2}

Возвращает прямоугольник, ограничивающий этот GraphicsPath, когда текущий путь трансформируется указанной матрицей и рисуется указанным Pen.

```csharp
public RectangleF GetBounds(Matrix matrix, Pen pen)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| матрица | Matrix | Матрица Matrix, определяющая преобразование, применяемое к этому пути перед вычислением ограничивающего прямоугольника. Этот путь не преобразуется постоянно; преобразование используется только в процессе вычисления ограничивающего прямоугольника. |
| pen | Pen | Карандаш Pen, которым рисуется GraphicsPath. |

### Возвращаемое значение

Прямоугольник RectangleF, представляющий прямоугольник, ограничивающий этот GraphicsPath.

### См. также

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


