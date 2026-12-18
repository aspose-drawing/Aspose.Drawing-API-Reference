---
title: "Класс EncoderParameter"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс Aspose.Drawing.Imaging.EncoderParameter. Используется для передачи значения или массива значений кодировщику изображения"
type: docs
weight: 670
url: /ru/net/aspose.drawing.imaging/encoderparameter/
---
## EncoderParameter class

Используется для передачи значения или массива значений кодировщику изображения.

```csharp
public sealed class EncoderParameter : IDisposable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [EncoderParameter](encoderparameter/#constructor)(Encoder, byte) | Инициализирует новый экземпляр класса `EncoderParameter` с указанным объектом Encoder и одним беззнаковым 8‑битным целым числом. Устанавливает свойство ValueType в ValueTypeByte и свойство NumberOfValues в 1. |
| [EncoderParameter](encoderparameter/#constructor_2)(Encoder, byte[]) | Инициализирует новый экземпляр класса `EncoderParameter` с указанным объектом Encoder и массивом беззнаковых 8‑битных целых чисел. Устанавливает свойство ValueType в ValueTypeByte и свойство NumberOfValues в количество элементов массива. |
| [EncoderParameter](encoderparameter/#constructor_11)(Encoder, long) | Инициализирует новый экземпляр класса `EncoderParameter` с указанным объектом Encoder и одним 64‑битным целым числом. Устанавливает свойство ValueType в ValueTypeLong (32 бита) и свойство NumberOfValues в 1. |
| [EncoderParameter](encoderparameter/#constructor_13)(Encoder, long[]) | Инициализирует новый экземпляр класса `EncoderParameter` с указанным объектом Encoder и массивом 64‑битных целых чисел. Устанавливает свойство ValueType в ValueTypeLong (32‑бит) и свойство NumberOfValues в количество элементов массива. |
| [EncoderParameter](encoderparameter/#constructor_4)(Encoder, short) | Инициализирует новый экземпляр класса `EncoderParameter` с указанным объектом Encoder и одним 16‑битным целым числом. Устанавливает свойство ValueType в ValueTypeShort и свойство NumberOfValues в 1. |
| [EncoderParameter](encoderparameter/#constructor_5)(Encoder, short[]) | Инициализирует новый экземпляр класса `EncoderParameter` с указанным объектом Encoder и массивом 16‑битных целых чисел. Устанавливает свойство ValueType в ValueTypeShort и свойство NumberOfValues в количество элементов массива. |
| [EncoderParameter](encoderparameter/#constructor_15)(Encoder, string) | Инициализирует новый экземпляр класса `EncoderParameter` с указанным объектом Encoder и строкой символов. Строка преобразуется в нуль‑терминированную ASCII‑строку перед сохранением в объекте EncoderParameter. Устанавливает свойство ValueType в ValueTypeAscii и свойство NumberOfValues в длину ASCII‑строки, включая нулевой терминатор. |
| [EncoderParameter](encoderparameter/#constructor_1)(Encoder, byte, bool) | Инициализирует новый экземпляр класса `EncoderParameter` с указанным объектом Encoder и одним 8‑битным значением. Устанавливает свойство ValueType в ValueTypeUndefined или ValueTypeByte и свойство NumberOfValues в 1. |
| [EncoderParameter](encoderparameter/#constructor_3)(Encoder, byte[], bool) | Инициализирует новый экземпляр класса `EncoderParameter` с указанным объектом Encoder и массивом байтов. Устанавливает свойство ValueType в ValueTypeUndefined или ValueTypeByte и свойство NumberOfValues в количество элементов массива. |
| [EncoderParameter](encoderparameter/#constructor_6)(Encoder, int, int) | Инициализирует новый экземпляр класса `EncoderParameter` с указанным объектом Encoder и парой 32‑битных целых чисел. Пара целых чисел представляет собой дробь: первое число — числитель, второе — знаменатель. Устанавливает свойство ValueType в ValueTypeRational и свойство NumberOfValues в 1. |
| [EncoderParameter](encoderparameter/#constructor_9)(Encoder, int[], int[]) | Инициализирует новый экземпляр класса `EncoderParameter` с указанным объектом Encoder и двумя массивами 32‑разрядных целых чисел. Эти два массива представляют массив дробей. Устанавливает свойство ValueType в ValueTypeRational и устанавливает свойство NumberOfValues в количество элементов массива *numerator*, которое должно быть таким же, как количество элементов массива *denominator*. |
| [EncoderParameter](encoderparameter/#constructor_12)(Encoder, long, long) | Инициализирует новый экземпляр класса `EncoderParameter` с указанным объектом Encoder и парой 64‑разрядных целых чисел. Пара целых чисел представляет диапазон целых чисел, где первое число — наименьшее в диапазоне, а второе число — наибольшее в диапазоне. Устанавливает свойство ValueType в ValueTypeLongRange и устанавливает свойство NumberOfValues в 1. |
| [EncoderParameter](encoderparameter/#constructor_14)(Encoder, long[], long[]) | Инициализирует новый экземпляр класса `EncoderParameter` с указанным объектом Encoder и двумя массивами 64‑разрядных целых чисел. Эти два массива представляют массив диапазонов целых чисел. Устанавливает свойство ValueType в ValueTypeLongRange и устанавливает свойство NumberOfValues в количество элементов массива *rangebegin*, которое должно совпадать с количеством элементов массива *rangeend*. |
| [EncoderParameter](encoderparameter/#constructor_7)(Encoder, int, int, int) | Инициализирует новый экземпляр класса `EncoderParameter` с указанным объектом Encoder и тремя целыми числами, которые задают количество значений, тип данных значений и указатель на значения, хранящиеся в объекте EncoderParameter. |
| [EncoderParameter](encoderparameter/#constructor_8)(Encoder, int, int, int, int) | Инициализирует новый экземпляр класса `EncoderParameter` с указанным объектом Encoder и четырьмя 32‑разрядными целыми числами. Эти четыре числа представляют диапазон дробей. Первые два числа представляют наименьшую дробь в диапазоне, а оставшиеся два числа — наибольшую дробь в диапазоне. Устанавливает свойство ValueType в ValueTypeRationalRange и устанавливает свойство NumberOfValues в 1. |
| [EncoderParameter](encoderparameter/#constructor_10)(Encoder, int[], int[], int[], int[]) | Инициализирует новый экземпляр класса `EncoderParameter` с указанным объектом Encoder и четырьмя массивами 32‑разрядных целых чисел. Эти четыре массива представляют массив рациональных диапазонов. Рациональный диапазон — это набор всех дробей от минимального дробного значения до максимального дробного значения. Устанавливает свойство ValueType в ValueTypeRationalRange и устанавливает свойство NumberOfValues в количество элементов массива *numerator1*, которое должно совпадать с количеством элементов остальных трёх массивов. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Encoder](../../aspose.drawing.imaging/encoderparameter/encoder/) { get; set; } | Получает или задаёт объект Encoder, связанный с этим объектом EncoderParameter. Объект Encoder инкапсулирует глобальный уникальный идентификатор (GUID), который определяет категорию (например, Quality, ColorDepth или Compression) параметра, хранящегося в этом объекте EncoderParameter. |
| [NumberOfValues](../../aspose.drawing.imaging/encoderparameter/numberofvalues/) { get; } | Получает количество элементов в массиве значений, хранящемся в этом объекте EncoderParameter. |

## Методы

| Имя | Описание |
| --- | --- |
| [Dispose](../../aspose.drawing.imaging/encoderparameter/dispose/)() | Освобождает все ресурсы, используемые этим объектом EncoderParameter. |

### См. также

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


