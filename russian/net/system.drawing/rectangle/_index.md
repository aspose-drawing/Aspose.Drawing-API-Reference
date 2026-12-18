---
title: "Структура Rectangle"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Структура System.Drawing.Rectangle. Сохраняет набор из четырёх целых чисел, представляющих положение и размер прямоугольника"
type: docs
weight: 1000
url: /ru/net/system.drawing/rectangle/
---
## Rectangle structure

Сохраняет набор из четырёх целых чисел, представляющих положение и размер прямоугольника.

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Rectangle](rectangle/#constructor_1)(Point, Size) | Инициализирует новый экземпляр структуры `Rectangle` с указанным положением и размером. |
| [Rectangle](rectangle/#constructor)(int, int, int, int) | Инициализирует новый экземпляр структуры Rectangle с указанным положением и размером. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Bottom](../../system.drawing/rectangle/bottom/) { get; } | Получает координату y, являющуюся суммой значений свойств Y и Height этой структуры Rectangle. |
| [Height](../../system.drawing/rectangle/height/) { get; set; } | Получает или задает высоту этой структуры Rectangle. |
| [IsEmpty](../../system.drawing/rectangle/isempty/) { get; } | Возвращает значение, указывающее, имеют ли все числовые свойства этого `Rectangle` нулевые значения. |
| [Left](../../system.drawing/rectangle/left/) { get; } | Получает координату x левой грани этой структуры Rectangle. |
| [Location](../../system.drawing/rectangle/location/) { get; set; } | Получает или задает координаты верхнего левого угла этой структуры Rectangle. |
| [Right](../../system.drawing/rectangle/right/) { get; } | Получает координату x, являющуюся суммой значений свойств X и Width этой структуры Rectangle. |
| [Size](../../system.drawing/rectangle/size/) { get; set; } | Получает или задает размер этого Rectangle. |
| [Top](../../system.drawing/rectangle/top/) { get; } | Получает координату y верхнего края этой структуры Rectangle. |
| [Width](../../system.drawing/rectangle/width/) { get; set; } | Получает или задает ширину этой структуры Rectangle. |
| [X](../../system.drawing/rectangle/x/) { get; set; } | Получает или задает координату x верхнего левого угла этой структуры Rectangle. |
| [Y](../../system.drawing/rectangle/y/) { get; set; } | Получает или задает координату y верхнего левого угла этой структуры Rectangle. |

## Методы

| Имя | Описание |
| --- | --- |
| static [Ceiling](../../system.drawing/rectangle/ceiling/)(RectangleF) | Преобразует указанную структуру RectangleF в структуру Rectangle, округляя значения RectangleF до следующего большего целого числа. |
| static [FromLTRB](../../system.drawing/rectangle/fromltrb/)(int, int, int, int) | Создает структуру Rectangle с указанными позициями краев. |
| static [Inflate](../../system.drawing/rectangle/inflate/)(Rectangle, int, int) | Создает `Rectangle`, увеличенный на указанную величину. |
| static [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle, Rectangle) | Возвращает третью структуру Rectangle, представляющую пересечение двух других структур Rectangle. Если пересечения нет, возвращается пустой Rectangle. |
| static [Round](../../system.drawing/rectangle/round/)(RectangleF) | Преобразует указанный RectangleF в Rectangle, округляя значения RectangleF до ближайшего целого числа. |
| static [Truncate](../../system.drawing/rectangle/truncate/)(RectangleF) | Преобразует указанный RectangleF в Rectangle, отбрасывая дробную часть значений RectangleF. |
| static [Union](../../system.drawing/rectangle/union/)(Rectangle, Rectangle) | Получает структуру Rectangle, содержащую объединение двух структур Rectangle. |
| [Contains](../../system.drawing/rectangle/contains/#contains_1)(Point) | Определяет, содержится ли указанная точка внутри этой структуры Rectangle. |
| [Contains](../../system.drawing/rectangle/contains/#contains_2)(Rectangle) | Определяет, полностью ли прямоугольная область, представленная *rect*, содержится в прямоугольной области, представленной этим `Rectangle`. |
| [Contains](../../system.drawing/rectangle/contains/#contains)(int, int) | Определяет, содержится ли указанная точка внутри этой структуры Rectangle. |
| override [Equals](../../system.drawing/rectangle/equals/#equals_1)(object) | Проверяет, является ли obj структурой Rectangle с тем же расположением и размером, что и эта структура Rectangle. |
| [Equals](../../system.drawing/rectangle/equals/#equals)(Rectangle) | Проверяет, имеет ли другая структура `Rectangle` то же расположение и размер, что и эта структура `Rectangle`. |
| override [GetHashCode](../../system.drawing/rectangle/gethashcode/)() | Возвращает хеш‑код этой структуры Rectangle. Для получения информации об использовании хеш‑кодов см. GetHashCode. |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate_1)(Size) | Увеличивает этот Rectangle на указанную величину. |
| [Inflate](../../system.drawing/rectangle/inflate/#inflate)(int, int) | Увеличивает этот Rectangle на указанную величину. |
| [Intersect](../../system.drawing/rectangle/intersect/)(Rectangle) | Заменяет этот Rectangle пересечением его с указанным Rectangle. |
| [IntersectsWith](../../system.drawing/rectangle/intersectswith/)(Rectangle) | Определяет, пересекается ли этот прямоугольник с *rect*. |
| [Offset](../../system.drawing/rectangle/offset/#offset_1)(Point) | Корректирует расположение этого прямоугольника на указанную величину. |
| [Offset](../../system.drawing/rectangle/offset/#offset)(int, int) | Корректирует расположение этого прямоугольника на указанную величину. |
| override [ToString](../../system.drawing/rectangle/tostring/)() | Преобразует атрибуты этого `Rectangle` в читаемую человеком строку. |
| [operator ==](../../system.drawing/rectangle/op_equality/) | Проверяет, имеют ли две структуры Rectangle одинаковое расположение и размер. |
| [operator !=](../../system.drawing/rectangle/op_inequality/) | Проверяет, отличаются ли две структуры Rectangle по расположению или размеру. |

## Поля

| Имя | Описание |
| --- | --- |
| static readonly [Empty](../../system.drawing/rectangle/empty/) | Представляет структуру Rectangle с неинициализированными свойствами. |

### См. также

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


