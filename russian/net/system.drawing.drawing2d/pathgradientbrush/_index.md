---
title: "Класс PathGradientBrush"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс System.Drawing.Drawing2D.PathGradientBrush. Инкапсулирует объект Brush, который заполняет внутреннюю часть объекта GraphicsPath градиентом. Этот класс нельзя наследовать"
type: docs
weight: 390
url: /ru/net/system.drawing.drawing2d/pathgradientbrush/
---
## PathGradientBrush class

Инкапсулирует объект Brush, заполняющий внутреннюю часть объекта GraphicsPath градиентом. Этот класс не может быть наследован.

```csharp
public sealed class PathGradientBrush : Brush
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [PathGradientBrush](pathgradientbrush/#constructor)(GraphicsPath) | Инициализирует новый экземпляр класса `PathGradientBrush` с указанным путем. |
| [PathGradientBrush](pathgradientbrush/#constructor_1)(PointF[]) | Инициализирует новый экземпляр класса `PathGradientBrush` с указанными точками. |
| [PathGradientBrush](pathgradientbrush/#constructor_3)(Point[]) | Инициализирует новый экземпляр класса `PathGradientBrush` с указанными точками. |
| [PathGradientBrush](pathgradientbrush/#constructor_2)(PointF[], WrapMode) | Инициализирует новый экземпляр класса `PathGradientBrush` с указанными точками и режимом обтекания. |
| [PathGradientBrush](pathgradientbrush/#constructor_4)(Point[], WrapMode) | Инициализирует новый экземпляр класса `PathGradientBrush` с указанными точками и режимом обтекания. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Blend](../../system.drawing.drawing2d/pathgradientbrush/blend/) { get; set; } | Получает или задает объект Blend, который указывает позиции и коэффициенты, определяющие пользовательское затухание градиента. |
| [CenterColor](../../system.drawing.drawing2d/pathgradientbrush/centercolor/) { get; set; } | Получает или задает цвет в центре градиента пути. |
| [CenterPoint](../../system.drawing.drawing2d/pathgradientbrush/centerpoint/) { get; set; } | Получает или задает центральную точку градиента пути. |
| [FocusScales](../../system.drawing.drawing2d/pathgradientbrush/focusscales/) { get; set; } | Получает или задает точку фокуса для ослабления градиента. |
| [InterpolationColors](../../system.drawing.drawing2d/pathgradientbrush/interpolationcolors/) { get; set; } | Получает или задает объект ColorBlend, определяющий многокрасочный линейный градиент. |
| [Rectangle](../../system.drawing.drawing2d/pathgradientbrush/rectangle/) { get; } | Получает ограничивающий прямоугольник для этого PathGradientBrush. |
| [SurroundColors](../../system.drawing.drawing2d/pathgradientbrush/surroundcolors/) { get; set; } | Получает или задает массив цветов, соответствующих точкам в пути, который заполняет этот PathGradientBrush. |
| [Transform](../../system.drawing.drawing2d/pathgradientbrush/transform/) { get; set; } | Получает или задает копию Matrix, определяющую локальное геометрическое преобразование для этого PathGradientBrush. |
| [WrapMode](../../system.drawing.drawing2d/pathgradientbrush/wrapmode/) { get; set; } | Получает или задает WrapMode, указывающий режим обтекания для этого PathGradientBrush. |

## Методы

| Имя | Описание |
| --- | --- |
| override [Clone](../../system.drawing.drawing2d/pathgradientbrush/clone/)() | Создает точную копию этого PathGradientBrush. |
| [Dispose](../../system.drawing/brush/dispose/)() | Освобождает все ресурсы, используемые этим объектом Brush. |
| [MultiplyTransform](../../system.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform)(Matrix) | Обновляет матрицу преобразования кисти произведением её матрицы преобразования, умноженной на другую матрицу. |
| [MultiplyTransform](../../system.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Обновляет матрицу преобразования кисти произведением её матрицы преобразования, умноженной на другую матрицу. |
| [ResetTransform](../../system.drawing.drawing2d/pathgradientbrush/resettransform/)() | Сбрасывает свойство Transform к единичному. |
| [RotateTransform](../../system.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform)(float) | Вращает локальное геометрическое преобразование на указанную величину. Этот метод предварительно добавляет вращение к преобразованию. |
| [RotateTransform](../../system.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Вращает локальное геометрическое преобразование на указанную величину в указанном порядке. |
| [ScaleTransform](../../system.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform)(float, float) | Масштабирует локальное геометрическое преобразование на указанные величины. Этот метод предварительно добавляет матрицу масштабирования к преобразованию. |
| [ScaleTransform](../../system.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Масштабирует локальное геометрическое преобразование на указанные величины в указанном порядке. |
| [SetBlendTriangularShape](../../system.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | Создает градиент с центральным цветом и линейным ослаблением к одному окружающему цвету. |
| [SetBlendTriangularShape](../../system.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | Создает градиент с центральным цветом и линейным ослаблением к каждому окружающему цвету. |
| [SetSigmaBellShape](../../system.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape)(float) | Создает градиентную кисть, меняющую цвет, начиная от центра пути и распространяясь к границе пути. Переход от одного цвета к другому основан на колоколообразной кривой. |
| [SetSigmaBellShape](../../system.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | Создает градиентную кисть, меняющую цвет, начиная от центра пути и распространяясь к границе пути. Переход от одного цвета к другому основан на колоколообразной кривой. |
| [TranslateTransform](../../system.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform)(float, float) | Применяет указанное смещение к локальному геометрическому преобразованию. Этот метод добавляет смещение в начало преобразования. |
| [TranslateTransform](../../system.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Применяет указанное смещение к локальному геометрическому преобразованию в указанном порядке. |

### См. также

* class [Brush](../../system.drawing/brush/)
* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


