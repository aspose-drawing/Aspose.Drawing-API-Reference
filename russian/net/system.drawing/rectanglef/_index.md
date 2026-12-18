---
title: "Структура RectangleF"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Структура System.Drawing.RectangleF. Сохраняет набор из четырёх чисел с плавающей точкой, представляющих положение и размер прямоугольника. Для более продвинутых функций области используйте объект Region."
type: docs
weight: 1010
url: /ru/net/system.drawing/rectanglef/
---
## RectangleF structure

Сохраняет набор из четырёх чисел с плавающей точкой, представляющих положение и размер прямоугольника. Для более продвинутых функций регионов используйте объект Region.

```csharp
public struct RectangleF : IEquatable<RectangleF>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [RectangleF](rectanglef/#constructor_1)(PointF, SizeF) | Инициализирует новый экземпляр структуры RectangleF с указанным положением и размером. |
| [RectangleF](rectanglef/#constructor)(float, float, float, float) | Инициализирует новый экземпляр структуры RectangleF с указанным положением и размером. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Bottom](../../system.drawing/rectanglef/bottom/) { get; } | Возвращает координату y, которая является суммой Y и Height этой структуры RectangleF. |
| [Height](../../system.drawing/rectanglef/height/) { get; set; } | Получает или задаёт высоту этой структуры RectangleF. |
| [IsEmpty](../../system.drawing/rectanglef/isempty/) { get; } | Возвращает значение, указывающее, имеет ли свойство Width или Height этой структуры RectangleF значение ноль. |
| [Left](../../system.drawing/rectanglef/left/) { get; } | Возвращает координату x левой границы этой структуры RectangleF. |
| [Location](../../system.drawing/rectanglef/location/) { get; set; } | Получает или задаёт координаты верхнего левого угла этой структуры RectangleF. |
| [Right](../../system.drawing/rectanglef/right/) { get; } | Возвращает координату x, которая является суммой X и Width этой структуры RectangleF. |
| [Size](../../system.drawing/rectanglef/size/) { get; set; } | Получает или задаёт размер этой RectangleF. |
| [Top](../../system.drawing/rectanglef/top/) { get; } | Возвращает координату y верхней границы этой структуры RectangleF. |
| [Width](../../system.drawing/rectanglef/width/) { get; set; } | Получает или задаёт ширину этой структуры RectangleF. |
| [X](../../system.drawing/rectanglef/x/) { get; set; } | Получает или задаёт координату x верхнего левого угла этой структуры RectangleF. |
| [Y](../../system.drawing/rectanglef/y/) { get; set; } | Получает или задаёт координату x верхнего левого угла этой структуры RectangleF. |

## Методы

| Имя | Описание |
| --- | --- |
| static [FromLTRB](../../system.drawing/rectanglef/fromltrb/)(float, float, float, float) | Создаёт структуру RectangleF с верхним левым и нижним правым углом в указанных позициях. |
| static [Inflate](../../system.drawing/rectanglef/inflate/)(RectangleF, float, float) | Создаёт и возвращает увеличенную копию указанной структуры RectangleF. Копия увеличивается на заданную величину. Исходный прямоугольник остаётся неизменным. |
| static [Intersect](../../system.drawing/rectanglef/intersect/)(RectangleF, RectangleF) | Возвращает структуру RectangleF, представляющую пересечение двух прямоугольников. Если пересечения нет, возвращается пустой RectangleF. |
| static [Union](../../system.drawing/rectanglef/union/)(RectangleF, RectangleF) | Создаёт наименьший возможный третий прямоугольник, который может содержать оба прямоугольника, образующих объединение. |
| [Contains](../../system.drawing/rectanglef/contains/#contains_1)(PointF) | Определяет, содержится ли указанная точка внутри этой структуры RectangleF. |
| [Contains](../../system.drawing/rectanglef/contains/#contains_2)(RectangleF) | Определяет, полностью ли прямоугольная область, представленная *rect*, содержится внутри этой структуры RectangleF. |
| [Contains](../../system.drawing/rectanglef/contains/#contains)(float, float) | Определяет, содержится ли указанная точка внутри этой структуры RectangleF. |
| override [Equals](../../system.drawing/rectanglef/equals/#equals_1)(object) | Определяет, равен ли указанный объект этому экземпляру. |
| [Equals](../../system.drawing/rectanglef/equals/#equals)(RectangleF) | Проверяет, имеет ли другая структура `RectangleF` то же расположение и размер, что и эта структура `RectangleF`. |
| override [GetHashCode](../../system.drawing/rectanglef/gethashcode/)() | Возвращает хеш‑код для этого экземпляра. |
| [Inflate](../../system.drawing/rectanglef/inflate/#inflate_1)(SizeF) | Увеличивает этот RectangleF на указанную величину. |
| [Inflate](../../system.drawing/rectanglef/inflate/#inflate)(float, float) | Увеличивает эту структуру RectangleF на указанную величину. |
| [Intersect](../../system.drawing/rectanglef/intersect/)(RectangleF) | Заменяет эту структуру RectangleF пересечением её самой с указанной структурой RectangleF. |
| [IntersectsWith](../../system.drawing/rectanglef/intersectswith/)(RectangleF) | Определяет, пересекается ли этот прямоугольник с *rect*. |
| [Offset](../../system.drawing/rectanglef/offset/#offset_1)(PointF) | Корректирует расположение этого прямоугольника на указанную величину. |
| [Offset](../../system.drawing/rectanglef/offset/#offset)(float, float) | Корректирует расположение этого прямоугольника на указанную величину. |
| override [ToString](../../system.drawing/rectanglef/tostring/)() | Преобразует атрибуты этого [`Rectangle`](../rectangle/) в читаемую человеку строку. |
| [operator ==](../../system.drawing/rectanglef/op_equality/) | Проверяет, имеют ли две структуры RectangleF одинаковое расположение и размер. |
| [implicit operator](../../system.drawing/rectanglef/op_implicit/) | Преобразует указанную структуру Rectangle в структуру RectangleF. |
| [operator !=](../../system.drawing/rectanglef/op_inequality/) | Проверяет, различаются ли две структуры RectangleF по расположению или размеру. |

## Поля

| Имя | Описание |
| --- | --- |
| static readonly [Empty](../../system.drawing/rectanglef/empty/) | Представляет экземпляр класса RectangleF с неинициализированными членами. |

### См. также

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


