---
title: "EncoderParameter"
second_title: "Aspose.Drawing for Java API 参考"
description: "用于向图像编码器传递单个值或值数组。"
type: docs
weight: 20
url: /zh/java/com.aspose.drawing.imaging/encoderparameter/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable
```
public final class EncoderParameter implements System.IDisposable
```

用于向图像编码器传递一个值或一组值。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [EncoderParameter(Encoder encoder, byte value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-) | 使用指定的 `Encoder`（[.getEncoder](../../null/\\#getEncoder)/[.setEncoder(Encoder)](../../null/\\#setEncoder-Encoder-)）对象和一个无符号 8 位整数，初始化一个新的 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类实例。 |
| [EncoderParameter(Encoder encoder, byte value, boolean undefined)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-boolean-) | 使用指定的 `Encoder`（[.getEncoder](../../null/\\#getEncoder)/[.setEncoder(Encoder)](../../null/\\#setEncoder-Encoder-)）对象和一个 8 位值，初始化一个新的 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类实例。 |
| [EncoderParameter(Encoder encoder, short value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-short-) | 使用指定的 `Encoder`（[.getEncoder](../../null/\\#getEncoder)/[.setEncoder(Encoder)](../../null/\\#setEncoder-Encoder-)）对象和一个 16 位整数，初始化一个新的 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类实例。 |
| [EncoderParameter(Encoder encoder, long value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-) | 使用指定的 `Encoder`（[.getEncoder](../../null/\\#getEncoder)/[.setEncoder(Encoder)](../../null/\\#setEncoder-Encoder-)）对象和一个 64 位整数，初始化一个新的 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类实例。 |
| [EncoderParameter(Encoder encoder, int numerator, int denominator)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-) | 使用指定的 \\{@link \\#\\#System\\} 对象和一对 32 位整数，初始化一个新的 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类实例。 |
| [EncoderParameter(Encoder encoder, long rangebegin, long rangeend)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-long-) | 使用指定的 `Encoder`（[.getEncoder](../../null/\\#getEncoder)/[.setEncoder(Encoder)](../../null/\\#setEncoder-Encoder-)）对象和一对 64 位整数，初始化一个新的 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类实例。 |
| [EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-int-) | 使用指定的 `Encoder`（[.getEncoder](../../null/\\#getEncoder)/[.setEncoder(Encoder)](../../null/\\#setEncoder-Encoder-)）对象和四个 32 位整数，初始化一个新的 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类实例。 |
| [EncoderParameter(Encoder encoder, String value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-java.lang.String-) | 使用指定的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象和字符字符串，初始化 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类的新实例。 |
| [EncoderParameter(Encoder encoder, byte[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---) | 使用指定的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象和无符号 8 位整数数组，初始化 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类的新实例。 |
| [EncoderParameter(Encoder encoder, byte[] value, boolean undefined)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---boolean-) | 使用指定的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象和字节数组，初始化 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类的新实例。 |
| [EncoderParameter(Encoder encoder, short[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-short---) | 使用指定的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象和 16 位整数数组，初始化 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类的新实例。 |
| [EncoderParameter(Encoder encoder, long[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---) | 使用指定的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象和 64 位整数数组，初始化 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类的新实例。 |
| [EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---) | 使用指定的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象和两个 32 位整数数组，初始化 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类的新实例。 |
| [EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---long---) | 使用指定的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象和两个 64 位整数数组，初始化 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类的新实例。 |
| [EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---int---int---) | 使用指定的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象和四个 32 位整数数组，初始化 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类的新实例。 |
| [EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-) | 使用指定的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象和三个整数（指定值的数量、值的数据类型以及指向存储在 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象中的值的指针），初始化该类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [getEncoder()](#getEncoder--) | 获取或设置与此 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象关联的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象。 |
| [setEncoder(Encoder value)](#setEncoder-com.aspose.drawing.imaging.Encoder-) | 获取或设置与此 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象关联的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象。 |
| [getNumberOfValues()](#getNumberOfValues--) | 获取存储在此 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象中的值数组的元素数量。 |
| [dispose()](#dispose--) | 释放此 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象使用的所有资源。 |
### EncoderParameter(Encoder encoder, byte value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-}
```
public EncoderParameter(Encoder encoder, byte value)
```


使用指定的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象和一个无符号 8 位整数，初始化 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类的新实例。将 `EncoderParameter.ValueType` 属性设置为 `EncoderParameterValueType.ValueTypeByte`，并将 `EncoderParameter.NumberOfValues` 属性设置为 1。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 一个封装参数类别全局唯一标识符的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象。 |
| value | byte | 一个指定存储在 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象中的值的 8 位无符号整数。 |

### EncoderParameter(Encoder encoder, byte value, boolean undefined) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-boolean-}
```
public EncoderParameter(Encoder encoder, byte value, boolean undefined)
```


使用指定的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象和一个 8 位值，初始化 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类的新实例。将 `EncoderParameter.ValueType` 属性设置为 `EncoderParameterValueType.ValueTypeUndefined` 或 `EncoderParameterValueType.ValueTypeByte`，并将 `EncoderParameter.NumberOfValues` 属性设置为 1。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 一个封装参数类别全局唯一标识符的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象。 |
| value | byte | 一个指定存储在 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象中的值的字节。 |
| 未定义 | boolean | 如果为 true，则将 `EncoderParameter.ValueType` 属性设置为 `EncoderParameterValueType.ValueTypeUndefined`；否则，将 `EncoderParameter.ValueType` 属性设置为 `EncoderParameterValueType.ValueTypeByte`。 |

### EncoderParameter(Encoder encoder, short value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-short-}
```
public EncoderParameter(Encoder encoder, short value)
```


使用指定的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象和一个 16 位整数，初始化 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类的新实例。将 `EncoderParameter.ValueType` 属性设置为 `EncoderParameterValueType.ValueTypeShort`，并将 `EncoderParameter.NumberOfValues` 属性设置为 1。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 一个封装参数类别全局唯一标识符的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象。 |
| value | short | 一个指定存储在 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象中的值的 16 位整数。必须为非负数。 |

### EncoderParameter(Encoder encoder, long value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-}
```
public EncoderParameter(Encoder encoder, long value)
```


使用指定的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象和一个 64 位整数，初始化 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类的新实例。将 `EncoderParameter.ValueType` 属性设置为 `EncoderParameterValueType.ValueTypeLong`（32 位），并将 `EncoderParameter.NumberOfValues` 属性设置为 1。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 一个封装参数类别全局唯一标识符的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象。 |
| value | long | 一个 64 位整数，指定存储在 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象中的值。必须为非负数。此参数在存储到 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象之前会被转换为 32 位整数。 |

### EncoderParameter(Encoder encoder, int numerator, int denominator) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-}
```
public EncoderParameter(Encoder encoder, int numerator, int denominator)
```


使用指定的 \{@link \#\#System\} 对象和一对 32 位整数初始化 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类的新实例。这对整数表示一个分数，第一个整数为分子，第二个整数为分母。将 `EncoderParameter.ValueType` 属性设置为 `EncoderParameterValueType.ValueTypeRational`，并将 `EncoderParameter.NumberOfValues` 属性设置为 1。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 一个封装参数类别全局唯一标识符的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象。 |
| 分子 | int | 一个 32 位整数，表示分数的分子。必须为非负数。 |
| 分母 | int | 一个 32 位整数，表示分数的分母。必须为非负数。 |

### EncoderParameter(Encoder encoder, long rangebegin, long rangeend) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-long-}
```
public EncoderParameter(Encoder encoder, long rangebegin, long rangeend)
```


使用指定的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象和一对 64 位整数初始化 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类的新实例。这对整数表示一个整数范围，第一个整数为范围内的最小值，第二个整数为范围内的最大值。将 `EncoderParameter.ValueType` 属性设置为 `EncoderParameterValueType.ValueTypeLongRange`，并将 `P:EncoderParameter.NumberOfValues` 属性设置为 1。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 一个封装参数类别全局唯一标识符的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象。 |
| rangebegin | long | 一个 64 位整数，表示整数范围中的最小值。必须为非负数。此参数在存储到 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象之前会被转换为 32 位整数。 |
| rangeend | long | 一个 64 位整数，表示整数范围中的最大值。必须为非负数。此参数在存储到 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象之前会被转换为 32 位整数。 |

### EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-int-}
```
public EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2)
```


使用指定的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象和四个 32 位整数初始化 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类的新实例。这四个整数表示一个分数范围。前两个整数表示范围内的最小分数，后两个整数表示范围内的最大分数。将 `P:EncoderParameter.ValueType` 属性设置为 `EncoderParameterValueType.ValueTypeRationalRange`，并将 `P:EncoderParameter.NumberOfValues` 属性设置为 1。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 一个封装参数类别全局唯一标识符的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象。 |
| 分子1 | int | 一个 32 位整数，表示范围内最小分数的分子。必须为非负数。 |
| demoninator1 | int | 一个 32 位整数，表示范围内最小分数的分母。必须为非负数。 |
| 分子2 | int | 一个 32 位整数，表示范围内最大分数的分子。必须为非负数。 |
| demoninator2 | int | 一个 32 位整数，表示范围内最大分数的分母。必须为非负数。 |

### EncoderParameter(Encoder encoder, String value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-java.lang.String-}
```
public EncoderParameter(Encoder encoder, String value)
```


使用指定的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象和字符字符串初始化 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类的新实例。该字符串在存储到 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象之前会被转换为以空字符结尾的 ASCII 字符串。将 `P:EncoderParameter.ValueType` 属性设置为 `EncoderParameterValueType.ValueTypeAscii`，并将 `P:EncoderParameter.NumberOfValues` 属性设置为包括 NULL 终止符在内的 ASCII 字符串长度。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 一个封装参数类别全局唯一标识符的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象。 |
| value | java.lang.String | 一个字符串，指定存储在 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象中的值。 |

### EncoderParameter(Encoder encoder, byte[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---}
```
public EncoderParameter(Encoder encoder, byte[] value)
```


使用指定的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象和一个无符号 8 位整数数组初始化 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类的新实例。将 `P:EncoderParameter.ValueType` 属性设置为 `EncoderParameterValueType.ValueTypeByte`，并将 `P:EncoderParameter.NumberOfValues` 属性设置为数组中的元素数量。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 一个封装参数类别全局唯一标识符的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象。 |
| value | byte[] | 一个 8 位无符号整数数组，指定存储在 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象中的值。 |

### EncoderParameter(Encoder encoder, byte[] value, boolean undefined) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---boolean-}
```
public EncoderParameter(Encoder encoder, byte[] value, boolean undefined)
```


使用指定的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象和一个字节数组初始化 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类的新实例。将 `P:EncoderParameter.ValueType` 属性设置为 `EncoderParameterValueType.ValueTypeUndefined` 或 `EncoderParameterValueType.ValueTypeByte`，并将 `P:EncoderParameter.NumberOfValues` 属性设置为数组中的元素数量。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 一个封装参数类别全局唯一标识符的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象。 |
| value | byte[] | 一个字节数组，指定存储在 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象中的值。 |
| 未定义 | boolean | 如果为 true，则 `P:EncoderParameter.ValueType` 属性被设置为 `EncoderParameterValueType.ValueTypeUndefined`；否则，`P:EncoderParameter.ValueType` 属性被设置为 `EncoderParameterValueType.ValueTypeByte`。 |

### EncoderParameter(Encoder encoder, short[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-short---}
```
public EncoderParameter(Encoder encoder, short[] value)
```


初始化一个新的 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类实例，使用指定的 `Encoder`([.getEncoder](../../null/\\#getEncoder)/[.setEncoder(Encoder)](../../null/\\#setEncoder-Encoder-)) 对象和一个 16 位整数数组。将 `P:EncoderParameter.ValueType` 属性设置为 `EncoderParameterValueType.ValueTypeShort`，并将 `P:EncoderParameter.NumberOfValues` 属性设置为数组中元素的数量。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 一个封装参数类别全局唯一标识符的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象。 |
| value | short[] | 一个 16 位整数数组，指定存储在 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象中的值。数组中的整数必须为非负数。 |

### EncoderParameter(Encoder encoder, long[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---}
```
public EncoderParameter(Encoder encoder, long[] value)
```


初始化一个新的 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类实例，使用指定的 `Encoder`([.getEncoder](../../null/\\#getEncoder)/[.setEncoder(Encoder)](../../null/\\#setEncoder-Encoder-)) 对象和一个 64 位整数数组。将 `P:EncoderParameter.ValueType` 属性设置为 `EncoderParameterValueType.ValueTypeLong`（32 位），并将 `P:EncoderParameter.NumberOfValues` 属性设置为数组中元素的数量。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 一个封装参数类别全局唯一标识符的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象。 |
| value | long[] | 一个 64 位整数数组，指定存储在 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象中的值。数组中的整数必须为非负数。64 位整数在存储到 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象之前会被转换为 32 位整数。 |

### EncoderParameter(Encoder encoder, int[] numerator, int[] denominator) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---}
```
public EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)
```


初始化一个新的 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类实例，使用指定的 `Encoder`([.getEncoder](../../null/\\#getEncoder)/[.setEncoder(Encoder)](../../null/\\#setEncoder-Encoder-)) 对象和两个 32 位整数数组。这两个数组表示分数数组。将 `P:EncoderParameter.ValueType` 属性设置为 `EncoderParameterValueType.ValueTypeRational`，并将 `P:EncoderParameter.NumberOfValues` 属性设置为 `numerator` 数组中的元素数量，该数量必须与 `denominator` 数组中的元素数量相同。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 一个封装参数类别全局唯一标识符的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象。 |
| 分子 | int[] | 一个 32 位整数数组，指定分数的分子。数组中的整数必须为非负数。 |
| 分母 | int[] | 一个 32 位整数数组，指定分数的分母。数组中的整数必须为非负数。给定索引的分母与同一索引的分子配对。 |

### EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---long---}
```
public EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)
```


初始化一个新的 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类实例，使用指定的 `Encoder`([.getEncoder](../../null/\\#getEncoder)/[.setEncoder(Encoder)](../../null/\\#setEncoder-Encoder-)) 对象和两个 64 位整数数组。这两个数组表示整数范围数组。将 `P:EncoderParameter.ValueType` 属性设置为 `EncoderParameterValueType.ValueTypeLongRange`，并将 `P:EncoderParameter.NumberOfValues` 属性设置为 `rangebegin` 数组中的元素数量，该数量必须与 `rangeend` 数组中的元素数量相同。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 一个封装参数类别全局唯一标识符的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象。 |
| rangebegin | long[] | 一个 64 位整数数组，指定整数范围的最小值。数组中的整数必须为非负数。64 位整数在存储到 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象之前会被转换为 32 位整数。 |
| rangeend | long[] | 一个 64 位整数数组，指定整数范围的最大值。数组中的整数必须为非负数。64 位整数在存储到 [EncoderParameters](../../com.aspose.drawing.imaging/encoderparameters) 对象之前会被转换为 32 位整数。给定索引的最大值与同一索引的最小值配对。 |

### EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---int---int---}
```
public EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2)
```


初始化一个新的 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 类实例，使用指定的 `Encoder`([.getEncoder](../../null/\\#getEncoder)/[.setEncoder(Encoder)](../../null/\\#setEncoder-Encoder-)) 对象和四个 32 位整数数组。这四个数组表示有理数范围数组。有理数范围是从最小分数值到最大分数值的所有分数的集合。将 `P:EncoderParameter.ValueType` 属性设置为 `EncoderParameterValueType.ValueTypeRationalRange`，并将 `P:EncoderParameter.NumberOfValues` 属性设置为 `numerator1` 数组中的元素数量，该数量必须与其他三个数组的元素数量相同。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 一个封装参数类别全局唯一标识符的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象。 |
| 分子1 | int[] | 一个 32 位整数数组，指定范围最小值的分子。数组中的整数必须为非负数。 |
| denominator1 | int[] | 一个 32 位整数数组，指定范围最小值的分母。数组中的整数必须为非负数。 |
| 分子2 | int[] | 一个 32 位整数数组，指定范围最大值的分子。数组中的整数必须为非负数。 |
| denominator2 | int[] | 一个 32 位整数数组，指定范围最大值的分母。数组中的整数必须为非负数。 |

### EncoderParameter(Encoder encoder, int numberOfValues, int type, int value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-}
```
public EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)
```


使用指定的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象和三个整数（指定值的数量、值的数据类型以及指向存储在 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象中的值的指针），初始化该类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | 一个封装参数类别全局唯一标识符的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象。 |
| numberOfValues | int | 一个整数，指定存储在 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象中的值的数量。`P:EncoderParameter.NumberOfValues` 属性被设置为该值。 |
| type | int | `EncoderParameterValueType` 枚举的成员，指定存储在 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象中的值的数据类型。Type 和 `P:EncoderParameter.ValueType` 属性被设置为该值。 |
| value | int | 一个指向由 `type` 参数指定类型的值数组的指针。 |

### getEncoder() {#getEncoder--}
```
public Encoder getEncoder()
```


获取或设置与此 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象关联的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象。该 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象封装了全局唯一标识符 (GUID)，用于指定存储在此 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象中的参数的类别（例如 `Encoder.Quality`、`Encoder.ColorDepth` 或 `Encoder.Compression`）。

**Returns:**
[Encoder](../../com.aspose.drawing.imaging/encoder)
### setEncoder(Encoder value) {#setEncoder-com.aspose.drawing.imaging.Encoder-}
```
public void setEncoder(Encoder value)
```


获取或设置与此 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象关联的 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象。该 `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) 对象封装了全局唯一标识符 (GUID)，用于指定存储在此 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象中的参数的类别（例如 `Encoder.Quality`、`Encoder.ColorDepth` 或 `Encoder.Compression`）。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [Encoder](../../com.aspose.drawing.imaging/encoder) |  |

### getNumberOfValues() {#getNumberOfValues--}
```
public int getNumberOfValues()
```


获取存储在此 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象中的值数组的元素数量。

**Returns:**
int
### dispose() {#dispose--}
```
public void dispose()
```


释放此 [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) 对象使用的所有资源。

