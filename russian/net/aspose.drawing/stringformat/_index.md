---
title: "Класс StringFormat"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс Aspose.Drawing.StringFormat. Инкапсулирует информацию о размещении текста, такую как выравнивание, ориентация и табуляция, а также манипуляции отображением, такие как вставка многоточия, замена национальных цифр и функции OpenType. Этот класс не может быть наследован."
type: docs
weight: 1090
url: /ru/net/aspose.drawing/stringformat/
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
| static [GenericDefault](../../aspose.drawing/stringformat/genericdefault/) { get; } | Получает общий объект StringFormat по умолчанию. |
| static [GenericTypographic](../../aspose.drawing/stringformat/generictypographic/) { get; } | Получает общий типографический объект StringFormat. |
| [Alignment](../../aspose.drawing/stringformat/alignment/) { get; set; } | Получает или задает информацию о выравнивании текста по вертикали. |
| [DigitSubstitutionLanguage](../../aspose.drawing/stringformat/digitsubstitutionlanguage/) { get; } | Получает язык, который используется, когда локальные цифры заменяются западными цифрами. |
| [DigitSubstitutionMethod](../../aspose.drawing/stringformat/digitsubstitutionmethod/) { get; } | Получает метод, используемый для замены цифр. |
| [FormatFlags](../../aspose.drawing/stringformat/formatflags/) { get; set; } | Получает или задает перечисление StringFormatFlags, которое содержит информацию о форматировании. |
| [HotkeyPrefix](../../aspose.drawing/stringformat/hotkeyprefix/) { get; set; } | Получает или задает объект HotkeyPrefix для этого объекта StringFormat. |
| [LineAlignment](../../aspose.drawing/stringformat/linealignment/) { get; set; } | Получает или задает выравнивание строк по горизонтали. |
| [Trimming](../../aspose.drawing/stringformat/trimming/) { get; set; } | Получает или задает перечисление StringTrimming для этого объекта StringFormat. |

## Методы

| Имя | Описание |
| --- | --- |
| [Clone](../../aspose.drawing/stringformat/clone/)() | Создаёт точную копию этого объекта `StringFormat`. |
| [Dispose](../../aspose.drawing/stringformat/dispose/)() | Освобождает все ресурсы, используемые этим объектом StringFormat. |
| [GetTabStops](../../aspose.drawing/stringformat/gettabstops/)(out float) | Получает позиции табуляции для этого объекта StringFormat. |
| [SetDigitSubstitution](../../aspose.drawing/stringformat/setdigitsubstitution/)(int, StringDigitSubstitute) | Указывает язык и метод, которые будут использоваться, когда локальные цифры заменяются западными цифрами. |
| [SetMeasurableCharacterRanges](../../aspose.drawing/stringformat/setmeasurablecharacterranges/)(CharacterRange[]) | Указывает массив структур CharacterRange, представляющих диапазоны символов, измеряемые вызовом метода MeasureCharacterRanges. |
| [SetTabStops](../../aspose.drawing/stringformat/settabstops/)(float, float[]) | Устанавливает позиции табуляции для этого объекта StringFormat. |

### См. также

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


