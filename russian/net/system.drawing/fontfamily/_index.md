---
title: "Класс FontFamily"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс System.Drawing.FontFamily. Определяет группу шрифтов, имеющих схожий базовый дизайн и определённые вариации стилей. Этот класс нельзя наследовать."
type: docs
weight: 500
url: /ru/net/system.drawing/fontfamily/
---
## FontFamily class

Определяет группу шрифтов, имеющих схожий базовый дизайн и определённые вариации в стилях. Этот класс не может быть унаследован.

```csharp
public sealed class FontFamily : IDisposable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [FontFamily](fontfamily/#constructor)(string) | Создаёт новый экземпляр класса `FontFamily` с указанным именем. |
| [FontFamily](fontfamily/#constructor_1)(string, FontCollection) | Создаёт новый экземпляр класса `FontFamily`. |

## Свойства

| Имя | Описание |
| --- | --- |
| static [GenericMonospace](../../system.drawing/fontfamily/genericmonospace/) { get; } | Возвращает общий моноширинный FontFamily. |
| static [GenericSansSerif](../../system.drawing/fontfamily/genericsansserif/) { get; } | Возвращает общий объект FontFamily без засечек. |
| static [GenericSerif](../../system.drawing/fontfamily/genericserif/) { get; } | Возвращает общий serif FontFamily. |
| [Name](../../system.drawing/fontfamily/name/) { get; } | Возвращает имя этого FontFamily. |
| static [Families](../../system.drawing/fontfamily/families/) { get; } | Возвращает массив, содержащий все объекты FontFamily, связанные с текущим графическим контекстом. |

## Методы

| Имя | Описание |
| --- | --- |
| [Dispose](../../system.drawing/fontfamily/dispose/)() | Освобождает все ресурсы, используемые этим FontFamily. |
| override [Equals](../../system.drawing/fontfamily/equals/)(object) | Указывает, является ли указанный объект FontFamily и идентичен ли он этому FontFamily. |
| [GetCellAscent](../../system.drawing/fontfamily/getcellascent/)(FontStyle) | Возвращает подъем ячейки в единицах дизайна для FontFamily указанного стиля. |
| [GetCellDescent](../../system.drawing/fontfamily/getcelldescent/)(FontStyle) | Возвращает спуск ячейки в единицах дизайна для FontFamily указанного стиля. |
| [GetEmHeight](../../system.drawing/fontfamily/getemheight/)(FontStyle) | Возвращает высоту в единицах дизайна шрифта квадрата EM для указанного стиля. |
| override [GetHashCode](../../system.drawing/fontfamily/gethashcode/)() | Возвращает хеш-код для этого FontFamily. |
| [GetLineSpacing](../../system.drawing/fontfamily/getlinespacing/)(FontStyle) | Возвращает межстрочный интервал в единицах дизайна для FontFamily указанного стиля. Межстрочный интервал — это вертикальное расстояние между базовыми линиями двух последовательных строк текста. |
| [GetName](../../system.drawing/fontfamily/getname/)(int) | Возвращает имя этого FontFamily на указанном языке. |
| [IsStyleAvailable](../../system.drawing/fontfamily/isstyleavailable/)(FontStyle) | Указывает, доступно ли указанное перечисление FontStyle. |

### См. также

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


