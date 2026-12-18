---
title: "Класс Pen"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс System.Drawing.Pen. Определяет объект, используемый для рисования линий и кривых."
type: docs
weight: 880
url: /ru/net/system.drawing/pen/
---
## Pen class

Определяет объект, используемый для рисования линий и кривых.

```csharp
public class Pen : IDisposable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Pen](pen/#constructor)(Brush) | Инициализирует новый экземпляр класса `Pen` с указанной кистью. |
| [Pen](pen/#constructor_2)(Color) | Инициализирует новый экземпляр класса `Pen` с указанным цветом. |
| [Pen](pen/#constructor_1)(Brush, float) | Инициализирует новый экземпляр класса Pen с указанной кистью и шириной. |
| [Pen](pen/#constructor_3)(Color, float) | Инициализирует новый экземпляр класса Pen с указанными свойствами Color и Width. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Alignment](../../system.drawing/pen/alignment/) { get; set; } | Получает или задает выравнивание для этой Pen. |
| [Brush](../../system.drawing/pen/brush/) { get; set; } | Получает или задает кисть, определяющую атрибуты этой ручки. |
| [Color](../../system.drawing/pen/color/) { get; set; } | Получает или задает цвет этой ручки. |
| [CompoundArray](../../system.drawing/pen/compoundarray/) { get; set; } | Получает или задает массив значений, определяющих составную ручку. Составная ручка рисует составную линию, состоящую из параллельных линий и промежутков. |
| [CustomEndCap](../../system.drawing/pen/customendcap/) { get; set; } | Получает или задает пользовательскую заглушку, используемую в конце линий, нарисованных этой ручкой. |
| [CustomStartCap](../../system.drawing/pen/customstartcap/) { get; set; } | Получает или задает пользовательскую заглушку, используемую в начале линий, нарисованных этой ручкой. |
| [DashCap](../../system.drawing/pen/dashcap/) { get; set; } | Получает или задает стиль заглушки, используемый в конце штрихов, составляющих пунктирные линии, нарисованные этой ручкой. |
| [DashOffset](../../system.drawing/pen/dashoffset/) { get; set; } | Получает или задает расстояние от начала линии до начала шаблона штрихов. |
| [DashPattern](../../system.drawing/pen/dashpattern/) { get; set; } | Получает или задает массив пользовательских штрихов и пробелов. |
| [DashStyle](../../system.drawing/pen/dashstyle/) { get; set; } | Получает или задает стиль, используемый для пунктирных линий, нарисованных этой ручкой. |
| [EndCap](../../system.drawing/pen/endcap/) { get; set; } | Получает или задает стиль заглушки, используемый в конце линий, нарисованных этой ручкой. |
| [LineJoin](../../system.drawing/pen/linejoin/) { get; set; } | Получает или задает стиль соединения для концов двух последовательных линий, нарисованных этой ручкой. |
| [MiterLimit](../../system.drawing/pen/miterlimit/) { get; set; } | Получает или задает предел толщины соединения на скошенном угле. |
| [PenType](../../system.drawing/pen/pentype/) { get; } | Получает стиль линий, нарисованных этой ручкой. |
| [StartCap](../../system.drawing/pen/startcap/) { get; set; } | Получает или задает стиль заглушки, используемый в начале линий, нарисованных этой ручкой. |
| [Transform](../../system.drawing/pen/transform/) { get; set; } | Получает или задает копию геометрического преобразования для этой ручки. |
| [Width](../../system.drawing/pen/width/) { get; set; } | Получает или задает ширину этой ручки в единицах объекта Graphics, используемого для рисования. |

## Методы

| Имя | Описание |
| --- | --- |
| [Clone](../../system.drawing/pen/clone/)() | Создает точную копию этой ручки. |
| [Dispose](../../system.drawing/pen/dispose/)() | Освобождает все ресурсы, используемые этой ручкой. |
| [MultiplyTransform](../../system.drawing/pen/multiplytransform/#multiplytransform)(Matrix) | Умножает матрицу преобразования этой ручки на указанную матрицу. |
| [MultiplyTransform](../../system.drawing/pen/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Умножает матрицу преобразования этой ручки на указанную матрицу в указанном порядке. |
| [ResetTransform](../../system.drawing/pen/resettransform/)() | Сбрасывает матрицу геометрического преобразования этой ручки к единичной. |
| [RotateTransform](../../system.drawing/pen/rotatetransform/#rotatetransform)(float) | Поворачивает локальное геометрическое преобразование на указанный угол. Этот метод добавляет вращение в начало преобразования. |
| [RotateTransform](../../system.drawing/pen/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Поворачивает локальное геометрическое преобразование на указанный угол в указанном порядке. |
| [ScaleTransform](../../system.drawing/pen/scaletransform/#scaletransform)(float, float) | Масштабирует локальное геометрическое преобразование на указанные коэффициенты. Этот метод добавляет матрицу масштабирования в начало преобразования. |
| [ScaleTransform](../../system.drawing/pen/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Масштабирует локальное геометрическое преобразование на указанные коэффициенты в указанном порядке. |
| [SetLineCap](../../system.drawing/pen/setlinecap/)(LineCap, LineCap, DashCap) | Устанавливает значения, определяющие стиль окончания, используемый для завершения линий, рисуемых этим `Pen`. |
| [TranslateTransform](../../system.drawing/pen/translatetransform/#translatetransform)(float, float) | Перемещает локальное геометрическое преобразование на указанные размеры. Этот метод добавляет перемещение в начало преобразования. |
| [TranslateTransform](../../system.drawing/pen/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Перемещает локальное геометрическое преобразование на указанные размеры в указанном порядке. |

### См. также

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


