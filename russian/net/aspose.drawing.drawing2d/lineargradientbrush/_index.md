---
title: "Класс LinearGradientBrush"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс Aspose.Drawing.Drawing2D.LinearGradientBrush. Инкапсулирует кисть с линейным градиентом. Этот класс не может быть наследован"
type: docs
weight: 310
url: /ru/net/aspose.drawing.drawing2d/lineargradientbrush/
---
## LinearGradientBrush class

Инкапсулирует кисть с линейным градиентом. Этот класс не может быть наследован.

```csharp
public sealed class LinearGradientBrush : Brush
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [LinearGradientBrush](lineargradientbrush/#constructor)(Point, Point, Color, Color) | Инициализирует новый экземпляр класса `LinearGradientBrush` с указанными точками и цветами. |
| [LinearGradientBrush](lineargradientbrush/#constructor_1)(PointF, PointF, Color, Color) | Инициализирует новый экземпляр класса `LinearGradientBrush` с указанными точками и цветами. |
| [LinearGradientBrush](lineargradientbrush/#constructor_3)(Rectangle, Color, Color, float) | Инициализирует новый экземпляр класса `LinearGradientBrush` на основе прямоугольника, начального и конечного цветов и угла ориентации. |
| [LinearGradientBrush](lineargradientbrush/#constructor_2)(Rectangle, Color, Color, LinearGradientMode) | Инициализирует новый экземпляр класса `LinearGradientBrush` на основе прямоугольника, начального и конечного цветов и ориентации. |
| [LinearGradientBrush](lineargradientbrush/#constructor_6)(RectangleF, Color, Color, float) | Инициализирует новый экземпляр класса `LinearGradientBrush` на основе прямоугольника, начального и конечного цветов и угла ориентации. |
| [LinearGradientBrush](lineargradientbrush/#constructor_5)(RectangleF, Color, Color, LinearGradientMode) | Инициализирует новый экземпляр класса `LinearGradientBrush` на основе прямоугольника, начального и конечного цветов и режима ориентации. |
| [LinearGradientBrush](lineargradientbrush/#constructor_4)(Rectangle, Color, Color, float, bool) | Инициализирует новый экземпляр класса `LinearGradientBrush` на основе прямоугольника, начального и конечного цветов и угла ориентации. |
| [LinearGradientBrush](lineargradientbrush/#constructor_7)(RectangleF, Color, Color, float, bool) | Инициализирует новый экземпляр класса `LinearGradientBrush` на основе прямоугольника, начального и конечного цветов и угла ориентации. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Blend](../../aspose.drawing.drawing2d/lineargradientbrush/blend/) { get; set; } | Получает или задает объект Blend, который указывает позиции и коэффициенты, определяющие пользовательское затухание градиента. |
| [GammaCorrection](../../aspose.drawing.drawing2d/lineargradientbrush/gammacorrection/) { get; set; } | Получает или задает значение, указывающее, включена ли гамма‑коррекция для этого LinearGradientBrush. |
| [InterpolationColors](../../aspose.drawing.drawing2d/lineargradientbrush/interpolationcolors/) { get; set; } | Получает или задает объект ColorBlend, определяющий многокрасочный линейный градиент. |
| [LinearColors](../../aspose.drawing.drawing2d/lineargradientbrush/linearcolors/) { get; set; } | Получает или задает начальный и конечный цвета градиента. |
| [Rectangle](../../aspose.drawing.drawing2d/lineargradientbrush/rectangle/) { get; } | Получает прямоугольную область, определяющую начальные и конечные точки градиента. |
| [Transform](../../aspose.drawing.drawing2d/lineargradientbrush/transform/) { get; set; } | Получает или задает копию объекта Matrix, определяющего локальное геометрическое преобразование для этого LinearGradientBrush. |
| [WrapMode](../../aspose.drawing.drawing2d/lineargradientbrush/wrapmode/) { get; set; } | Получает или задает перечисление WrapMode, указывающее режим обтекания для этого LinearGradientBrush. |

## Методы

| Имя | Описание |
| --- | --- |
| override [Clone](../../aspose.drawing.drawing2d/lineargradientbrush/clone/)() | Создаёт точную копию этого LinearGradientBrush. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | Освобождает все ресурсы, используемые этим объектом Brush. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform)(Matrix) | Умножает объект Matrix, представляющий локальное геометрическое преобразование этого LinearGradientBrush, на указанный Matrix, предварительно добавляя указанный Matrix. |
| [MultiplyTransform](../../aspose.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Умножает объект Matrix, представляющий локальное геометрическое преобразование этого LinearGradientBrush, на указанный Matrix в указанном порядке. |
| [ResetTransform](../../aspose.drawing.drawing2d/lineargradientbrush/resettransform/)() | Сбрасывает свойство Transform к единичному. |
| [RotateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform)(float) | Вращает локальное геометрическое преобразование на указанную величину. Этот метод предварительно добавляет вращение к преобразованию. |
| [RotateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Вращает локальное геометрическое преобразование на указанную величину в указанном порядке. |
| [ScaleTransform](../../aspose.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform)(float, float) | Масштабирует локальное геометрическое преобразование на указанные величины. Этот метод предварительно добавляет матрицу масштабирования к преобразованию. |
| [ScaleTransform](../../aspose.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Масштабирует локальное геометрическое преобразование на указанные величины в указанном порядке. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | Создаёт линейный градиент с центральным цветом и линейным переходом к единому цвету на обоих концах. |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | Создаёт линейный градиент с центральным цветом и линейным переходом к единому цвету на обоих концах. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape)(float) | Создаёт градиентный переход, основанный на колоколообразной кривой. |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | Создаёт градиентный переход, основанный на колоколообразной кривой. |
| [TranslateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform)(float, float) | Смещает локальное геометрическое преобразование на указанные размеры. Этот метод добавляет смещение в начало преобразования. |
| [TranslateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Смещает локальное геометрическое преобразование на указанные размеры в указанном порядке. |

### См. также

* class [Brush](../../aspose.drawing/brush/)
* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


