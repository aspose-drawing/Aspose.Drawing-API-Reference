---
title: "Структура Point"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Структура System.Drawing.Point. Представляет упорядоченную пару целочисленных координат x и y, определяющую точку на двумерной плоскости."
type: docs
weight: 900
url: /ru/net/system.drawing/point/
---
## Point structure

Представляет упорядоченную пару целочисленных координат x и y, определяющих точку в двумерной плоскости.

```csharp
public struct Point : IEquatable<Point>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Point](point/#constructor)(int) | Инициализирует новый экземпляр структуры `Point`, используя координаты, заданные целочисленным значением. |
| [Point](point/#constructor_2)(Size) | Инициализирует новый экземпляр структуры `Point` из [`Size`](../size/) . |
| [Point](point/#constructor_1)(int, int) | Инициализирует новый экземпляр структуры `Point` с указанными координатами. |

## Свойства

| Имя | Описание |
| --- | --- |
| [IsEmpty](../../system.drawing/point/isempty/) { get; } | Возвращает значение, указывающее, является ли эта точка пустой. |
| [X](../../system.drawing/point/x/) { get; set; } | Получает или задает координату x этой точки. |
| [Y](../../system.drawing/point/y/) { get; set; } | Получает или задает координату y этой точки. |

## Методы

| Имя | Описание |
| --- | --- |
| static [Add](../../system.drawing/point/add/)(Point, Size) | Добавляет указанный объект Size к указанной точке. |
| static [Ceiling](../../system.drawing/point/ceiling/)(PointF) | Преобразует [`PointF`](../pointf/) в `Point`, выполняя операцию округления вверх для всех координат. |
| static [Round](../../system.drawing/point/round/)(PointF) | Преобразует указанный объект PointF в объект Point, округляя значения Point до ближайшего целого. |
| static [Subtract](../../system.drawing/point/subtract/)(Point, Size) | Смещает `Point` на отрицательное значение заданного [`Size`](../size/) . |
| static [Truncate](../../system.drawing/point/truncate/)(PointF) | Преобразует PointF в Point, выполняя операцию усечения для всех координат. |
| override [Equals](../../system.drawing/point/equals/#equals_1)(object) | Указывает, содержит ли эта точка те же координаты, что и указанный объект. |
| [Equals](../../system.drawing/point/equals/#equals)(Point) | Проверяет, имеет ли другая структура `Point` то же расположение, что и эта структура `Point`. |
| override [GetHashCode](../../system.drawing/point/gethashcode/)() | Возвращает хеш-код для этой точки. |
| [Offset](../../system.drawing/point/offset/#offset_1)(Point) | Смещает эту точку на указанную точку. |
| [Offset](../../system.drawing/point/offset/#offset)(int, int) | Смещает эту точку на указанное значение. |
| override [ToString](../../system.drawing/point/tostring/)() | Преобразует атрибуты этой `Point` в читаемую человеком строку. |
| [operator +](../../system.drawing/point/op_addition/) | Смещает `Point` на заданный [`Size`](../size/) . |
| [operator ==](../../system.drawing/point/op_equality/) | Сравнивает два объекта Point. Результат указывает, равны ли значения свойств X и Y у обоих объектов Point. |
| [explicit operator](../../system.drawing/point/op_explicit/) | Создаёт [`Size`](../size/) с координатами указанного `Point`. |
| [implicit operator](../../system.drawing/point/op_implicit/) | Преобразует указанную структуру Point в структуру PointF. |
| [operator !=](../../system.drawing/point/op_inequality/) | Сравнивает два объекта Point. Результат указывает, различаются ли значения свойств X или Y у двух объектов Point. |
| [operator -](../../system.drawing/point/op_subtraction/) | Смещает `Point` на отрицательное значение заданного [`Size`](../size/) . |

## Поля

| Имя | Описание |
| --- | --- |
| static readonly [Empty](../../system.drawing/point/empty/) | Представляет точку, у которой значения X и Y установлены в ноль. |

### См. также

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


