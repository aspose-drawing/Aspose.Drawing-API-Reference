---
title: "Класс StringFormat"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс System.Drawing.StringFormat. Инкапсулирует информацию о размещении текста, такую как ориентация выравнивания и табуляция, а также манипуляции отображением, такие как вставка многоточия, замена национальных цифр и функции OpenType. Этот класс не может быть наследован"
type: docs
weight: 1090
url: /ru/net/system.drawing/stringformat/
---
## StringFormat class

Инкапсулирует информацию о разметке текста (например, выравнивание, ориентацию и табуляцию), манипуляции отображением (например, вставку многоточия и замену национальных цифр) и функции OpenType. Этот класс не может быть наследован.

```csharp
public sealed class StringFormat : IDisposable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [StringFormat](stringformat/#constructor)() | Инициализирует новый экземпляр класса `StringFormat`. |
| [StringFormat](stringformat/#constructor_1)(StringFormat) | Инициализирует новый экземпляр класса `StringFormat` из указанного существующего объекта StringFormat. |
| [StringFormat](stringformat/#constructor_2)(StringFormatFlags) | Инициализирует новый экземпляр класса `StringFormat` с указанным перечислением StringFormatFlags. |
| [StringFormat](stringformat/#constructor_3)(StringFormatFlags, int) | Инициализирует новый экземпляр класса `StringFormat` с указанным перечислением [`StringFormatFlags`](../stringformatflags/) и языком. |

## Свойства

| Имя | Описание |
| --- | --- |
| static [GenericDefault](../../system.drawing/stringformat/genericdefault/) { get; } | Получает общий объект StringFormat по умолчанию. |
| static [GenericTypographic](../../system.drawing/stringformat/generictypographic/) { get; } | Получает общий типографический объект StringFormat. |
| [Alignment](../../system.drawing/stringformat/alignment/) { get; set; } | Получает или задает информацию о выравнивании текста по вертикали. |
| [DigitSubstitutionLanguage](../../system.drawing/stringformat/digitsubstitutionlanguage/) { get; } | Получает язык, который используется, когда локальные цифры заменяются западными цифрами. |
| [DigitSubstitutionMethod](../../system.drawing/stringformat/digitsubstitutionmethod/) { get; } | Получает метод, используемый для замены цифр. |
| [FormatFlags](../../system.drawing/stringformat/formatflags/) { get; set; } | Получает или задает перечисление StringFormatFlags, которое содержит информацию о форматировании. |
| [HotkeyPrefix](../../system.drawing/stringformat/hotkeyprefix/) { get; set; } | Получает или задает объект HotkeyPrefix для этого объекта StringFormat. |
| [LineAlignment](../../system.drawing/stringformat/linealignment/) { get; set; } | Получает или задает выравнивание строк по горизонтали. |
| [Trimming](../../system.drawing/stringformat/trimming/) { get; set; } | Получает или задает перечисление StringTrimming для этого объекта StringFormat. |

## Методы

| Имя | Описание |
| --- | --- |
| [Clone](../../system.drawing/stringformat/clone/)() | Создаёт точную копию этого объекта `StringFormat`. |
| [Dispose](../../system.drawing/stringformat/dispose/)() | Освобождает все ресурсы, используемые этим объектом StringFormat. |
| [GetTabStops](../../system.drawing/stringformat/gettabstops/)(out float) | Получает позиции табуляции для этого объекта StringFormat. |
| [SetDigitSubstitution](../../system.drawing/stringformat/setdigitsubstitution/)(int, StringDigitSubstitute) | Указывает язык и метод, которые будут использоваться, когда локальные цифры заменяются западными цифрами. |
| [SetMeasurableCharacterRanges](../../system.drawing/stringformat/setmeasurablecharacterranges/)(CharacterRange[]) | Указывает массив структур CharacterRange, представляющих диапазоны символов, измеряемые вызовом метода MeasureCharacterRanges. |
| [SetTabStops](../../system.drawing/stringformat/settabstops/)(float, float[]) | Устанавливает позиции табуляции для этого объекта StringFormat. |

### См. также

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


