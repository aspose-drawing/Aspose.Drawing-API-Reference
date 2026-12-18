---
title: "Класс Matrix"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс Aspose.Drawing.Drawing2D.Matrix. Инкапсулирует аффинную матрицу 3×3, представляющую геометрическую трансформацию. Этот класс не может быть наследован"
type: docs
weight: 330
url: /ru/net/aspose.drawing.drawing2d/matrix/
---
## Matrix class

Инкапсулирует аффинную матрицу 3×3, представляющую геометрическое преобразование. Этот класс не может быть наследован.

```csharp
public sealed class Matrix : IDisposable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Matrix](matrix/#constructor)() | Инициализирует новый экземпляр класса Matrix как единичную матрицу. |
| [Matrix](matrix/#constructor_1)(Rectangle, Point[]) | Инициализирует новый экземпляр класса `Matrix` геометрическим преобразованием, определённым указанным прямоугольником и массивом точек. |
| [Matrix](matrix/#constructor_2)(RectangleF, PointF[]) | Инициализирует новый экземпляр класса `Matrix` геометрическим преобразованием, определённым указанным прямоугольником и массивом точек. |
| [Matrix](matrix/#constructor_3)(float, float, float, float, float, float) | Инициализирует новый экземпляр класса Matrix с указанными элементами. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Elements](../../aspose.drawing.drawing2d/matrix/elements/) { get; } | Возвращает массив значений с плавающей точкой, представляющих элементы этой Matrix. |
| [IsIdentity](../../aspose.drawing.drawing2d/matrix/isidentity/) { get; } | Возвращает значение, указывающее, является ли эта Matrix единичной матрицей. |
| [IsInvertible](../../aspose.drawing.drawing2d/matrix/isinvertible/) { get; } | Возвращает значение, указывающее, является ли эта Matrix обратимой. |
| [OffsetX](../../aspose.drawing.drawing2d/matrix/offsetx/) { get; } | Возвращает значение трансляции по оси x (значение dx, или элемент в третьей строке и первом столбце) этой Matrix. |
| [OffsetY](../../aspose.drawing.drawing2d/matrix/offsety/) { get; } | Возвращает значение трансляции по оси y (значение `dy`, или элемент в третьей строке и втором столбце) этой Matrix. |

## Методы

| Имя | Описание |
| --- | --- |
| [Clone](../../aspose.drawing.drawing2d/matrix/clone/)() | Создаёт точную копию этой Matrix. |
| [Dispose](../../aspose.drawing.drawing2d/matrix/dispose/)() | Освобождает все ресурсы, используемые этой Matrix. |
| [Invert](../../aspose.drawing.drawing2d/matrix/invert/)() | Инвертирует эту Matrix, если она обратима. |
| [Multiply](../../aspose.drawing.drawing2d/matrix/multiply/#multiply)(Matrix) | Умножает эту Matrix на матрицу, указанную в параметре *matrix*, предшествуя указанной Matrix. |
| [Multiply](../../aspose.drawing.drawing2d/matrix/multiply/#multiply_1)(Matrix, MatrixOrder) | Умножает эту Matrix на матрицу, указанную в параметре *matrix*, в порядке, указанном в параметре *order*. |
| [Reset](../../aspose.drawing.drawing2d/matrix/reset/)() | Сбрасывает эту Matrix, устанавливая элементы единичной матрицы. |
| [Rotate](../../aspose.drawing.drawing2d/matrix/rotate/#rotate)(float) | Добавляет к этой Matrix вращение по часовой стрелке вокруг начала координат на указанный угол. |
| [Rotate](../../aspose.drawing.drawing2d/matrix/rotate/#rotate_1)(float, MatrixOrder) | Применяет вращение по часовой стрелке на величину, указанную в параметре angle, вокруг начала координат (нулевые координаты x и y) для этой Matrix. |
| [RotateAt](../../aspose.drawing.drawing2d/matrix/rotateat/#rotateat)(float, PointF) | Применяет вращение по часовой стрелке к этой Matrix вокруг точки, указанной в параметре point, и путем предшествования вращения. |
| [RotateAt](../../aspose.drawing.drawing2d/matrix/rotateat/#rotateat_1)(float, PointF, MatrixOrder) | Применяет вращение по часовой стрелке вокруг указанной точки к этой Matrix в указанном порядке. |
| [Scale](../../aspose.drawing.drawing2d/matrix/scale/#scale)(float, float) | Применяет указанный вектор масштабирования к этой Matrix, предшествуя вектору масштабирования. |
| [Scale](../../aspose.drawing.drawing2d/matrix/scale/#scale_1)(float, float, MatrixOrder) | Применяет указанный вектор масштабирования (scaleX и scaleY) к этой Matrix, используя указанный порядок. |
| [Shear](../../aspose.drawing.drawing2d/matrix/shear/#shear)(float, float) | Применяет указанный вектор сдвига к этой Matrix, предшествуя трансформации сдвига. |
| [Shear](../../aspose.drawing.drawing2d/matrix/shear/#shear_1)(float, float, MatrixOrder) | Применяет указанный вектор сдвига к этой Matrix в указанном порядке. |
| [TransformPoints](../../aspose.drawing.drawing2d/matrix/transformpoints/#transformpoints)(PointF[]) | Применяет геометрическое преобразование, представленное этой Matrix, к указанному массиву точек. |
| [TransformPoints](../../aspose.drawing.drawing2d/matrix/transformpoints/#transformpoints_1)(Point[]) | Применяет геометрическое преобразование, представленное этой Matrix, к указанному массиву точек. |
| [TransformVectors](../../aspose.drawing.drawing2d/matrix/transformvectors/)(PointF[]) | Умножает каждый вектор в массиве на матрицу. Элементы переноса этой матрицы (третья строка) игнорируются. |
| [Translate](../../aspose.drawing.drawing2d/matrix/translate/#translate)(float, float) | Применяет указанный вектор переноса (offsetX и offsetY) к этой Matrix, предшествуя вектору переноса. |
| [Translate](../../aspose.drawing.drawing2d/matrix/translate/#translate_1)(float, float, MatrixOrder) | Применяет указанный вектор переноса к этой Matrix в указанном порядке. |

### См. также

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


