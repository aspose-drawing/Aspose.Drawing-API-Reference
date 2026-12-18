---
title: "Класс TextureBrush"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс Aspose.Drawing.TextureBrush. Каждое свойство класса TextureBrush является объектом Brush, который использует изображение для заполнения внутренней части фигуры. Этот класс не может быть наследован."
type: docs
weight: 1210
url: /ru/net/aspose.drawing/texturebrush/
---
## TextureBrush class

Каждое свойство класса TextureBrush представляет объект Brush, который использует изображение для заполнения внутренней части фигуры. Этот класс не может быть наследован.

```csharp
public sealed class TextureBrush : Brush
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [TextureBrush](texturebrush/#constructor)(Image) | Инициализирует новый экземпляр класса `TextureBrush`, использующий указанное изображение. |
| [TextureBrush](texturebrush/#constructor_3)(Image, RectangleF) | Инициализирует новый экземпляр класса `TextureBrush`, использующий указанное изображение и ограничивающий прямоугольник. |
| [TextureBrush](texturebrush/#constructor_1)(Image, WrapMode) | Инициализирует новый экземпляр класса `TextureBrush`, использующий указанное изображение и режим обтекания. |
| [TextureBrush](texturebrush/#constructor_4)(Image, RectangleF, ImageAttributes) | Инициализирует новый экземпляр класса `TextureBrush`, использующий указанное изображение, ограничивающий прямоугольник и атрибуты изображения. |
| [TextureBrush](texturebrush/#constructor_2)(Image, WrapMode, RectangleF) | Инициализирует новый экземпляр класса `TextureBrush`, который использует указанное изображение, режим обтекания и ограничивающий прямоугольник. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Image](../../aspose.drawing/texturebrush/image/) { get; } | Получает объект Image, связанный с этим объектом TextureBrush. |
| [Transform](../../aspose.drawing/texturebrush/transform/) { get; set; } | Получает или задает копию объекта Matrix, определяющего локальное геометрическое преобразование изображения, связанного с этим объектом TextureBrush. |
| [WrapMode](../../aspose.drawing/texturebrush/wrapmode/) { get; set; } | Получает или задает перечисление WrapMode, указывающее режим обтекания для этого объекта TextureBrush. |

## Методы

| Имя | Описание |
| --- | --- |
| override [Clone](../../aspose.drawing/texturebrush/clone/)() | Создаёт точную копию этого объекта TextureBrush. |
| [Dispose](../../aspose.drawing/brush/dispose/)() | Освобождает все ресурсы, используемые этим объектом Brush. |
| [MultiplyTransform](../../aspose.drawing/texturebrush/multiplytransform/#multiplytransform)(Matrix) | Умножает объект Matrix, представляющий локальное геометрическое преобразование этого объекта TextureBrush, на указанный объект Matrix, предварительно добавляя указанный объект Matrix. |
| [MultiplyTransform](../../aspose.drawing/texturebrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | Умножает объект Matrix, представляющий локальное геометрическое преобразование этого объекта TextureBrush, на указанный объект Matrix в указанном порядке. |
| [ResetTransform](../../aspose.drawing/texturebrush/resettransform/)() | Сбрасывает свойство Transform этого объекта TextureBrush к единичному преобразованию. |
| [RotateTransform](../../aspose.drawing/texturebrush/rotatetransform/#rotatetransform)(float) | Вращает локальное геометрическое преобразование этого объекта TextureBrush на указанную величину. Этот метод предварительно добавляет вращение к преобразованию. |
| [RotateTransform](../../aspose.drawing/texturebrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | Вращает локальное геометрическое преобразование этого объекта TextureBrush на указанную величину в указанном порядке. |
| [ScaleTransform](../../aspose.drawing/texturebrush/scaletransform/#scaletransform)(float, float) | Масштабирует локальное геометрическое преобразование этого объекта TextureBrush на указанные величины. Этот метод предварительно добавляет матрицу масштабирования к преобразованию. |
| [ScaleTransform](../../aspose.drawing/texturebrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | Масштабирует локальное геометрическое преобразование этого объекта TextureBrush на указанные величины в указанном порядке. |
| [TranslateTransform](../../aspose.drawing/texturebrush/translatetransform/#translatetransform)(float, float) | Смещает локальное геометрическое преобразование этого объекта TextureBrush на указанные размеры. Этот метод предварительно добавляет трансляцию к преобразованию. |
| [TranslateTransform](../../aspose.drawing/texturebrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | Смещает локальное геометрическое преобразование этого объекта TextureBrush на указанные размеры в указанном порядке. |

### См. также

* class [Brush](../brush/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


