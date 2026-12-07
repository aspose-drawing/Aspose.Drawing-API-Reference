---
title: "EncoderParameter"
second_title: "Справочник API Aspose.Drawing for Java"
description: "Используется для передачи значения или массива значений в кодировщик изображения."
type: docs
weight: 20
url: /ru/java/com.aspose.drawing.imaging/encoderparameter/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable
```
public final class EncoderParameter implements System.IDisposable
```

Используется для передачи значения или массива значений кодировщику изображения.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [EncoderParameter(Encoder encoder, byte value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-) | Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и одним беззнаковым 8‑битным целым числом. |
| [EncoderParameter(Encoder encoder, byte value, boolean undefined)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-boolean-) | Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и одним 8‑битным значением. |
| [EncoderParameter(Encoder encoder, short value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-short-) | Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и одним 16‑битным целым числом. |
| [EncoderParameter(Encoder encoder, long value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-) | Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и одним 64‑битным целым числом. |
| [EncoderParameter(Encoder encoder, int numerator, int denominator)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-) | Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом \{@link \#\#System\} и парой 32‑битных целых чисел. |
| [EncoderParameter(Encoder encoder, long rangebegin, long rangeend)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-long-) | Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и парой 64‑битных целых чисел. |
| [EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-int-) | Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и четырьмя 32‑битными целыми числами. |
| [EncoderParameter(Encoder encoder, String value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-java.lang.String-) | Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и строкой символов. |
| [EncoderParameter(Encoder encoder, byte[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---) | Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и массивом беззнаковых 8‑битных целых чисел. |
| [EncoderParameter(Encoder encoder, byte[] value, boolean undefined)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---boolean-) | Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и массивом байтов. |
| [EncoderParameter(Encoder encoder, short[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-short---) | Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и массивом 16‑битных целых чисел. |
| [EncoderParameter(Encoder encoder, long[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---) | Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и массивом 64‑битных целых чисел. |
| [EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---) | Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и двумя массивами 32‑битных целых чисел. |
| [EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---long---) | Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и двумя массивами 64‑битных целых чисел. |
| [EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---int---int---) | Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и четырьмя массивами 32‑битных целых чисел. |
| [EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-) | Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и тремя целыми числами, которые указывают количество значений, тип данных значений и указатель на значения, хранящиеся в объекте [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
## Методы

| Метод | Описание |
| --- | --- |
| [getEncoder()](#getEncoder--) | Получает или задаёт объект `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)), связанный с этим объектом [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| [setEncoder(Encoder value)](#setEncoder-com.aspose.drawing.imaging.Encoder-) | Получает или задаёт объект `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)), связанный с этим объектом [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| [getNumberOfValues()](#getNumberOfValues--) | Получает количество элементов в массиве значений, хранящемся в этом объекте [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| [dispose()](#dispose--) | Освобождает все ресурсы, используемые этим объектом [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
### EncoderParameter(Encoder encoder, byte value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-}
```
public EncoderParameter(Encoder encoder, byte value)
```


Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и одним беззнаковым 8‑битным целым числом. Устанавливает свойство `EncoderParameter.ValueType` в `EncoderParameterValueType.ValueTypeByte` и свойство `EncoderParameter.NumberOfValues` в 1.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) объект, инкапсулирующий глобально уникальный идентификатор категории параметра. |
| value | byte | 8‑битное беззнаковое целое число, которое указывает значение, хранящееся в объекте [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, byte value, boolean undefined) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-boolean-}
```
public EncoderParameter(Encoder encoder, byte value, boolean undefined)
```


Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и одним 8‑битным значением. Устанавливает свойство `EncoderParameter.ValueType` в `EncoderParameterValueType.ValueTypeUndefined` или `EncoderParameterValueType.ValueTypeByte` и устанавливает свойство `EncoderParameter.NumberOfValues` в 1.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) объект, инкапсулирующий глобально уникальный идентификатор категории параметра. |
| value | byte | Байт, указывающий значение, хранящееся в объекте [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| неопределено | boolean | Если true, свойство `EncoderParameter.ValueType` устанавливается в `EncoderParameterValueType.ValueTypeUndefined`; в противном случае свойство `EncoderParameter.ValueType` устанавливается в `EncoderParameterValueType.ValueTypeByte`. |

### EncoderParameter(Encoder encoder, short value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-short-}
```
public EncoderParameter(Encoder encoder, short value)
```


Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и одним 16‑битным целым числом. Устанавливает свойство `EncoderParameter.ValueType` в `EncoderParameterValueType.ValueTypeShort` и устанавливает свойство `EncoderParameter.NumberOfValues` в 1.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) объект, инкапсулирующий глобально уникальный идентификатор категории параметра. |
| value | short | 16‑битное целое число, указывающее значение, хранящееся в объекте [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). Должно быть неотрицательным. |

### EncoderParameter(Encoder encoder, long value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-}
```
public EncoderParameter(Encoder encoder, long value)
```


Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и одним 64‑битным целым числом. Устанавливает свойство `EncoderParameter.ValueType` в `EncoderParameterValueType.ValueTypeLong` (32 бита) и устанавливает свойство `EncoderParameter.NumberOfValues` в 1.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) объект, инкапсулирующий глобально уникальный идентификатор категории параметра. |
| value | long | 64‑битное целое число, указывающее значение, хранящееся в объекте [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). Должно быть неотрицательным. Этот параметр преобразуется в 32‑битное целое число перед сохранением в объекте [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, int numerator, int denominator) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-}
```
public EncoderParameter(Encoder encoder, int numerator, int denominator)
```


Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом \{@link \#\#System\} и парой 32‑битных целых чисел. Пара целых чисел представляет собой дробь, первое число — числитель, второе — знаменатель. Устанавливает свойство `EncoderParameter.ValueType` в `EncoderParameterValueType.ValueTypeRational` и устанавливает свойство `EncoderParameter.NumberOfValues` в 1.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) объект, инкапсулирующий глобально уникальный идентификатор категории параметра. |
| числитель | int | 32‑битное целое число, представляющее числитель дроби. Должно быть неотрицательным. |
| знаменатель | int | 32‑битное целое число, представляющее знаменатель дроби. Должно быть неотрицательным. |

### EncoderParameter(Encoder encoder, long rangebegin, long rangeend) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-long-}
```
public EncoderParameter(Encoder encoder, long rangebegin, long rangeend)
```


Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и парой 64‑битных целых чисел. Пара целых чисел представляет диапазон целых чисел, первое число — наименьшее в диапазоне, второе — наибольшее в диапазоне. Устанавливает свойство `EncoderParameter.ValueType` в `EncoderParameterValueType.ValueTypeLongRange` и устанавливает свойство `P:EncoderParameter.NumberOfValues` в 1.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) объект, инкапсулирующий глобально уникальный идентификатор категории параметра. |
| rangebegin | long | 64‑битное целое число, представляющее наименьшее число в диапазоне целых чисел. Должно быть неотрицательным. Этот параметр преобразуется в 32‑битное целое число перед сохранением в объекте [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| rangeend | long | 64‑битное целое число, представляющее наибольшее число в диапазоне целых чисел. Должно быть неотрицательным. Этот параметр преобразуется в 32‑битное целое число перед сохранением в объекте [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-int-}
```
public EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2)
```


Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и четырьмя 32‑битными целыми числами. Эти четыре целых числа представляют диапазон дробей. Первые два целых числа представляют наименьшую дробь в диапазоне, а оставшиеся два целых числа представляют наибольшую дробь в диапазоне. Устанавливает свойство `P:EncoderParameter.ValueType` в `EncoderParameterValueType.ValueTypeRationalRange` и устанавливает свойство `P:EncoderParameter.NumberOfValues` в 1.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) объект, инкапсулирующий глобально уникальный идентификатор категории параметра. |
| numerator1 | int | 32‑битное целое число, представляющее числитель наименьшей дроби в диапазоне. Должно быть неотрицательным. |
| demoninator1 | int | 32‑битное целое число, представляющее знаменатель наименьшей дроби в диапазоне. Должно быть неотрицательным. |
| numerator2 | int | 32‑битное целое число, представляющее числитель наибольшей дроби в диапазоне. Должно быть неотрицательным. |
| demoninator2 | int | 32‑битное целое число, представляющее знаменатель наибольшей дроби в диапазоне. Должно быть неотрицательным. |

### EncoderParameter(Encoder encoder, String value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-java.lang.String-}
```
public EncoderParameter(Encoder encoder, String value)
```


Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и строкой символов. Строка преобразуется в нуль‑терминированную ASCII‑строку перед сохранением в объект [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). Устанавливает свойство `P:EncoderParameter.ValueType` в `EncoderParameterValueType.ValueTypeAscii` и устанавливает свойство `P:EncoderParameter.NumberOfValues` в длину ASCII‑строки, включая нулевой терминатор.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) объект, инкапсулирующий глобально уникальный идентификатор категории параметра. |
| value | java.lang.String | Строка, указывающая значение, хранящееся в объекте [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, byte[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---}
```
public EncoderParameter(Encoder encoder, byte[] value)
```


Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и массивом беззнаковых 8‑битных целых чисел. Устанавливает свойство `P:EncoderParameter.ValueType` в `EncoderParameterValueType.ValueTypeByte` и устанавливает свойство `P:EncoderParameter.NumberOfValues` в количество элементов в массиве.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) объект, инкапсулирующий глобально уникальный идентификатор категории параметра. |
| value | byte[] | Массив беззнаковых 8‑битных целых чисел, определяющий значения, хранящиеся в объекте [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, byte[] value, boolean undefined) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---boolean-}
```
public EncoderParameter(Encoder encoder, byte[] value, boolean undefined)
```


Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и массивом байтов. Устанавливает свойство `P:EncoderParameter.ValueType` в `EncoderParameterValueType.ValueTypeUndefined` или `EncoderParameterValueType.ValueTypeByte` и устанавливает свойство `P:EncoderParameter.NumberOfValues` в количество элементов в массиве.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) объект, инкапсулирующий глобально уникальный идентификатор категории параметра. |
| value | byte[] | Массив байтов, определяющий значения, хранящиеся в объекте [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| неопределено | boolean | Если true, свойство `P:EncoderParameter.ValueType` устанавливается в `EncoderParameterValueType.ValueTypeUndefined`; в противном случае свойство `P:EncoderParameter.ValueType` устанавливается в `EncoderParameterValueType.ValueTypeByte`. |

### EncoderParameter(Encoder encoder, short[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-short---}
```
public EncoderParameter(Encoder encoder, short[] value)
```


Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и массивом 16‑битных целых чисел. Устанавливает свойство `P:EncoderParameter.ValueType` в `EncoderParameterValueType.ValueTypeShort` и устанавливает свойство `P:EncoderParameter.NumberOfValues` в количество элементов в массиве.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) объект, инкапсулирующий глобально уникальный идентификатор категории параметра. |
| value | short[] | Массив 16‑битных целых чисел, который задает значения, хранящиеся в объекте [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). Целые числа в массиве должны быть неотрицательными. |

### EncoderParameter(Encoder encoder, long[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---}
```
public EncoderParameter(Encoder encoder, long[] value)
```


Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и массивом 64‑битных целых чисел. Устанавливает свойство `P:EncoderParameter.ValueType` в значение `EncoderParameterValueType.ValueTypeLong` (32‑бит), и устанавливает свойство `P:EncoderParameter.NumberOfValues` в количество элементов массива.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) объект, инкапсулирующий глобально уникальный идентификатор категории параметра. |
| value | long[] | Массив 64‑битных целых чисел, который задает значения, хранящиеся в объекте [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). Целые числа в массиве должны быть неотрицательными. 64‑битные целые числа преобразуются в 32‑битные перед тем, как они будут сохранены в объекте [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |

### EncoderParameter(Encoder encoder, int[] numerator, int[] denominator) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---}
```
public EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)
```


Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и двумя массивами 32‑битных целых чисел. Эти два массива представляют массив дробей. Устанавливает свойство `P:EncoderParameter.ValueType` в значение `EncoderParameterValueType.ValueTypeRational` и устанавливает свойство `P:EncoderParameter.NumberOfValues` в количество элементов массива `numerator`, которое должно совпадать с количеством элементов массива `denominator`.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) объект, инкапсулирующий глобально уникальный идентификатор категории параметра. |
| числитель | int[] | Массив 32‑битных целых чисел, который задает числители дробей. Целые числа в массиве должны быть неотрицательными. |
| знаменатель | int[] | Массив 32‑битных целых чисел, который задает знаменатели дробей. Целые числа в массиве должны быть неотрицательными. Знаменатель с определённым индексом сопоставляется с числителем того же индекса. |

### EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---long---}
```
public EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)
```


Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и двумя массивами 64‑битных целых чисел. Эти два массива представляют массив диапазонов целых чисел. Устанавливает свойство `P:EncoderParameter.ValueType` в значение `EncoderParameterValueType.ValueTypeLongRange` и устанавливает свойство `P:EncoderParameter.NumberOfValues` в количество элементов массива `rangebegin`, которое должно совпадать с количеством элементов массива `rangeend`.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) объект, инкапсулирующий глобально уникальный идентификатор категории параметра. |
| rangebegin | long[] | Массив 64‑битных целых чисел, который задает минимальные значения диапазонов целых чисел. Целые числа в массиве должны быть неотрицательными. 64‑битные целые числа преобразуются в 32‑битные перед тем, как они будут сохранены в объекте [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). |
| rangeend | long[] | Массив 64‑битных целых чисел, который задает максимальные значения диапазонов целых чисел. Целые числа в массиве должны быть неотрицательными. 64‑битные целые числа преобразуются в 32‑битные перед тем, как они будут сохранены в объекте [EncoderParameters](../../com.aspose.drawing.imaging/encoderparameters). Максимальное значение с определённым индексом сопоставляется с минимальным значением того же индекса. |

### EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---int---int---}
```
public EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2)
```


Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и четырьмя массивами 32‑битных целых чисел. Эти четыре массива представляют массив рациональных диапазонов. Рациональный диапазон — это набор всех дробей от минимального дробного значения до максимального дробного значения. Устанавливает свойство `P:EncoderParameter.ValueType` в значение `EncoderParameterValueType.ValueTypeRationalRange` и устанавливает свойство `P:EncoderParameter.NumberOfValues` в количество элементов массива `numerator1`, которое должно совпадать с количеством элементов остальных трёх массивов.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) объект, инкапсулирующий глобально уникальный идентификатор категории параметра. |
| numerator1 | int[] | Массив 32‑разрядных целых чисел, указывающий числители минимальных значений диапазонов. Целые числа в массиве должны быть неотрицательными. |
| denominator1 | int[] | Массив 32‑разрядных целых чисел, указывающий знаменатели минимальных значений диапазонов. Целые числа в массиве должны быть неотрицательными. |
| numerator2 | int[] | Массив 32‑разрядных целых чисел, указывающий числители максимальных значений диапазонов. Целые числа в массиве должны быть неотрицательными. |
| denominator2 | int[] | Массив 32‑разрядных целых чисел, указывающий знаменатели максимальных значений диапазонов. Целые числа в массиве должны быть неотрицательными. |

### EncoderParameter(Encoder encoder, int numberOfValues, int type, int value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-}
```
public EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)
```


Инициализирует новый экземпляр класса [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) с указанным объектом `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) и тремя целыми числами, которые указывают количество значений, тип данных значений и указатель на значения, хранящиеся в объекте [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) объект, инкапсулирующий глобально уникальный идентификатор категории параметра. |
| numberOfValues | int | Целое число, указывающее количество значений, хранящихся в объекте [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). Свойство `P:EncoderParameter.NumberOfValues` устанавливается в это значение. |
| type | int | Элемент перечисления `EncoderParameterValueType`, указывающий тип данных значений, хранящихся в объекте [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). Свойства Type и `P:EncoderParameter.ValueType` устанавливаются в это значение. |
| value | int | Указатель на массив значений типа, указанного параметром `type`. |

### getEncoder() {#getEncoder--}
```
public Encoder getEncoder()
```


Получает или задает объект `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)), связанный с этим объектом [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). Объект `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) инкапсулирует глобальный уникальный идентификатор (GUID), который определяет категорию (например `Encoder.Quality`, `Encoder.ColorDepth` или `Encoder.Compression`) параметра, хранящегося в этом объекте [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter).

**Returns:**
[Encoder](../../com.aspose.drawing.imaging/encoder)
### setEncoder(Encoder value) {#setEncoder-com.aspose.drawing.imaging.Encoder-}
```
public void setEncoder(Encoder value)
```


Получает или задает объект `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)), связанный с этим объектом [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter). Объект `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) инкапсулирует глобальный уникальный идентификатор (GUID), который определяет категорию (например `Encoder.Quality`, `Encoder.ColorDepth` или `Encoder.Compression`) параметра, хранящегося в этом объекте [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [Encoder](../../com.aspose.drawing.imaging/encoder) |  |

### getNumberOfValues() {#getNumberOfValues--}
```
public int getNumberOfValues()
```


Получает количество элементов в массиве значений, хранящемся в этом объекте [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter).

**Returns:**
int
### dispose() {#dispose--}
```
public void dispose()
```


Освобождает все ресурсы, используемые этим объектом [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter).

