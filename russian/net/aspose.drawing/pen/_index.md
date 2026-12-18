---
title: "Класс Pen"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Aspose.Drawing.Pen class. Определяет объект, используемый для рисования линий и кривых"
type: docs
weight: 880
url: /ru/net/aspose.drawing/pen/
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
| [Alignment](../../aspose.drawing/pen/alignment/) { get; set; } | Получает или задает выравнивание для этой Pen. |
| [Brush](../../aspose.drawing/pen/brush/) { get; set; } | Получает или задает кисть, определяющую атрибуты этой ручки. |
| [Color](../../aspose.drawing/pen/color/) { get; set; } | Получает или задает цвет этой ручки. |
| [CompoundArray](../../aspose.drawing/pen/compoundarray/) { get; set; } | Получает или задает массив значений, определяющих составную ручку. Составная ручка рисует составную линию, состоящую из параллельных линий и промежутков. |
| [CustomEndCap](../../aspose.drawing/pen/customendcap/) { get; set; } | Получает или задает пользовательскую заглушку, используемую в конце линий, нарисованных этой ручкой. |
| [CustomStartCap](../../aspose.drawing/pen/customstartcap/) { get; set; } | Получает или задает пользовательскую заглушку, используемую в начале линий, нарисованных этой ручкой. |
| [DashCap](../../aspose.drawing/pen/dashcap/) { get; set; } | Получает или задает стиль заглушки, используемый в конце штрихов, составляющих пунктирные линии, нарисованные этой ручкой. |
| [DashOffset](../../aspose.drawing/pen/dashoffset/) { get; set; } | Получает или задает расстояние от начала линии до начала шаблона штрихов. |
| [DashPattern](../../aspose.drawing/pen/dashpattern/) { get; set; } | Получает или задает массив пользовательских штрихов и пробелов. |
| [DashStyle](../../aspose.drawing/pen/dashstyle/) { get; set; } | Получает или задает стиль, используемый для пунктирных линий, нарисованных этой ручкой. |
| [EndCap](../../aspose.drawing/pen/endcap/) { get; set; } | Получает или задает стиль заглушки, используемый в конце линий, нарисованных этой ручкой. |
| [LineJoin](../../aspose.drawing/pen/linejoin/) { get; set; } | Получает или задает стиль соединения для концов двух последовательных линий, нарисованных этой ручкой. |
| [MiterLimit](../../aspose.drawing/pen/miterlimit/) { get; set; } | Получает или задает предел толщины соединения на скошенном угле. |
| [PenType](../../aspose.drawing/pen/pentype/) { get; } | Получает стиль линий, нарисованных этой ручкой. |
| [StartCap](../../aspose.drawing/pen/startcap/) { get; set; } | Получает или задает стиль заглушки, используемый в начале линий, нарисованных этой ручкой. |
| [Transform](../../aspose.drawing/pen/transform/) { get; set; } | Получает или задает копию геометрического преобразования для этой ручки. |
| [Width](../../aspose.drawing/pen/width/) { get; set; } | Получает или задает ширину этой ручки в единицах объекта Graphics, используемого для рисования. |

## Методы

| Имя | Описание |
| --- | --- |
| [Clone](../../aspose.drawing/pen/clone/)() | Создает точную копию этой ручки. |
| [Dispose](../../aspose.drawing/pen/dispose/)() | Освобождает все ресурсы, используемые этой ручкой. |
| [MultiplyTransform](../../aspose.drawing/pen/multiplytransform/#multiplytransform)(Matrix) | Умножает матрицу преобразования этой ручки на указанную матрицу. |
| [MultiplyTransform](../../aspose.drawing/pen/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Умножает матрицу преобразования этой ручки на указанную матрицу в указанном порядке. |
| [ResetTransform](../../aspose.drawing/pen/resettransform/)() | Сбрасывает матрицу геометрического преобразования этой ручки к единичной. |
| [RotateTransform](../../aspose.drawing/pen/rotatetransform/#rotatetransform)(float) | Поворачивает локальное геометрическое преобразование на указанный угол. Этот метод добавляет вращение в начало преобразования. |
| [RotateTransform](../../aspose.drawing/pen/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Поворачивает локальное геометрическое преобразование на указанный угол в указанном порядке. |
| [ScaleTransform](../../aspose.drawing/pen/scaletransform/#scaletransform)(float, float) | Масштабирует локальное геометрическое преобразование на указанные коэффициенты. Этот метод добавляет матрицу масштабирования в начало преобразования. |
| [ScaleTransform](../../aspose.drawing/pen/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Масштабирует локальное геометрическое преобразование на указанные коэффициенты в указанном порядке. |
| [SetLineCap](../../aspose.drawing/pen/setlinecap/)(LineCap, LineCap, DashCap) | Устанавливает значения, определяющие стиль окончания, используемый для завершения линий, рисуемых этим `Pen`. |
| [TranslateTransform](../../aspose.drawing/pen/translatetransform/#translatetransform)(float, float) | Перемещает локальное геометрическое преобразование на указанные размеры. Этот метод добавляет перемещение в начало преобразования. |
| [TranslateTransform](../../aspose.drawing/pen/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Перемещает локальное геометрическое преобразование на указанные размеры в указанном порядке. |

### См. также

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


