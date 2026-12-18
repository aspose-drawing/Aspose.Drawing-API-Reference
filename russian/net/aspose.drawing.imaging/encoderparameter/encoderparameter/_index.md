---
title: "EncoderParameter.EncoderParameter"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Конструктор EncoderParameter. Инициализирует новый экземпляр класса EncoderParameter с указанным объектом Encoder и одним беззнаковым 8‑битным целым. Устанавливает свойство ValueType в ValueTypeByte и свойство NumberOfValues в 1"
type: docs
weight: 10
url: /ru/net/aspose.drawing.imaging/encoderparameter/encoderparameter/
---
## EncoderParameter(Encoder, byte) {#constructor}

Инициализирует новый экземпляр класса [`EncoderParameter`](../) с указанным объектом Encoder и одним 8‑битным целым. Устанавливает свойство ValueType в ValueTypeByte и свойство NumberOfValues в 1.

```csharp
public EncoderParameter(Encoder encoder, byte value)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | Encoder | Объект Encoder, который инкапсулирует глобально уникальный идентификатор категории параметра. |
| value | Byte | 8‑битное беззнаковое целое, которое задает значение, хранящееся в объекте EncoderParameter. |

### См. также

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, byte, bool) {#constructor_1}

Инициализирует новый экземпляр класса [`EncoderParameter`](../) с указанным объектом Encoder и одним 8‑битным значением. Устанавливает свойство ValueType в ValueTypeUndefined или ValueTypeByte и свойство NumberOfValues в 1.

```csharp
public EncoderParameter(Encoder encoder, byte value, bool undefined)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | Encoder | Объект Encoder, который инкапсулирует глобально уникальный идентификатор категории параметра. |
| value | Byte | Байт, который задает значение, хранящееся в объекте EncoderParameter. |
| undefined | Boolean | Если true, свойство ValueType устанавливается в ValueTypeUndefined; в противном случае свойство ValueType устанавливается в ValueTypeByte. |

### См. также

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, short) {#constructor_4}

Инициализирует новый экземпляр класса [`EncoderParameter`](../) с указанным объектом Encoder и одним 16‑битным целым. Устанавливает свойство ValueType в ValueTypeShort и свойство NumberOfValues в 1.

```csharp
public EncoderParameter(Encoder encoder, short value)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | Encoder | Объект Encoder, который инкапсулирует глобально уникальный идентификатор категории параметра. |
| value | Int16 | 16‑битное целое, которое задает значение, хранящееся в объекте EncoderParameter. Должно быть неотрицательным. |

### См. также

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long) {#constructor_11}

Инициализирует новый экземпляр класса [`EncoderParameter`](../) с указанным объектом Encoder и одним 64‑битным целым. Устанавливает свойство ValueType в ValueTypeLong (32 бита) и свойство NumberOfValues в 1.

```csharp
public EncoderParameter(Encoder encoder, long value)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | Encoder | Объект Encoder, который инкапсулирует глобально уникальный идентификатор категории параметра. |
| value | Int64 | 64‑битное целое, которое задает значение, хранящееся в объекте EncoderParameter. Должно быть неотрицательным. Этот параметр преобразуется в 32‑битное целое перед сохранением в объекте EncoderParameter. |

### См. также

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int, int) {#constructor_6}

Инициализирует новый экземпляр класса [`EncoderParameter`](../) с указанным объектом Encoder и парой 32‑битных целых. Пара целых представляет собой дробь, первое целое — числитель, второе — знаменатель. Устанавливает свойство ValueType в ValueTypeRational и свойство NumberOfValues в 1.

```csharp
public EncoderParameter(Encoder encoder, int numerator, int denominator)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | Encoder | Объект Encoder, который инкапсулирует глобально уникальный идентификатор категории параметра. |
| числитель | Int32 | 32‑битное целое, представляющее числитель дроби. Должно быть неотрицательным. |
| знаменатель | Int32 | 32‑битное целое число, представляющее знаменатель дроби. Должно быть неотрицательным. |

### См. также

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long, long) {#constructor_12}

Инициализирует новый экземпляр класса [`EncoderParameter`](../) с указанным объектом Encoder и парой 64‑битных целых чисел. Пара целых чисел представляет диапазон целых чисел, первое число — наименьшее в диапазоне, второе — наибольшее. Устанавливает свойство ValueType в ValueTypeLongRange и свойство NumberOfValues в 1.

```csharp
public EncoderParameter(Encoder encoder, long rangebegin, long rangeend)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | Encoder | Объект Encoder, который инкапсулирует глобально уникальный идентификатор категории параметра. |
| rangebegin | Int64 | 64‑битное целое число, представляющее наименьшее число в диапазоне целых чисел. Должно быть неотрицательным. Этот параметр преобразуется в 32‑битное целое число перед сохранением в объекте EncoderParameter. |
| rangeend | Int64 | 64‑битное целое число, представляющее наибольшее число в диапазоне целых чисел. Должно быть неотрицательным. Этот параметр преобразуется в 32‑битное целое число перед сохранением в объекте EncoderParameter. |

### См. также

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int, int, int, int) {#constructor_8}

Инициализирует новый экземпляр класса [`EncoderParameter`](../) с указанным объектом Encoder и четырьмя 32‑битными целыми числами. Четыре целых числа представляют диапазон дробей. Первые два числа представляют наименьшую дробь в диапазоне, а оставшиеся два — наибольшую дробь в диапазоне. Устанавливает свойство ValueType в ValueTypeRationalRange и свойство NumberOfValues в 1.

```csharp
public EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, 
    int demoninator2)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | Encoder | Объект Encoder, который инкапсулирует глобально уникальный идентификатор категории параметра. |
| numerator1 | Int32 | 32‑битное целое число, представляющее числитель наименьшей дроби в диапазоне. Должно быть неотрицательным. |
| demoninator1 | Int32 | 32‑битное целое число, представляющее знаменатель наименьшей дроби в диапазоне. Должно быть неотрицательным. |
| numerator2 | Int32 | 32‑битное целое число, представляющее числитель наибольшей дроби в диапазоне. Должно быть неотрицательным. |
| demoninator2 | Int32 | 32‑битное целое число, представляющее знаменатель наибольшей дроби в диапазоне. Должно быть неотрицательным. |

### См. также

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, string) {#constructor_15}

Инициализирует новый экземпляр класса [`EncoderParameter`](../) с указанным объектом Encoder и строкой символов. Строка преобразуется в нуль‑терминированную ASCII‑строку перед сохранением в объекте EncoderParameter. Устанавливает свойство ValueType в ValueTypeAscii и свойство NumberOfValues в длину ASCII‑строки, включая нулевой терминатор.

```csharp
public EncoderParameter(Encoder encoder, string value)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | Encoder | Объект Encoder, который инкапсулирует глобально уникальный идентификатор категории параметра. |
| value | String | String, указывающая значение, хранящееся в объекте EncoderParameter. |

### См. также

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, byte[]) {#constructor_2}

Инициализирует новый экземпляр класса [`EncoderParameter`](../) с указанным объектом Encoder и массивом беззнаковых 8‑битных целых чисел. Устанавливает свойство ValueType в ValueTypeByte и свойство NumberOfValues в количество элементов в массиве.

```csharp
public EncoderParameter(Encoder encoder, byte[] value)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | Encoder | Объект Encoder, который инкапсулирует глобально уникальный идентификатор категории параметра. |
| value | Byte[] | Массив беззнаковых 8‑битных целых чисел, определяющий значения, хранящиеся в объекте EncoderParameter. |

### См. также

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, byte[], bool) {#constructor_3}

Инициализирует новый экземпляр класса [`EncoderParameter`](../) с указанным объектом Encoder и массивом байтов. Устанавливает свойство ValueType в ValueTypeUndefined или ValueTypeByte и свойство NumberOfValues в количество элементов в массиве.

```csharp
public EncoderParameter(Encoder encoder, byte[] value, bool undefined)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | Encoder | Объект Encoder, который инкапсулирует глобально уникальный идентификатор категории параметра. |
| value | Byte[] | Массив байтов, определяющий значения, хранящиеся в объекте EncoderParameter. |
| undefined | Boolean | Если true, свойство ValueType устанавливается в ValueTypeUndefined; в противном случае свойство ValueType устанавливается в ValueTypeByte. |

### См. также

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, short[]) {#constructor_5}

Инициализирует новый экземпляр класса [`EncoderParameter`](../) с указанным объектом Encoder и массивом 16‑битных целых чисел. Устанавливает свойство ValueType в ValueTypeShort и свойство NumberOfValues в количество элементов в массиве.

```csharp
public EncoderParameter(Encoder encoder, short[] value)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | Encoder | Объект Encoder, который инкапсулирует глобально уникальный идентификатор категории параметра. |
| value | Int16[] | Массив 16‑битных целых чисел, определяющий значения, хранящиеся в объекте EncoderParameter. Целые числа в массиве должны быть неотрицательными. |

### См. также

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long[]) {#constructor_13}

Инициализирует новый экземпляр класса [`EncoderParameter`](../) с указанным объектом Encoder и массивом 64‑битных целых чисел. Устанавливает свойство ValueType в ValueTypeLong (32‑бит) и устанавливает свойство NumberOfValues в количество элементов в массиве.

```csharp
public EncoderParameter(Encoder encoder, long[] value)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | Encoder | Объект Encoder, который инкапсулирует глобально уникальный идентификатор категории параметра. |
| value | Int64[] | Массив 64‑битных целых чисел, определяющий значения, хранящиеся в объекте EncoderParameter. Целые числа в массиве должны быть неотрицательными. 64‑битные целые числа преобразуются в 32‑битные перед тем, как они будут сохранены в объекте EncoderParameter. |

### См. также

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int[], int[]) {#constructor_9}

Инициализирует новый экземпляр класса [`EncoderParameter`](../) с указанным объектом Encoder и двумя массивами 32‑битных целых чисел. Эти два массива представляют массив дробей. Устанавливает свойство ValueType в ValueTypeRational и устанавливает свойство NumberOfValues в количество элементов в массиве *numerator*, которое должно совпадать с количеством элементов в массиве *denominator*.

```csharp
public EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | Encoder | Объект Encoder, который инкапсулирует глобально уникальный идентификатор категории параметра. |
| числитель | Int32[] | Массив 32‑битных целых чисел, определяющий числители дробей. Целые числа в массиве должны быть неотрицательными. |
| знаменатель | Int32[] | Массив 32‑битных целых чисел, определяющий знаменатели дробей. Целые числа в массиве должны быть неотрицательными. Знаменатель с данным индексом сопоставляется с числителем того же индекса. |

### См. также

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long[], long[]) {#constructor_14}

Инициализирует новый экземпляр класса [`EncoderParameter`](../) с указанным объектом Encoder и двумя массивами 64‑битных целых чисел. Эти два массива представляют массив целочисленных диапазонов. Устанавливает свойство ValueType в ValueTypeLongRange и устанавливает свойство NumberOfValues в количество элементов в массиве *rangebegin*, которое должно совпадать с количеством элементов в массиве *rangeend*.

```csharp
public EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | Encoder | Объект Encoder, который инкапсулирует глобально уникальный идентификатор категории параметра. |
| rangebegin | Int64[] | Массив 64‑битных целых чисел, определяющий минимальные значения для целочисленных диапазонов. Целые числа в массиве должны быть неотрицательными. 64‑битные целые числа преобразуются в 32‑битные перед тем, как они будут сохранены в объекте EncoderParameter. |
| rangeend | Int64[] | Массив 64‑битных целых чисел, определяющий максимальные значения для целочисленных диапазонов. Целые числа в массиве должны быть неотрицательными. 64‑битные целые числа преобразуются в 32‑битные перед тем, как они будут сохранены в объекте EncoderParameters. Максимальное значение с данным индексом сопоставляется с минимальным значением того же индекса. |

### См. также

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int[], int[], int[], int[]) {#constructor_10}

Инициализирует новый экземпляр класса [`EncoderParameter`](../) с указанным объектом Encoder и четырьмя массивами 32‑битных целых чисел. Эти четыре массива представляют массив рациональных диапазонов. Рациональный диапазон — это набор всех дробей от минимального дробного значения до максимального дробного значения. Устанавливает свойство ValueType в ValueTypeRationalRange и устанавливает свойство NumberOfValues в количество элементов в массиве *numerator1*, которое должно совпадать с количеством элементов в остальных трех массивах.

```csharp
public EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, 
    int[] denominator2)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | Encoder | Объект Encoder, который инкапсулирует глобально уникальный идентификатор категории параметра. |
| numerator1 | Int32[] | Массив 32‑битных целых чисел, определяющий числители минимальных значений диапазонов. Целые числа в массиве должны быть неотрицательными. |
| denominator1 | Int32[] | Массив 32‑битных целых чисел, определяющий знаменатели минимальных значений диапазонов. Целые числа в массиве должны быть неотрицательными. |
| numerator2 | Int32[] | Массив 32‑битных целых чисел, определяющий числители максимальных значений диапазонов. Целые числа в массиве должны быть неотрицательными. |
| denominator2 | Int32[] | Массив 32‑битных целых чисел, определяющий знаменатели максимальных значений диапазонов. Целые числа в массиве должны быть неотрицательными. |

### См. также

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int, int, int) {#constructor_7}

Инициализирует новый экземпляр класса [`EncoderParameter`](../) с указанным объектом Encoder и тремя целыми числами, которые определяют количество значений, тип данных значений и указатель на значения, хранящиеся в объекте EncoderParameter.

```csharp
public EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| encoder | Encoder | Объект Encoder, который инкапсулирует глобально уникальный идентификатор категории параметра. |
| numberOfValues | Int32 | Целое число, определяющее количество значений, хранящихся в объекте EncoderParameter. Свойство NumberOfValues устанавливается в это значение. |
| тип | Int32 | Элемент перечисления EncoderParameterValueType, определяющий тип данных значений, хранящихся в объекте EncoderParameter. Свойства Type и ValueType устанавливаются в это значение. |
| value | Int32 | Указатель на массив значений типа, указанного параметром *type*. |

### См. также

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)


