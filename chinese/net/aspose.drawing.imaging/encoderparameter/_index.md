---
title: "类 EncoderParameter"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Imaging.EncoderParameter 类。用于向图像编码器传递单个值或值数组"
type: docs
weight: 670
url: /zh/net/aspose.drawing.imaging/encoderparameter/
---
## EncoderParameter class

用于向图像编码器传递一个值或一组值。

```csharp
public sealed class EncoderParameter : IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [EncoderParameter](encoderparameter/#constructor)(Encoder, byte) | 初始化 `EncoderParameter` 类的新实例，使用指定的 Encoder 对象和一个无符号 8 位整数。将 ValueType 属性设置为 ValueTypeByte，并将 NumberOfValues 属性设置为 1。 |
| [EncoderParameter](encoderparameter/#constructor_2)(Encoder, byte[]) | 初始化 `EncoderParameter` 类的新实例，使用指定的 Encoder 对象和一个无符号 8 位整数数组。将 ValueType 属性设置为 ValueTypeByte，并将 NumberOfValues 属性设置为数组中的元素数量。 |
| [EncoderParameter](encoderparameter/#constructor_11)(Encoder, long) | 初始化 `EncoderParameter` 类的新实例，使用指定的 Encoder 对象和一个 64 位整数。将 ValueType 属性设置为 ValueTypeLong（32 位），并将 NumberOfValues 属性设置为 1。 |
| [EncoderParameter](encoderparameter/#constructor_13)(Encoder, long[]) | 初始化 `EncoderParameter` 类的新实例，使用指定的 Encoder 对象和一个 64 位整数数组。将 ValueType 属性设置为 ValueTypeLong（32 位），并将 NumberOfValues 属性设置为数组中的元素数量。 |
| [EncoderParameter](encoderparameter/#constructor_4)(Encoder, short) | 初始化 `EncoderParameter` 类的新实例，使用指定的 Encoder 对象和一个 16 位整数。将 ValueType 属性设置为 ValueTypeShort，并将 NumberOfValues 属性设置为 1。 |
| [EncoderParameter](encoderparameter/#constructor_5)(Encoder, short[]) | 初始化 `EncoderParameter` 类的新实例，使用指定的 Encoder 对象和一个 16 位整数数组。将 ValueType 属性设置为 ValueTypeShort，并将 NumberOfValues 属性设置为数组中的元素数量。 |
| [EncoderParameter](encoderparameter/#constructor_15)(Encoder, string) | 初始化 `EncoderParameter` 类的新实例，使用指定的 Encoder 对象和一个字符字符串。该字符串在存入 EncoderParameter 对象之前会被转换为以空字符结尾的 ASCII 字符串。将 ValueType 属性设置为 ValueTypeAscii，并将 NumberOfValues 属性设置为 ASCII 字符串的长度（包括 NULL 终止符）。 |
| [EncoderParameter](encoderparameter/#constructor_1)(Encoder, byte, bool) | 初始化 `EncoderParameter` 类的新实例，使用指定的 Encoder 对象和一个 8 位值。将 ValueType 属性设置为 ValueTypeUndefined 或 ValueTypeByte，并将 NumberOfValues 属性设置为 1。 |
| [EncoderParameter](encoderparameter/#constructor_3)(Encoder, byte[], bool) | 初始化 `EncoderParameter` 类的新实例，使用指定的 Encoder 对象和一个字节数组。将 ValueType 属性设置为 ValueTypeUndefined 或 ValueTypeByte，并将 NumberOfValues 属性设置为数组中的元素数量。 |
| [EncoderParameter](encoderparameter/#constructor_6)(Encoder, int, int) | 初始化 `EncoderParameter` 类的新实例，使用指定的 Encoder 对象和一对 32 位整数。这对整数表示一个分数，第一个整数为分子，第二个整数为分母。将 ValueType 属性设置为 ValueTypeRational，并将 NumberOfValues 属性设置为 1。 |
| [EncoderParameter](encoderparameter/#constructor_9)(Encoder, int[], int[]) | 初始化 `EncoderParameter` 类的新实例，使用指定的 Encoder 对象和两个 32 位整数数组。这两个数组表示一组分数。将 ValueType 属性设置为 ValueTypeRational，并将 NumberOfValues 属性设置为 *numerator* 数组中的元素数量，该数量必须与 *denominator* 数组中的元素数量相同。 |
| [EncoderParameter](encoderparameter/#constructor_12)(Encoder, long, long) | 初始化 `EncoderParameter` 类的新实例，使用指定的 Encoder 对象和一对 64 位整数。这对整数表示一个整数范围，第一个整数为范围内的最小值，第二个整数为范围内的最大值。将 ValueType 属性设置为 ValueTypeLongRange，并将 NumberOfValues 属性设置为 1。 |
| [EncoderParameter](encoderparameter/#constructor_14)(Encoder, long[], long[]) | 初始化 `EncoderParameter` 类的新实例，使用指定的 Encoder 对象和两个 64 位整数数组。这两个数组表示一组整数范围。将 ValueType 属性设置为 ValueTypeLongRange，并将 NumberOfValues 属性设置为 *rangebegin* 数组中的元素数量，该数量必须与 *rangeend* 数组中的元素数量相同。 |
| [EncoderParameter](encoderparameter/#constructor_7)(Encoder, int, int, int) | 初始化 `EncoderParameter` 类的新实例，使用指定的 Encoder 对象和三个整数，这三个整数分别指定值的数量、值的数据类型以及指向存储在 EncoderParameter 对象中的值的指针。 |
| [EncoderParameter](encoderparameter/#constructor_8)(Encoder, int, int, int, int) | 初始化 `EncoderParameter` 类的新实例，使用指定的 Encoder 对象和四个 32 位整数。这四个整数表示一个分数范围。前两个整数为范围内的最小分数，后两个整数为范围内的最大分数。将 ValueType 属性设置为 ValueTypeRationalRange，并将 NumberOfValues 属性设置为 1。 |
| [EncoderParameter](encoderparameter/#constructor_10)(Encoder, int[], int[], int[], int[]) | 初始化 `EncoderParameter` 类的新实例，使用指定的 Encoder 对象和四个 32 位整数数组。这四个数组表示一组有理数范围。有理数范围是从最小分数值到最大分数值的所有分数的集合。将 ValueType 属性设置为 ValueTypeRationalRange，并将 NumberOfValues 属性设置为 *numerator1* 数组中的元素数量，该数量必须与另外三个数组中的元素数量相同。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Encoder](../../aspose.drawing.imaging/encoderparameter/encoder/) { get; set; } | 获取或设置与此 EncoderParameter 对象关联的 Encoder 对象。该 Encoder 对象封装了全局唯一标识符 (GUID)，用于指定存储在此 EncoderParameter 对象中的参数的类别（例如 Quality、ColorDepth 或 Compression）。 |
| [NumberOfValues](../../aspose.drawing.imaging/encoderparameter/numberofvalues/) { get; } | 获取存储在此 EncoderParameter 对象中的值数组的元素数量。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Dispose](../../aspose.drawing.imaging/encoderparameter/dispose/)() | 释放此 EncoderParameter 对象使用的所有资源。 |

### 另请参阅

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


