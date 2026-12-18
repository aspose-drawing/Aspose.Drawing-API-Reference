---
title: "Структура Point"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Aspose.Drawing.Point struct. Представляет упорядоченную пару целых координат x и y, определяющих точку в двумерной плоскости"
type: docs
weight: 900
url: /ru/net/aspose.drawing/point/
---
## Point structure

Представляет упорядоченную пару целочисленных координат x и y, определяющих точку в двумерной плоскости.

```csharp
public struct Point : IEquatable<Point>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Point](point/#constructor_1)(int) | Инициализирует новый экземпляр структуры `Point`, используя координаты, заданные целочисленным значением. |
| [Point](point/#constructor)(Size) | Инициализирует новый экземпляр структуры `Point` из [`Size`](../size/) . |
| [Point](point/#constructor_2)(int, int) | Инициализирует новый экземпляр структуры `Point` с указанными координатами. |

## Свойства

| Имя | Описание |
| --- | --- |
| [IsEmpty](../../aspose.drawing/point/isempty/) { get; } | Возвращает значение, указывающее, является ли эта точка пустой. |
| [X](../../aspose.drawing/point/x/) { get; set; } | Получает или задает координату x этой точки. |
| [Y](../../aspose.drawing/point/y/) { get; set; } | Получает или задает координату y этой точки. |

## Методы

| Имя | Описание |
| --- | --- |
| static [Add](../../aspose.drawing/point/add/)(Point, Size) | Добавляет указанный объект Size к указанной точке. |
| static [Ceiling](../../aspose.drawing/point/ceiling/)(PointF) | Преобразует [`PointF`](../pointf/) в `Point`, выполняя операцию округления вверх для всех координат. |
| static [Round](../../aspose.drawing/point/round/)(PointF) | Преобразует указанный объект PointF в объект Point, округляя значения Point до ближайшего целого. |
| static [Subtract](../../aspose.drawing/point/subtract/)(Point, Size) | Смещает `Point` на отрицательное значение заданного [`Size`](../size/) . |
| static [Truncate](../../aspose.drawing/point/truncate/)(PointF) | Преобразует PointF в Point, выполняя операцию усечения для всех координат. |
| override [Equals](../../aspose.drawing/point/equals/#equals_1)(object) | Указывает, содержит ли эта точка те же координаты, что и указанный объект. |
| [Equals](../../aspose.drawing/point/equals/#equals)(Point) | Проверяет, имеет ли другая структура `Point` то же расположение, что и эта структура `Point`. |
| override [GetHashCode](../../aspose.drawing/point/gethashcode/)() | Возвращает хеш-код для этой точки. |
| [Offset](../../aspose.drawing/point/offset/#offset)(Point) | Смещает эту точку на указанную точку. |
| [Offset](../../aspose.drawing/point/offset/#offset_1)(int, int) | Смещает эту точку на указанное значение. |
| override [ToString](../../aspose.drawing/point/tostring/)() | Преобразует атрибуты этой `Point` в читаемую человеком строку. |
| [operator +](../../aspose.drawing/point/op_addition/) | Смещает `Point` на заданный [`Size`](../size/) . |
| [operator ==](../../aspose.drawing/point/op_equality/) | Сравнивает два объекта Point. Результат указывает, равны ли значения свойств X и Y у обоих объектов Point. |
| [explicit operator](../../aspose.drawing/point/op_explicit/) | Создаёт [`Size`](../size/) с координатами указанного `Point`. |
| [implicit operator](../../aspose.drawing/point/op_implicit/) | Преобразует указанную структуру Point в структуру PointF. |
| [operator !=](../../aspose.drawing/point/op_inequality/) | Сравнивает два объекта Point. Результат указывает, различаются ли значения свойств X или Y у двух объектов Point. |
| [operator -](../../aspose.drawing/point/op_subtraction/) | Смещает `Point` на отрицательное значение заданного [`Size`](../size/) . |

## Поля

| Имя | Описание |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/point/empty/) | Представляет точку, у которой значения X и Y установлены в ноль. |

### См. также

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


