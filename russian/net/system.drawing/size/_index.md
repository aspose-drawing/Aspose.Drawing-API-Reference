---
title: "Структура Size"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Структура System.Drawing.Size. Хранит упорядоченную пару целых чисел, обычно ширину и высоту прямоугольника."
type: docs
weight: 1040
url: /ru/net/system.drawing/size/
---
## Size structure

Сохраняет упорядоченную пару целых чисел, обычно ширину и высоту прямоугольника.

```csharp
public struct Size : IEquatable<Size>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Size](size/#constructor_1)(Point) | Инициализирует новый экземпляр структуры `Size` из указанного Point. |
| [Size](size/#constructor)(int, int) | Инициализирует новый экземпляр структуры `Size` из указанных размеров. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Height](../../system.drawing/size/height/) { get; set; } | Получает или задает вертикальную компоненту этого Size. |
| [IsEmpty](../../system.drawing/size/isempty/) { get; } | Получает значение, указывающее, имеет ли этот Size ширину и высоту, равные 0. |
| [Width](../../system.drawing/size/width/) { get; set; } | Получает или задает горизонтальную компоненту этого Size. |

## Методы

| Имя | Описание |
| --- | --- |
| static [Add](../../system.drawing/size/add/)(Size, Size) | Добавляет ширину и высоту одной структуры Size к ширине и высоте другой структуры Size. |
| static [Ceiling](../../system.drawing/size/ceiling/)(SizeF) | Преобразует указанную структуру SizeF в структуру Size, округляя значения структуры Size до ближайшего большего целого. |
| static [Round](../../system.drawing/size/round/)(SizeF) | Преобразует указанную структуру SizeF в структуру Size, округляя значения структуры SizeF до ближайшего целого. |
| static [Subtract](../../system.drawing/size/subtract/)(Size, Size) | Вычитает ширину и высоту одной структуры Size из ширины и высоты другой структуры Size. |
| static [Truncate](../../system.drawing/size/truncate/)(SizeF) | Преобразует указанную структуру SizeF в структуру Size, отбрасывая дробную часть значений структуры SizeF до ближайшего меньшего целого. |
| override [Equals](../../system.drawing/size/equals/#equals_1)(object) | Проверяет, является ли указанный объект Size с теми же размерами, что и этот Size. |
| [Equals](../../system.drawing/size/equals/#equals)(Size) | Проверяет, имеет ли другая структура `Size` тот же размер, что и эта структура `Size`. |
| override [GetHashCode](../../system.drawing/size/gethashcode/)() | Возвращает хеш-код для этой структуры Size. |
| override [ToString](../../system.drawing/size/tostring/)() | Преобразует атрибуты этого `Size` в читаемую человеком строку. |
| [operator +](../../system.drawing/size/op_addition/) | Добавляет ширину и высоту одной структуры Size к ширине и высоте другой структуры Size. |
| [operator /](../../system.drawing/size/op_division/#op_division) | Делит `Size` на Int32, получая `Size`. (2 оператора) |
| [operator ==](../../system.drawing/size/op_equality/) | Проверяет, равны ли две структуры Size. |
| [explicit operator](../../system.drawing/size/op_explicit/) | Преобразует указанный Size в Point. |
| [implicit operator](../../system.drawing/size/op_implicit/) | Преобразует указанный Size в SizeF. |
| [operator !=](../../system.drawing/size/op_inequality/) | Проверяет, различаются ли две структуры Size. |
| [operator *](../../system.drawing/size/op_multiply/#op_multiply) | Умножает `Size` на Int32, получая `Size`. (4 оператора) |
| [operator -](../../system.drawing/size/op_subtraction/) | Вычитает ширину и высоту одной структуры Size из ширины и высоты другой структуры Size. |

## Поля

| Имя | Описание |
| --- | --- |
| static readonly [Empty](../../system.drawing/size/empty/) | Получает структуру Size, у которой значения Height и Width равны 0. |

### См. также

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


