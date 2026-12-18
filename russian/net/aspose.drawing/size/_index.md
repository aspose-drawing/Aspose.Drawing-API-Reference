---
title: "Структура Size"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Структура Aspose.Drawing.Size. Хранит упорядоченную пару целых чисел, обычно ширину и высоту прямоугольника."
type: docs
weight: 1040
url: /ru/net/aspose.drawing/size/
---
## Size structure

Сохраняет упорядоченную пару целых чисел, обычно ширину и высоту прямоугольника.

```csharp
public struct Size : IEquatable<Size>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Size](size/#constructor)(Point) | Инициализирует новый экземпляр структуры `Size` из указанного Point. |
| [Size](size/#constructor_1)(int, int) | Инициализирует новый экземпляр структуры `Size` из указанных размеров. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Height](../../aspose.drawing/size/height/) { get; set; } | Получает или задает вертикальную компоненту этого Size. |
| [IsEmpty](../../aspose.drawing/size/isempty/) { get; } | Получает значение, указывающее, имеет ли этот Size ширину и высоту, равные 0. |
| [Width](../../aspose.drawing/size/width/) { get; set; } | Получает или задает горизонтальную компоненту этого Size. |

## Методы

| Имя | Описание |
| --- | --- |
| static [Add](../../aspose.drawing/size/add/)(Size, Size) | Добавляет ширину и высоту одной структуры Size к ширине и высоте другой структуры Size. |
| static [Ceiling](../../aspose.drawing/size/ceiling/)(SizeF) | Преобразует указанную структуру SizeF в структуру Size, округляя значения структуры Size до ближайшего большего целого. |
| static [Round](../../aspose.drawing/size/round/)(SizeF) | Преобразует указанную структуру SizeF в структуру Size, округляя значения структуры SizeF до ближайшего целого. |
| static [Subtract](../../aspose.drawing/size/subtract/)(Size, Size) | Вычитает ширину и высоту одной структуры Size из ширины и высоты другой структуры Size. |
| static [Truncate](../../aspose.drawing/size/truncate/)(SizeF) | Преобразует указанную структуру SizeF в структуру Size, отбрасывая дробную часть значений структуры SizeF до ближайшего меньшего целого. |
| override [Equals](../../aspose.drawing/size/equals/#equals_1)(object) | Проверяет, является ли указанный объект Size с теми же размерами, что и этот Size. |
| [Equals](../../aspose.drawing/size/equals/#equals)(Size) | Проверяет, имеет ли другая структура `Size` тот же размер, что и эта структура `Size`. |
| override [GetHashCode](../../aspose.drawing/size/gethashcode/)() | Возвращает хеш-код для этой структуры Size. |
| override [ToString](../../aspose.drawing/size/tostring/)() | Преобразует атрибуты этого `Size` в читаемую человеком строку. |
| [operator +](../../aspose.drawing/size/op_addition/) | Добавляет ширину и высоту одной структуры Size к ширине и высоте другой структуры Size. |
| [operator /](../../aspose.drawing/size/op_division/#op_division) | Делит `Size` на Int32, получая `Size`. (2 оператора) |
| [operator ==](../../aspose.drawing/size/op_equality/) | Проверяет, равны ли две структуры Size. |
| [explicit operator](../../aspose.drawing/size/op_explicit/) | Преобразует указанный Size в Point. |
| [implicit operator](../../aspose.drawing/size/op_implicit/) | Преобразует указанный Size в SizeF. |
| [operator !=](../../aspose.drawing/size/op_inequality/) | Проверяет, различаются ли две структуры Size. |
| [operator *](../../aspose.drawing/size/op_multiply/#op_multiply_1) | Умножает `Size` на Int32, получая `Size`. (4 оператора) |
| [operator -](../../aspose.drawing/size/op_subtraction/) | Вычитает ширину и высоту одной структуры Size из ширины и высоты другой структуры Size. |

## Поля

| Имя | Описание |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/size/empty/) | Получает структуру Size, у которой значения Height и Width равны 0. |

### См. также

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


