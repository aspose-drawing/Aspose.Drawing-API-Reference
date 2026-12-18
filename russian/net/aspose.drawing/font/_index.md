---
title: "Класс Font"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Aspose.Drawing.Font class. Определяет конкретный формат текста, включая семейство шрифта, размер и атрибуты стиля. Этот класс нельзя наследовать"
type: docs
weight: 470
url: /ru/net/aspose.drawing/font/
---
## Font class

Определяет конкретный формат текста, включая гарнитуру шрифта, размер и атрибуты стиля. Этот класс не может быть унаследован.

```csharp
public sealed class Font : IDisposable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Font](font/#constructor)(Font, FontStyle) | Инициализирует новый экземпляр класса `Font`, используя указанный существующий Font и перечисление FontStyle.. |
| [Font](font/#constructor_1)(FontFamily, float) | Инициализирует новый экземпляр класса `Font`. |
| [Font](font/#constructor_7)(string, float) | Инициализирует новый экземпляр класса `Font`, используя указанный размер. |
| [Font](font/#constructor_2)(FontFamily, float, FontStyle) | Инициализирует новый экземпляр класса `Font`, используя указанный размер и стиль.. |
| [Font](font/#constructor_6)(FontFamily, float, GraphicsUnit) | Инициализирует новый экземпляр класса `Font`, используя указанный размер и единицу измерения. Устанавливает стиль в Regular. |
| [Font](font/#constructor_8)(string, float, FontStyle) | Инициализирует новый экземпляр класса `Font`, используя указанный размер и стиль. |
| [Font](font/#constructor_12)(string, float, GraphicsUnit) | Инициализирует новый экземпляр класса `Font`, используя указанный размер и единицу измерения. Стиль установлен в Regular. |
| [Font](font/#constructor_3)(FontFamily, float, FontStyle, GraphicsUnit) | Инициализирует новый экземпляр класса `Font`, используя указанный размер, стиль и единицу измерения. |
| [Font](font/#constructor_9)(string, float, FontStyle, GraphicsUnit) | Инициализирует новый экземпляр класса `Font`, используя указанный размер, стиль и единицу измерения. |
| [Font](font/#constructor_4)(FontFamily, float, FontStyle, GraphicsUnit, byte) | Инициализирует новый экземпляр класса `Font`, используя указанный размер, стиль, единицу измерения и набор символов.. |
| [Font](font/#constructor_10)(string, float, FontStyle, GraphicsUnit, byte) | Инициализирует новый экземпляр класса `Font`, используя указанный размер, стиль, единицу измерения и набор символов. |
| [Font](font/#constructor_5)(FontFamily, float, FontStyle, GraphicsUnit, byte, bool) | Инициализирует новый экземпляр класса `Font`, используя указанный размер, стиль, единицу измерения и набор символов.. |
| [Font](font/#constructor_11)(string, float, FontStyle, GraphicsUnit, byte, bool) | Инициализирует новый экземпляр класса `Font`, используя указанный размер, стиль, единицу измерения и набор символов. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Bold](../../aspose.drawing/font/bold/) { get; } | Возвращает значение, указывающее, является ли этот Font полужирным. |
| [FontFamily](../../aspose.drawing/font/fontfamily/) { get; } | Возвращает FontFamily, связанный с этим Font. |
| [GdiCharSet](../../aspose.drawing/font/gdicharset/) { get; } | Возвращает байтовое значение, указывающее набор символов GDI, используемый этим Font. |
| [GdiVerticalFont](../../aspose.drawing/font/gdiverticalfont/) { get; } | Возвращает значение, указывающее, получен ли этот Font из вертикального шрифта GDI.. |
| [Height](../../aspose.drawing/font/height/) { get; } | Возвращает межстрочный интервал этого шрифта. |
| [IsSystemFont](../../aspose.drawing/font/issystemfont/) { get; } | Возвращает значение, указывающее, является ли шрифт членом SystemFonts. |
| [Italic](../../aspose.drawing/font/italic/) { get; } | Возвращает значение, указывающее, является ли этот Font курсивным. |
| [Name](../../aspose.drawing/font/name/) { get; } | Возвращает название гарнитуры этого Font. |
| [OriginalFontName](../../aspose.drawing/font/originalfontname/) { get; } | Возвращает имя шрифта, указанного первоначально. |
| [Size](../../aspose.drawing/font/size/) { get; } | Возвращает размер em этого Font, измеренный в единицах, указанных свойством Unit. |
| [SizeInPoints](../../aspose.drawing/font/sizeinpoints/) { get; } | Возвращает размер em в пунктах этого Font. |
| [Strikeout](../../aspose.drawing/font/strikeout/) { get; } | Возвращает значение, указывающее, задаёт ли этот Font горизонтальную линию через шрифт. |
| [Style](../../aspose.drawing/font/style/) { get; } | Получает информацию о стиле для этого шрифта. |
| [SystemFontName](../../aspose.drawing/font/systemfontname/) { get; } | Получает имя системного шрифта, если свойство IsSystemFont возвращает true. |
| [Underline](../../aspose.drawing/font/underline/) { get; } | Получает значение, указывающее, подчеркнут ли этот шрифт. |
| [Unit](../../aspose.drawing/font/unit/) { get; } | Получает единицу измерения для этого шрифта. |

## Методы

| Имя | Описание |
| --- | --- |
| [Clone](../../aspose.drawing/font/clone/)() | Создаёт точную копию этого шрифта. |
| [Dispose](../../aspose.drawing/font/dispose/)() | Освобождает все ресурсы, используемые этим шрифтом. |
| override [Equals](../../aspose.drawing/font/equals/)(object) | Указывает, является ли указанный объект шрифтом и имеет те же значения свойств FontFamily, GdiVerticalFont, GdiCharSet, Style, Size и Unit, что и у этого шрифта. |
| override [GetHashCode](../../aspose.drawing/font/gethashcode/)() | Получает хеш‑код для этого шрифта. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight)() | Возвращает межстрочный интервал в пикселях для этого шрифта. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight_2)(float) | Возвращает высоту в пикселях этого шрифта при отрисовке на устройстве с указанным вертикальным разрешением. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight_1)(Graphics) | Возвращает межстрочный интервал в текущей единице измерения указанного объекта Graphics для этого шрифта. |
| override [ToString](../../aspose.drawing/font/tostring/)() | Возвращает человекочитаемое строковое представление этого шрифта. |

### См. также

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


