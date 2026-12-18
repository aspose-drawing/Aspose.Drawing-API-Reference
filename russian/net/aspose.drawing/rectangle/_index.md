---
title: "Структура Rectangle"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Структура Aspose.Drawing.Rectangle. Хранит набор из четырёх целых чисел, представляющих положение и размер прямоугольника."
type: docs
weight: 1000
url: /ru/net/aspose.drawing/rectangle/
---
## Rectangle structure

Сохраняет набор из четырёх целых чисел, представляющих положение и размер прямоугольника.

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Rectangle](rectangle/#constructor)(Point, Size) | Инициализирует новый экземпляр структуры `Rectangle` с указанным положением и размером. |
| [Rectangle](rectangle/#constructor_1)(int, int, int, int) | Инициализирует новый экземпляр структуры Rectangle с указанным положением и размером. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Bottom](../../aspose.drawing/rectangle/bottom/) { get; } | Получает координату y, являющуюся суммой значений свойств Y и Height этой структуры Rectangle. |
| [Height](../../aspose.drawing/rectangle/height/) { get; set; } | Получает или задает высоту этой структуры Rectangle. |
| [IsEmpty](../../aspose.drawing/rectangle/isempty/) { get; } | Возвращает значение, указывающее, имеют ли все числовые свойства этого `Rectangle` нулевые значения. |
| [Left](../../aspose.drawing/rectangle/left/) { get; } | Получает координату x левой грани этой структуры Rectangle. |
| [Location](../../aspose.drawing/rectangle/location/) { get; set; } | Получает или задает координаты верхнего левого угла этой структуры Rectangle. |
| [Right](../../aspose.drawing/rectangle/right/) { get; } | Получает координату x, являющуюся суммой значений свойств X и Width этой структуры Rectangle. |
| [Size](../../aspose.drawing/rectangle/size/) { get; set; } | Получает или задает размер этого Rectangle. |
| [Top](../../aspose.drawing/rectangle/top/) { get; } | Получает координату y верхнего края этой структуры Rectangle. |
| [Width](../../aspose.drawing/rectangle/width/) { get; set; } | Получает или задает ширину этой структуры Rectangle. |
| [X](../../aspose.drawing/rectangle/x/) { get; set; } | Получает или задает координату x верхнего левого угла этой структуры Rectangle. |
| [Y](../../aspose.drawing/rectangle/y/) { get; set; } | Получает или задает координату y верхнего левого угла этой структуры Rectangle. |

## Методы

| Имя | Описание |
| --- | --- |
| static [Ceiling](../../aspose.drawing/rectangle/ceiling/)(RectangleF) | Преобразует указанную структуру RectangleF в структуру Rectangle, округляя значения RectangleF до следующего большего целого числа. |
| static [FromLTRB](../../aspose.drawing/rectangle/fromltrb/)(int, int, int, int) | Создает структуру Rectangle с указанными позициями краев. |
| static [Inflate](../../aspose.drawing/rectangle/inflate/)(Rectangle, int, int) | Создает `Rectangle`, увеличенный на указанную величину. |
| static [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle, Rectangle) | Возвращает третью структуру Rectangle, представляющую пересечение двух других структур Rectangle. Если пересечения нет, возвращается пустой Rectangle. |
| static [Round](../../aspose.drawing/rectangle/round/)(RectangleF) | Преобразует указанный RectangleF в Rectangle, округляя значения RectangleF до ближайшего целого числа. |
| static [Truncate](../../aspose.drawing/rectangle/truncate/)(RectangleF) | Преобразует указанный RectangleF в Rectangle, отбрасывая дробную часть значений RectangleF. |
| static [Union](../../aspose.drawing/rectangle/union/)(Rectangle, Rectangle) | Получает структуру Rectangle, содержащую объединение двух структур Rectangle. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains)(Point) | Определяет, содержится ли указанная точка внутри этой структуры Rectangle. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_1)(Rectangle) | Определяет, полностью ли прямоугольная область, представленная *rect*, содержится в прямоугольной области, представленной этим `Rectangle`. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_2)(int, int) | Определяет, содержится ли указанная точка внутри этой структуры Rectangle. |
| override [Equals](../../aspose.drawing/rectangle/equals/#equals_1)(object) | Проверяет, является ли obj структурой Rectangle с тем же расположением и размером, что и эта структура Rectangle. |
| [Equals](../../aspose.drawing/rectangle/equals/#equals)(Rectangle) | Проверяет, имеет ли другая структура `Rectangle` то же расположение и размер, что и эта структура `Rectangle`. |
| override [GetHashCode](../../aspose.drawing/rectangle/gethashcode/)() | Возвращает хеш‑код этой структуры Rectangle. Для получения информации об использовании хеш‑кодов см. GetHashCode. |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate)(Size) | Увеличивает этот Rectangle на указанную величину. |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate_1)(int, int) | Увеличивает этот Rectangle на указанную величину. |
| [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle) | Заменяет этот Rectangle пересечением его с указанным Rectangle. |
| [IntersectsWith](../../aspose.drawing/rectangle/intersectswith/)(Rectangle) | Определяет, пересекается ли этот прямоугольник с *rect*. |
| [Offset](../../aspose.drawing/rectangle/offset/#offset)(Point) | Корректирует расположение этого прямоугольника на указанную величину. |
| [Offset](../../aspose.drawing/rectangle/offset/#offset_1)(int, int) | Корректирует расположение этого прямоугольника на указанную величину. |
| override [ToString](../../aspose.drawing/rectangle/tostring/)() | Преобразует атрибуты этого `Rectangle` в читаемую человеком строку. |
| [operator ==](../../aspose.drawing/rectangle/op_equality/) | Проверяет, имеют ли две структуры Rectangle одинаковое расположение и размер. |
| [operator !=](../../aspose.drawing/rectangle/op_inequality/) | Проверяет, отличаются ли две структуры Rectangle по расположению или размеру. |

## Поля

| Имя | Описание |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectangle/empty/) | Представляет структуру Rectangle с неинициализированными свойствами. |

### См. также

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


