---
title: "Класс CustomLineCap"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс System.Drawing.Drawing2D.CustomLineCap. Инкапсулирует пользовательскую определяемую заглушку линии."
type: docs
weight: 200
url: /ru/net/system.drawing.drawing2d/customlinecap/
---
## CustomLineCap class

Инкапсулирует пользовательскую определённую концовку линии.

```csharp
public class CustomLineCap : ICloneable, IDisposable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [CustomLineCap](customlinecap/#constructor)(GraphicsPath, GraphicsPath) | Инициализирует новый экземпляр класса `CustomLineCap` с указанными контурами и заливкой. |
| [CustomLineCap](customlinecap/#constructor_1)(GraphicsPath, GraphicsPath, LineCap) | Инициализирует новый экземпляр класса `CustomLineCap` из указанного существующего перечисления LineCap с указанными контуром и заливкой. |
| [CustomLineCap](customlinecap/#constructor_2)(GraphicsPath, GraphicsPath, LineCap, float) | Инициализирует новый экземпляр класса `CustomLineCap` из указанного существующего перечисления LineCap с указанными контуром, заливкой и отступом. |

## Свойства

| Имя | Описание |
| --- | --- |
| [BaseCap](../../system.drawing.drawing2d/customlinecap/basecap/) { get; set; } | Получает или задает перечисление LineCap, на основе которого построен этот CustomLineCap. |
| [BaseInset](../../system.drawing.drawing2d/customlinecap/baseinset/) { get; set; } | Получает или задает расстояние между заглушкой и линией. |
| [StrokeJoin](../../system.drawing.drawing2d/customlinecap/strokejoin/) { get; set; } | Получает или задает перечисление LineJoin, определяющее, как соединяются линии, составляющие объект CustomLineCap. |
| [WidthScale](../../system.drawing.drawing2d/customlinecap/widthscale/) { get; set; } | Получает или задает величину масштабирования объекта CustomLineCap Class относительно ширины объекта Pen. |

## Методы

| Имя | Описание |
| --- | --- |
| [Clone](../../system.drawing.drawing2d/customlinecap/clone/)() | Создаёт точную копию этого CustomLineCap. |
| [Dispose](../../system.drawing.drawing2d/customlinecap/dispose/)() | Освобождает все ресурсы, используемые объектом CustomLineCap. |
| [GetStrokeCaps](../../system.drawing.drawing2d/customlinecap/getstrokecaps/)(out LineCap, out LineCap) | Получает заглушки, используемые для начала и завершения линий, составляющих эту пользовательскую заглушку. |
| [SetStrokeCaps](../../system.drawing.drawing2d/customlinecap/setstrokecaps/)(LineCap, LineCap) | Задаёт заглушки, используемые для начала и завершения линий, составляющих эту пользовательскую заглушку. |

### См. также

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


