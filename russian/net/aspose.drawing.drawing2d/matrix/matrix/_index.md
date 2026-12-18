---
title: "Matrix.Matrix"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Конструктор Matrix. Инициализирует новый экземпляр класса Matrix как единичную матрицу"
type: docs
weight: 10
url: /ru/net/aspose.drawing.drawing2d/matrix/matrix/
---
## Matrix() {#constructor}

Инициализирует новый экземпляр класса Matrix как единичную матрицу.

```csharp
public Matrix()
```

### См. также

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(float, float, float, float, float, float) {#constructor_3}

Инициализирует новый экземпляр класса Matrix с указанными элементами.

```csharp
public Matrix(float m11, float m12, float m21, float m22, float dx, float dy)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| m11 | Single | Значение в первой строке и первом столбце новой Matrix. |
| m12 | Single | Значение в первой строке и втором столбце новой Matrix. |
| m21 | Single | Значение во второй строке и первом столбце новой Matrix. |
| m22 | Single | Значение во второй строке и втором столбце новой Matrix. |
| dx | Single | Значение в третьей строке и первом столбце новой Matrix. |
| dy | Single | Значение в третьей строке и втором столбце новой Matrix. |

### См. также

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(Rectangle, Point[]) {#constructor_1}

Инициализирует новый экземпляр класса [`Matrix`](../) геометрическим преобразованием, определяемым указанным прямоугольником и массивом точек.

```csharp
public Matrix(Rectangle rect, Point[] plgpts)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| rect | Rectangle | Структура Rectangle, представляющая прямоугольник, подлежащий преобразованию. |
| plgpts | Point[] | Массив из трёх структур Point, представляющих точки параллелограмма, в который будут преобразованы верхний‑левый, верхний‑правый и нижний‑левый углы прямоугольника. Нижний‑правый угол параллелограмма подразумевается первыми тремя углами. |

### См. также

* struct [Rectangle](../../../aspose.drawing/rectangle/)
* struct [Point](../../../aspose.drawing/point/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(RectangleF, PointF[]) {#constructor_2}

Инициализирует новый экземпляр класса [`Matrix`](../) геометрическим преобразованием, определяемым указанным прямоугольником и массивом точек.

```csharp
public Matrix(RectangleF rect, PointF[] plgpts)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| rect | RectangleF | Структура RectangleF, представляющая прямоугольник, подлежащий преобразованию. |
| plgpts | PointF[] | Массив из трёх структур PointF, представляющих точки параллелограмма, в который будут преобразованы верхний‑левый, верхний‑правый и нижний‑левый углы прямоугольника. Нижний‑правый угол параллелограмма подразумевается первыми тремя углами. |

### См. также

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* struct [PointF](../../../aspose.drawing/pointf/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)


