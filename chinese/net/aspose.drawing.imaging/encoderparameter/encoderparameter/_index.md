---
title: "EncoderParameter.EncoderParameter"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "EncoderParameter 构造函数。使用指定的 Encoder 对象和一个无符号 8 位整数初始化 EncoderParameter 类的新实例。将 ValueType 属性设置为 ValueTypeByte，并将 NumberOfValues 属性设置为 1。"
type: docs
weight: 10
url: /zh/net/aspose.drawing.imaging/encoderparameter/encoderparameter/
---
## EncoderParameter(Encoder, byte) {#constructor}

使用指定的 Encoder 对象和一个无符号 8 位整数初始化 [`EncoderParameter`](../) 类的新实例。将 ValueType 属性设置为 ValueTypeByte，并将 NumberOfValues 属性设置为 1。

```csharp
public EncoderParameter(Encoder encoder, byte value)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 编码器 | Encoder | 一个封装参数类别全局唯一标识符的 Encoder 对象。 |
| value | Byte | 一个 8 位无符号整数，指定存储在 EncoderParameter 对象中的值。 |

### 另请参阅

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, byte, bool) {#constructor_1}

使用指定的 Encoder 对象和一个 8 位值初始化 [`EncoderParameter`](../) 类的新实例。将 ValueType 属性设置为 ValueTypeUndefined 或 ValueTypeByte，并将 NumberOfValues 属性设置为 1。

```csharp
public EncoderParameter(Encoder encoder, byte value, bool undefined)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 编码器 | Encoder | 一个封装参数类别全局唯一标识符的 Encoder 对象。 |
| value | Byte | 一个字节，指定存储在 EncoderParameter 对象中的值。 |
| 未定义 | Boolean | 如果为 true，则将 ValueType 属性设置为 ValueTypeUndefined；否则，将 ValueType 属性设置为 ValueTypeByte。 |

### 另请参阅

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, short) {#constructor_4}

使用指定的 Encoder 对象和一个 16 位整数初始化 [`EncoderParameter`](../) 类的新实例。将 ValueType 属性设置为 ValueTypeShort，并将 NumberOfValues 属性设置为 1。

```csharp
public EncoderParameter(Encoder encoder, short value)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 编码器 | Encoder | 一个封装参数类别全局唯一标识符的 Encoder 对象。 |
| value | Int16 | 一个 16 位整数，指定存储在 EncoderParameter 对象中的值。必须为非负数。 |

### 另请参阅

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long) {#constructor_11}

使用指定的 Encoder 对象和一个 64 位整数初始化 [`EncoderParameter`](../) 类的新实例。将 ValueType 属性设置为 ValueTypeLong（32 位），并将 NumberOfValues 属性设置为 1。

```csharp
public EncoderParameter(Encoder encoder, long value)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 编码器 | Encoder | 一个封装参数类别全局唯一标识符的 Encoder 对象。 |
| value | Int64 | 一个 64 位整数，指定存储在 EncoderParameter 对象中的值。必须为非负数。此参数在存储到 EncoderParameter 对象之前会被转换为 32 位整数。 |

### 另请参阅

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int, int) {#constructor_6}

使用指定的 Encoder 对象和一对 32 位整数初始化 [`EncoderParameter`](../) 类的新实例。这对整数表示一个分数，第一个整数为分子，第二个整数为分母。将 ValueType 属性设置为 ValueTypeRational，并将 NumberOfValues 属性设置为 1。

```csharp
public EncoderParameter(Encoder encoder, int numerator, int denominator)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 编码器 | Encoder | 一个封装参数类别全局唯一标识符的 Encoder 对象。 |
| numerator | Int32 | 一个 32 位整数，表示分数的分子。必须为非负数。 |
| denominator | Int32 | 一个 32 位整数，表示分数的分母。必须为非负数。 |

### 另请参阅

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long, long) {#constructor_12}

使用指定的 Encoder 对象和一对 64 位整数初始化 [`EncoderParameter`](../) 类的新实例。这对整数表示一个整数范围，第一个整数为范围内的最小值，第二个整数为范围内的最大值。将 ValueType 属性设置为 ValueTypeLongRange，并将 NumberOfValues 属性设置为 1。

```csharp
public EncoderParameter(Encoder encoder, long rangebegin, long rangeend)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 编码器 | Encoder | 一个封装参数类别全局唯一标识符的 Encoder 对象。 |
| rangebegin | Int64 | 一个 64 位整数，表示整数范围内的最小值。必须为非负数。此参数在存储到 EncoderParameter 对象之前会被转换为 32 位整数。 |
| rangeend | Int64 | 一个 64 位整数，表示整数范围内的最大值。必须为非负数。此参数在存储到 EncoderParameter 对象之前会被转换为 32 位整数。 |

### 另请参阅

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int, int, int, int) {#constructor_8}

使用指定的 Encoder 对象和四个 32 位整数初始化 [`EncoderParameter`](../) 类的新实例。这四个整数表示一个分数范围。前两个整数表示范围内的最小分数，后两个整数表示范围内的最大分数。将 ValueType 属性设置为 ValueTypeRationalRange，并将 NumberOfValues 属性设置为 1。

```csharp
public EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, 
    int demoninator2)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 编码器 | Encoder | 一个封装参数类别全局唯一标识符的 Encoder 对象。 |
| numerator1 | Int32 | 一个 32 位整数，表示范围内最小分数的分子。必须为非负数。 |
| demoninator1 | Int32 | 一个 32 位整数，表示范围内最小分数的分母。必须为非负数。 |
| numerator2 | Int32 | 一个 32 位整数，表示范围内最大分数的分子。必须为非负数。 |
| demoninator2 | Int32 | 一个 32 位整数，表示范围内最大分数的分母。必须为非负数。 |

### 另请参阅

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, string) {#constructor_15}

使用指定的 Encoder 对象和字符字符串初始化 [`EncoderParameter`](../) 类的新实例。该字符串在存储到 EncoderParameter 对象之前会被转换为以空字符结尾的 ASCII 字符串。将 ValueType 属性设置为 ValueTypeAscii，并将 NumberOfValues 属性设置为包括 NULL 终止符在内的 ASCII 字符串长度。

```csharp
public EncoderParameter(Encoder encoder, string value)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 编码器 | Encoder | 一个封装参数类别全局唯一标识符的 Encoder 对象。 |
| value | 字符串 | 一个字符串，指定存储在 EncoderParameter 对象中的值。 |

### 另请参阅

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, byte[]) {#constructor_2}

使用指定的 Encoder 对象和一个无符号 8 位整数数组初始化 [`EncoderParameter`](../) 类的新实例。将 ValueType 属性设置为 ValueTypeByte，并将 NumberOfValues 属性设置为数组中元素的数量。

```csharp
public EncoderParameter(Encoder encoder, byte[] value)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 编码器 | Encoder | 一个封装参数类别全局唯一标识符的 Encoder 对象。 |
| value | Byte[] | 一个 8 位无符号整数数组，用于指定存储在 EncoderParameter 对象中的值。 |

### 另请参阅

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, byte[], bool) {#constructor_3}

使用指定的 Encoder 对象和字节数组初始化一个新的 [`EncoderParameter`](../) 类实例。将 ValueType 属性设置为 ValueTypeUndefined 或 ValueTypeByte，并将 NumberOfValues 属性设置为数组中元素的数量。

```csharp
public EncoderParameter(Encoder encoder, byte[] value, bool undefined)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 编码器 | Encoder | 一个封装参数类别全局唯一标识符的 Encoder 对象。 |
| value | Byte[] | 一个字节数组，用于指定存储在 EncoderParameter 对象中的值。 |
| 未定义 | Boolean | 如果为 true，则将 ValueType 属性设置为 ValueTypeUndefined；否则，将 ValueType 属性设置为 ValueTypeByte。 |

### 另请参阅

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, short[]) {#constructor_5}

使用指定的 Encoder 对象和 16 位整数数组初始化一个新的 [`EncoderParameter`](../) 类实例。将 ValueType 属性设置为 ValueTypeShort，并将 NumberOfValues 属性设置为数组中元素的数量。

```csharp
public EncoderParameter(Encoder encoder, short[] value)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 编码器 | Encoder | 一个封装参数类别全局唯一标识符的 Encoder 对象。 |
| value | Int16[] | 一个 16 位整数数组，用于指定存储在 EncoderParameter 对象中的值。数组中的整数必须为非负数。 |

### 另请参阅

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long[]) {#constructor_13}

使用指定的 Encoder 对象和 64 位整数数组初始化一个新的 [`EncoderParameter`](../) 类实例。将 ValueType 属性设置为 ValueTypeLong（32 位），并将 NumberOfValues 属性设置为数组中元素的数量。

```csharp
public EncoderParameter(Encoder encoder, long[] value)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 编码器 | Encoder | 一个封装参数类别全局唯一标识符的 Encoder 对象。 |
| value | Int64[] | 一个 64 位整数数组，用于指定存储在 EncoderParameter 对象中的值。数组中的整数必须为非负数。64 位整数在存储到 EncoderParameter 对象之前会被转换为 32 位整数。 |

### 另请参阅

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int[], int[]) {#constructor_9}

使用指定的 Encoder 对象和两个 32 位整数数组初始化一个新的 [`EncoderParameter`](../) 类实例。这两个数组表示一个分数数组。将 ValueType 属性设置为 ValueTypeRational，并将 NumberOfValues 属性设置为 *numerator* 数组中的元素数量，该数量必须与 *denominator* 数组中的元素数量相同。

```csharp
public EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 编码器 | Encoder | 一个封装参数类别全局唯一标识符的 Encoder 对象。 |
| numerator | Int32[] | 一个 32 位整数数组，用于指定分数的分子。数组中的整数必须为非负数。 |
| denominator | Int32[] | 一个 32 位整数数组，用于指定分数的分母。数组中的整数必须为非负数。给定索引的分母与同一索引的分子配对。 |

### 另请参阅

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long[], long[]) {#constructor_14}

使用指定的 Encoder 对象和两个 64 位整数数组初始化一个新的 [`EncoderParameter`](../) 类实例。这两个数组表示一个整数范围数组。将 ValueType 属性设置为 ValueTypeLongRange，并将 NumberOfValues 属性设置为 *rangebegin* 数组中的元素数量，该数量必须与 *rangeend* 数组中的元素数量相同。

```csharp
public EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 编码器 | Encoder | 一个封装参数类别全局唯一标识符的 Encoder 对象。 |
| rangebegin | Int64[] | 一个 64 位整数数组，用于指定整数范围的最小值。数组中的整数必须为非负数。64 位整数在存储到 EncoderParameter 对象之前会被转换为 32 位整数。 |
| rangeend | Int64[] | 一个 64 位整数数组，用于指定整数范围的最大值。数组中的整数必须为非负数。64 位整数在存储到 EncoderParameters 对象之前会被转换为 32 位整数。给定索引的最大值与同一索引的最小值配对。 |

### 另请参阅

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int[], int[], int[], int[]) {#constructor_10}

使用指定的 Encoder 对象和四个 32 位整数数组初始化一个新的 [`EncoderParameter`](../) 类实例。这四个数组表示一个有理数范围数组。有理数范围是从最小分数值到最大分数值的所有分数的集合。将 ValueType 属性设置为 ValueTypeRationalRange，并将 NumberOfValues 属性设置为 *numerator1* 数组中的元素数量，该数量必须与其他三个数组中的元素数量相同。

```csharp
public EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, 
    int[] denominator2)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 编码器 | Encoder | 一个封装参数类别全局唯一标识符的 Encoder 对象。 |
| numerator1 | Int32[] | 一个 32 位整数数组，用于指定范围最小值的分子。数组中的整数必须为非负数。 |
| denominator1 | Int32[] | 一个 32 位整数数组，用于指定范围最小值的分母。数组中的整数必须为非负数。 |
| numerator2 | Int32[] | 一个 32 位整数数组，用于指定范围最大值的分子。数组中的整数必须为非负数。 |
| denominator2 | Int32[] | 一个 32 位整数数组，用于指定范围最大值的分母。数组中的整数必须为非负数。 |

### 另请参阅

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int, int, int) {#constructor_7}

使用指定的 Encoder 对象和三个整数（指定值的数量、值的数据类型以及指向存储在 EncoderParameter 对象中的值的指针）初始化一个新的 [`EncoderParameter`](../) 类实例。

```csharp
public EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 编码器 | Encoder | 一个封装参数类别全局唯一标识符的 Encoder 对象。 |
| numberOfValues | Int32 | 一个整数，用于指定存储在 EncoderParameter 对象中的值的数量。NumberOfValues 属性被设置为该值。 |
| 类型 | Int32 | EncoderParameterValueType 枚举的成员，指定存储在 EncoderParameter 对象中的值的数据类型。Type 和 ValueType 属性被设置为此值。 |
| value | Int32 | 指向由 *type* 参数指定类型的值数组的指针。 |

### 另请参阅

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)


