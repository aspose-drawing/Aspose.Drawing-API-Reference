---
title: "Структура RectangleF"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Структура Aspose.Drawing.RectangleF. Содержит набор из четырёх чисел с плавающей запятой, представляющих положение и размер прямоугольника. Для более продвинутых функций работы с регионами используйте объект Region."
type: docs
weight: 1010
url: /ru/net/aspose.drawing/rectanglef/
---
## RectangleF structure

Сохраняет набор из четырёх чисел с плавающей точкой, представляющих положение и размер прямоугольника. Для более продвинутых функций регионов используйте объект Region.

```csharp
public struct RectangleF : IEquatable<RectangleF>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [RectangleF](rectanglef/#constructor)(PointF, SizeF) | Инициализирует новый экземпляр структуры RectangleF с указанным положением и размером. |
| [RectangleF](rectanglef/#constructor_1)(float, float, float, float) | Инициализирует новый экземпляр структуры RectangleF с указанным положением и размером. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Bottom](../../aspose.drawing/rectanglef/bottom/) { get; } | Возвращает координату y, которая является суммой Y и Height этой структуры RectangleF. |
| [Height](../../aspose.drawing/rectanglef/height/) { get; set; } | Получает или задаёт высоту этой структуры RectangleF. |
| [IsEmpty](../../aspose.drawing/rectanglef/isempty/) { get; } | Возвращает значение, указывающее, имеет ли свойство Width или Height этой структуры RectangleF значение ноль. |
| [Left](../../aspose.drawing/rectanglef/left/) { get; } | Возвращает координату x левой границы этой структуры RectangleF. |
| [Location](../../aspose.drawing/rectanglef/location/) { get; set; } | Получает или задаёт координаты верхнего левого угла этой структуры RectangleF. |
| [Right](../../aspose.drawing/rectanglef/right/) { get; } | Возвращает координату x, которая является суммой X и Width этой структуры RectangleF. |
| [Size](../../aspose.drawing/rectanglef/size/) { get; set; } | Получает или задаёт размер этой RectangleF. |
| [Top](../../aspose.drawing/rectanglef/top/) { get; } | Возвращает координату y верхней границы этой структуры RectangleF. |
| [Width](../../aspose.drawing/rectanglef/width/) { get; set; } | Получает или задаёт ширину этой структуры RectangleF. |
| [X](../../aspose.drawing/rectanglef/x/) { get; set; } | Получает или задаёт координату x верхнего левого угла этой структуры RectangleF. |
| [Y](../../aspose.drawing/rectanglef/y/) { get; set; } | Получает или задаёт координату x верхнего левого угла этой структуры RectangleF. |

## Методы

| Имя | Описание |
| --- | --- |
| static [FromLTRB](../../aspose.drawing/rectanglef/fromltrb/)(float, float, float, float) | Создаёт структуру RectangleF с верхним левым и нижним правым углом в указанных позициях. |
| static [Inflate](../../aspose.drawing/rectanglef/inflate/)(RectangleF, float, float) | Создаёт и возвращает увеличенную копию указанной структуры RectangleF. Копия увеличивается на заданную величину. Исходный прямоугольник остаётся неизменным. |
| static [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF, RectangleF) | Возвращает структуру RectangleF, представляющую пересечение двух прямоугольников. Если пересечения нет, возвращается пустой RectangleF. |
| static [Union](../../aspose.drawing/rectanglef/union/)(RectangleF, RectangleF) | Создаёт наименьший возможный третий прямоугольник, который может содержать оба прямоугольника, образующих объединение. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains)(PointF) | Определяет, содержится ли указанная точка внутри этой структуры RectangleF. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_1)(RectangleF) | Определяет, полностью ли прямоугольная область, представленная *rect*, содержится внутри этой структуры RectangleF. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_2)(float, float) | Определяет, содержится ли указанная точка внутри этой структуры RectangleF. |
| override [Equals](../../aspose.drawing/rectanglef/equals/#equals_1)(object) | Определяет, равен ли указанный объект этому экземпляру. |
| [Equals](../../aspose.drawing/rectanglef/equals/#equals)(RectangleF) | Проверяет, имеет ли другая структура `RectangleF` то же расположение и размер, что и эта структура `RectangleF`. |
| override [GetHashCode](../../aspose.drawing/rectanglef/gethashcode/)() | Возвращает хеш‑код для этого экземпляра. |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate)(SizeF) | Увеличивает этот RectangleF на указанную величину. |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate_1)(float, float) | Увеличивает эту структуру RectangleF на указанную величину. |
| [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF) | Заменяет эту структуру RectangleF пересечением её самой с указанной структурой RectangleF. |
| [IntersectsWith](../../aspose.drawing/rectanglef/intersectswith/)(RectangleF) | Определяет, пересекается ли этот прямоугольник с *rect*. |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset)(PointF) | Корректирует расположение этого прямоугольника на указанную величину. |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset_1)(float, float) | Корректирует расположение этого прямоугольника на указанную величину. |
| override [ToString](../../aspose.drawing/rectanglef/tostring/)() | Преобразует атрибуты этого [`Rectangle`](../rectangle/) в читаемую человеку строку. |
| [operator ==](../../aspose.drawing/rectanglef/op_equality/) | Проверяет, имеют ли две структуры RectangleF одинаковое расположение и размер. |
| [implicit operator](../../aspose.drawing/rectanglef/op_implicit/) | Преобразует указанную структуру Rectangle в структуру RectangleF. |
| [operator !=](../../aspose.drawing/rectanglef/op_inequality/) | Проверяет, различаются ли две структуры RectangleF по расположению или размеру. |

## Поля

| Имя | Описание |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectanglef/empty/) | Представляет экземпляр класса RectangleF с неинициализированными членами. |

### См. также

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


