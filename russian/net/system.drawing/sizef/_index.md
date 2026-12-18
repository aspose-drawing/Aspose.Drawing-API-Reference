---
title: "Структура SizeF"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Структура System.Drawing.SizeF. Хранит упорядоченную пару чисел с плавающей запятой, обычно ширину и высоту прямоугольника."
type: docs
weight: 1050
url: /ru/net/system.drawing/sizef/
---
## SizeF structure

Сохраняет упорядоченную пару чисел с плавающей точкой, обычно ширину и высоту прямоугольника.

```csharp
public struct SizeF : IEquatable<SizeF>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [SizeF](sizef/#constructor_1)(PointF) | Инициализирует новый экземпляр структуры `SizeF`. |
| [SizeF](sizef/#constructor_2)(SizeF) | Инициализирует новый экземпляр структуры `SizeF`. |
| [SizeF](sizef/#constructor)(float, float) | Инициализирует новый экземпляр структуры SizeF из указанных размеров. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Height](../../system.drawing/sizef/height/) { get; set; } | Получает или задаёт вертикальный компонент этой структуры SizeF. |
| [IsEmpty](../../system.drawing/sizef/isempty/) { get; } | Возвращает значение, указывающее, имеет ли эта структура SizeF нулевую ширину и высоту. |
| [Width](../../system.drawing/sizef/width/) { get; set; } | Получает или задаёт горизонтальный компонент этой структуры SizeF. |

## Методы

| Имя | Описание |
| --- | --- |
| static [Add](../../system.drawing/sizef/add/)(SizeF, SizeF) | Добавляет ширину и высоту одной структуры SizeF к ширине и высоте другой структуры SizeF. |
| static [Subtract](../../system.drawing/sizef/subtract/)(SizeF, SizeF) | Вычитает ширину и высоту одной структуры SizeF из ширины и высоты другой структуры SizeF. |
| override [Equals](../../system.drawing/sizef/equals/#equals_1)(object) | Проверяет, является ли указанный объект структурой SizeF с теми же размерами, что и эта структура SizeF. |
| [Equals](../../system.drawing/sizef/equals/#equals)(SizeF) | Проверяет, имеет ли другая структура `SizeF` тот же размер, что и эта структура `SizeF`. |
| override [GetHashCode](../../system.drawing/sizef/gethashcode/)() | Возвращает хеш‑код для этой структуры SizeF. |
| [ToPointF](../../system.drawing/sizef/topointf/)() | Преобразует структуру SizeF в структуру PointF. |
| [ToSize](../../system.drawing/sizef/tosize/)() | Преобразует структуру SizeF в структуру Size. |
| override [ToString](../../system.drawing/sizef/tostring/)() | Преобразует атрибуты этой `SizeF` в читаемую человеком строку. |
| [operator +](../../system.drawing/sizef/op_addition/) | Добавляет ширину и высоту одной структуры SizeF к ширине и высоте другой структуры SizeF. |
| [operator /](../../system.drawing/sizef/op_division/) | Делит `SizeF` на значение типа Single, получая `SizeF`. |
| [operator ==](../../system.drawing/sizef/op_equality/) | Проверяет, равны ли две структуры SizeF. |
| [explicit operator](../../system.drawing/sizef/op_explicit/) | Преобразует указанный `SizeF` в [`PointF`](../pointf/). |
| [operator !=](../../system.drawing/sizef/op_inequality/) | Проверяет, различаются ли две структуры SizeF. |
| [operator *](../../system.drawing/sizef/op_multiply/#op_multiply) | Умножает `SizeF` на значение типа Single, получая `SizeF`. (2 оператора) |
| [operator -](../../system.drawing/sizef/op_subtraction/) | Вычитает ширину и высоту одной структуры SizeF из ширины и высоты другой структуры SizeF. |

## Поля

| Имя | Описание |
| --- | --- |
| static readonly [Empty](../../system.drawing/sizef/empty/) | Возвращает структуру SizeF, у которой значения Height и Width равны 0. |

### См. также

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


