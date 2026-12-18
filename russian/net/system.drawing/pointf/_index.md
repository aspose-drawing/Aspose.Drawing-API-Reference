---
title: "Структура PointF"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Структура System.Drawing.PointF. Представляет упорядоченную пару чисел с плавающей запятой x и y, определяющих точку в двумерной плоскости"
type: docs
weight: 910
url: /ru/net/system.drawing/pointf/
---
## PointF structure

Представляет упорядоченную пару координат x и y с плавающей точкой, определяющих точку в двумерной плоскости.

```csharp
public struct PointF : IEquatable<PointF>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [PointF](pointf/)(float, float) | Инициализирует новый экземпляр структуры PointF с указанными координатами. |

## Свойства

| Имя | Описание |
| --- | --- |
| [IsEmpty](../../system.drawing/pointf/isempty/) { get; } | Возвращает значение, указывающее, пустой ли этот PointF. |
| [X](../../system.drawing/pointf/x/) { get; set; } | Получает или задает координату x этого PointF. |
| [Y](../../system.drawing/pointf/y/) { get; set; } | Получает или задает координату y этого PointF. |

## Методы

| Имя | Описание |
| --- | --- |
| static [Add](../../system.drawing/pointf/add/#add)(PointF, Size) | Перемещает заданный PointF на указанный SizeF. |
| static [Add](../../system.drawing/pointf/add/#add_1)(PointF, SizeF) | Перемещает заданный PointF на указанный SizeF. |
| static [Subtract](../../system.drawing/pointf/subtract/#subtract)(PointF, Size) | Перемещает `PointF` на отрицательное значение заданного [`Size`](../size/) . |
| static [Subtract](../../system.drawing/pointf/subtract/#subtract_1)(PointF, SizeF) | Перемещает `PointF` на отрицательное значение заданного [`Size`](../size/) . |
| override [Equals](../../system.drawing/pointf/equals/#equals_1)(object) | Указывает, содержит ли этот PointF те же координаты, что и указанный объект. |
| [Equals](../../system.drawing/pointf/equals/#equals)(PointF) | Проверяет, имеет ли другая структура `PointF` то же расположение, что и эта структура `PointF`. |
| override [GetHashCode](../../system.drawing/pointf/gethashcode/)() | Возвращает хеш‑код для этого экземпляра. |
| override [ToString](../../system.drawing/pointf/tostring/)() | Преобразует атрибуты этого `PointF` в читаемую человеком строку. |
| [operator +](../../system.drawing/pointf/op_addition/#op_addition) | Перемещает `PointF` на заданный [`Size`](../size/) . (2 оператора) |
| [operator ==](../../system.drawing/pointf/op_equality/) | Сравнивает две структуры PointF. Результат указывает, равны ли значения свойств X и Y у обеих структур PointF. |
| [operator !=](../../system.drawing/pointf/op_inequality/) | Определяет, не равны ли координаты указанных точек. |
| [operator -](../../system.drawing/pointf/op_subtraction/#op_subtraction) | Перемещает `PointF` на отрицательное значение заданного [`Size`](../size/) . (2 оператора) |

## Поля

| Имя | Описание |
| --- | --- |
| static readonly [Empty](../../system.drawing/pointf/empty/) | Представляет новый экземпляр класса PointF с неинициализированными данными членов. |

### См. также

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


