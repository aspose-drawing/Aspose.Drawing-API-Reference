---
title: "GraphicsPath.Warp"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Метод GraphicsPath. Применяет искажающее преобразование, определённое прямоугольником и параллелограммом, к этому GraphicsPath."
type: docs
weight: 350
url: /ru/net/aspose.drawing.drawing2d/graphicspath/warp/
---
## Warp(PointF[], RectangleF) {#warp}

Применяет искажающее преобразование, определённое прямоугольником и параллелограммом, к этому [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| destPoints | PointF[] | Массив структур PointF, определяющих параллелограмм, к которому преобразуется прямоугольник, определённый *srcRect*. Массив может содержать три или четыре элемента. Если массив содержит три элемента, нижний правый угол параллелограмма подразумевается первыми тремя точками. |
| srcRect | RectangleF | RectangleF, представляющий прямоугольник, преобразуемый в параллелограмм, определённый *destPoints*. |

### См. также

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix) {#warp_1}

Применяет искажающее преобразование, определённое прямоугольником и параллелограммом, к этому [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| destPoints | PointF[] | Массив структур PointF, определяющих параллелограмм, к которому преобразуется прямоугольник, определённый *srcRect*. Массив может содержать три или четыре элемента. Если массив содержит три элемента, нижний правый угол параллелограмма подразумевается первыми тремя точками. |
| srcRect | RectangleF | RectangleF, представляющий прямоугольник, преобразуемый в параллелограмм, определённый *destPoints*. |
| matrix | Matrix | Объект [`Matrix`](../../matrix/), определяющий геометрическое преобразование, применяемое к пути. |

### См. также

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode) {#warp_2}

Применяет искажающее преобразование, определённое прямоугольником и параллелограммом, к этому [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| destPoints | PointF[] | Массив структур PointF, определяющих параллелограмм, к которому преобразуется прямоугольник, определённый *srcRect*. Массив может содержать три или четыре элемента. Если массив содержит три элемента, нижний правый угол параллелограмма подразумевается первыми тремя точками. |
| srcRect | RectangleF | RectangleF, представляющий прямоугольник, преобразуемый в параллелограмм, определённый *destPoints*. |
| matrix | Matrix | Объект [`Matrix`](../../matrix/), определяющий геометрическое преобразование, применяемое к пути. |
| warpMode | WarpMode | Перечисление [`WarpMode`](../../warpmode/), которое определяет, использует ли данная операция искажения перспективный или билинейный режим. |

### См. также

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode, float) {#warp_3}

Применяет искажающее преобразование, определённое прямоугольником и параллелограммом, к этому [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode, 
    float flatness)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| destPoints | PointF[] | Массив структур PointF, определяющих параллелограмм, к которому преобразуется прямоугольник, определённый *srcRect*. Массив может содержать три или четыре элемента. Если массив содержит три элемента, нижний правый угол параллелограмма подразумевается первыми тремя точками. |
| srcRect | RectangleF | RectangleF, представляющий прямоугольник, преобразуемый в параллелограмм, определённый *destPoints*. |
| matrix | Matrix | Объект [`Matrix`](../../matrix/), определяющий геометрическое преобразование, применяемое к пути. |
| warpMode | WarpMode | Перечисление [`WarpMode`](../../warpmode/), которое определяет, использует ли данная операция искажения перспективный или билинейный режим. |
| плоскость | Single | Значение от 0 до 1, которое указывает, насколько плоским будет полученный путь. Для получения дополнительной информации см. методы Flatten. |

### См. также

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


