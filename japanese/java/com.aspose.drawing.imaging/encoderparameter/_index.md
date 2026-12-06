---
title: "EncoderParameter"
second_title: "Aspose.Drawing for Java API リファレンス"
description: "画像エンコーダーに値または値の配列を渡すために使用されます。"
type: docs
weight: 20
url: /ja/java/com.aspose.drawing.imaging/encoderparameter/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable
```
public final class EncoderParameter implements System.IDisposable
```

画像エンコーダーに値または値の配列を渡すために使用されます。
## コンストラクタ

| コンストラクタ | 説明 |
| --- | --- |
| [EncoderParameter(Encoder encoder, byte value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-) | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと 1 つの符号なし 8 ビット整数を使用します。 |
| [EncoderParameter(Encoder encoder, byte value, boolean undefined)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-boolean-) | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと 1 つの 8 ビット値を使用します。 |
| [EncoderParameter(Encoder encoder, short value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-short-) | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと 1 つの、16 ビット整数を使用します。 |
| [EncoderParameter(Encoder encoder, long value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-) | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと 1 つの 64 ビット整数を使用します。 |
| [EncoderParameter(Encoder encoder, int numerator, int denominator)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-) | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。指定された \{@link \#\#System\} オブジェクトと 32 ビット整数のペアを使用します。 |
| [EncoderParameter(Encoder encoder, long rangebegin, long rangeend)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-long-) | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと 64 ビット整数のペアを使用します。 |
| [EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-int-) | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと 4 つの 32 ビット整数を使用します。 |
| [EncoderParameter(Encoder encoder, String value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-java.lang.String-) | 指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと文字列を使用して、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。 |
| [EncoderParameter(Encoder encoder, byte[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---) | 指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと符号なし 8 ビット整数の配列を使用して、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。 |
| [EncoderParameter(Encoder encoder, byte[] value, boolean undefined)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---boolean-) | 指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトとバイトの配列を使用して、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。 |
| [EncoderParameter(Encoder encoder, short[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-short---) | 指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと 16 ビット整数の配列を使用して、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。 |
| [EncoderParameter(Encoder encoder, long[] value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---) | 指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと 64 ビット整数の配列を使用して、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。 |
| [EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---) | 指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと 32 ビット整数の 2 つの配列を使用して、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。 |
| [EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---long---) | 指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと 64 ビット整数の 2 つの配列を使用して、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。 |
| [EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---int---int---) | 指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと 32 ビット整数の 4 つの配列を使用して、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。 |
| [EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)](#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-) | 指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと、値の数、値のデータ型、および [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納された値へのポインタを指定する 3 つの整数を使用して、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。 |
## メソッド

| メソッド | 説明 |
| --- | --- |
| [getEncoder()](#getEncoder--) | この [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに関連付けられた `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトを取得または設定します。 |
| [setEncoder(Encoder value)](#setEncoder-com.aspose.drawing.imaging.Encoder-) | この [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに関連付けられた `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトを取得または設定します。 |
| [getNumberOfValues()](#getNumberOfValues--) | この [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納された値の配列の要素数を取得します。 |
| [dispose()](#dispose--) | この [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトが使用しているすべてのリソースを解放します。 |
### EncoderParameter(Encoder encoder, byte value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-}
```
public EncoderParameter(Encoder encoder, byte value)
```


指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと 1 つの符号なし 8 ビット整数を使用して、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。`EncoderParameter.ValueType` プロパティを `EncoderParameterValueType.ValueTypeByte` に設定し、`EncoderParameter.NumberOfValues` プロパティを 1 に設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | パラメータカテゴリのグローバルに一意な識別子をカプセル化する `Encoder` オブジェクトです。 |
| value | byte | 8 ビット符号なし整数で、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納された値を指定します。 |

### EncoderParameter(Encoder encoder, byte value, boolean undefined) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte-boolean-}
```
public EncoderParameter(Encoder encoder, byte value, boolean undefined)
```


指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと 1 つの 8 ビット値を使用して、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。`EncoderParameter.ValueType` プロパティを `EncoderParameterValueType.ValueTypeUndefined` または `EncoderParameterValueType.ValueTypeByte` に設定し、`EncoderParameter.NumberOfValues` プロパティを 1 に設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | パラメータカテゴリのグローバルに一意な識別子をカプセル化する `Encoder` オブジェクトです。 |
| value | byte | バイトで、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納された値を指定します。 |
| 未定義 | boolean | true の場合、`EncoderParameter.ValueType` プロパティは `EncoderParameterValueType.ValueTypeUndefined` に設定されます。false の場合、`EncoderParameter.ValueType` プロパティは `EncoderParameterValueType.ValueTypeByte` に設定されます。 |

### EncoderParameter(Encoder encoder, short value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-short-}
```
public EncoderParameter(Encoder encoder, short value)
```


指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと 1 つの 16 ビット整数を使用して、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。`EncoderParameter.ValueType` プロパティを `EncoderParameterValueType.ValueTypeShort` に設定し、`EncoderParameter.NumberOfValues` プロパティを 1 に設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | パラメータカテゴリのグローバルに一意な識別子をカプセル化する `Encoder` オブジェクトです。 |
| value | short | 16 ビット整数で、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納された値を指定します。非負である必要があります。 |

### EncoderParameter(Encoder encoder, long value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-}
```
public EncoderParameter(Encoder encoder, long value)
```


指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと 1 つの 64 ビット整数を使用して、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。`EncoderParameter.ValueType` プロパティを `EncoderParameterValueType.ValueTypeLong`（32 ビット）に設定し、`EncoderParameter.NumberOfValues` プロパティを 1 に設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | パラメータカテゴリのグローバルに一意な識別子をカプセル化する `Encoder` オブジェクトです。 |
| value | long | 64ビット整数で、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納される値を指定します。非負である必要があります。このパラメータは、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納される前に 32 ビット整数に変換されます。 |

### EncoderParameter(Encoder encoder, int numerator, int denominator) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-}
```
public EncoderParameter(Encoder encoder, int numerator, int denominator)
```


指定された \{@link \#\#System\} オブジェクトと 32 ビット整数のペアを使用して、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。この整数のペアは分数を表し、最初の整数が分子、2 番目の整数が分母です。`EncoderParameter.ValueType` プロパティを `EncoderParameterValueType.ValueTypeRational` に設定し、`EncoderParameter.NumberOfValues` プロパティを 1 に設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | パラメータカテゴリのグローバルに一意な識別子をカプセル化する `Encoder` オブジェクトです。 |
| 分子 | int | 分数の分子を表す 32 ビット整数です。非負である必要があります。 |
| 分母 | int | 分数の分母を表す 32 ビット整数です。非負である必要があります。 |

### EncoderParameter(Encoder encoder, long rangebegin, long rangeend) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long-long-}
```
public EncoderParameter(Encoder encoder, long rangebegin, long rangeend)
```


指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと 64 ビット整数のペアを使用して、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。この整数のペアは整数の範囲を表し、最初の整数が範囲内の最小値、2 番目の整数が最大値です。`EncoderParameter.ValueType` プロパティを `EncoderParameterValueType.ValueTypeLongRange` に設定し、`P:EncoderParameter.NumberOfValues` プロパティを 1 に設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | パラメータカテゴリのグローバルに一意な識別子をカプセル化する `Encoder` オブジェクトです。 |
| rangebegin | long | 整数の範囲内で最小の数を表す 64 ビット整数です。非負である必要があります。このパラメータは、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納される前に 32 ビット整数に変換されます。 |
| rangeend | long | 整数の範囲内で最大の数を表す 64 ビット整数です。非負である必要があります。このパラメータは、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納される前に 32 ビット整数に変換されます。 |

### EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-int-}
```
public EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, int demoninator2)
```


指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと 4 つの 32 ビット整数を使用して、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。これら 4 つの整数は分数の範囲を表し、最初の 2 つの整数が範囲内の最小分数、残りの 2 つの整数が最大分数を表します。`P:EncoderParameter.ValueType` プロパティを `EncoderParameterValueType.ValueTypeRationalRange` に設定し、`P:EncoderParameter.NumberOfValues` プロパティを 1 に設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | パラメータカテゴリのグローバルに一意な識別子をカプセル化する `Encoder` オブジェクトです。 |
| numerator1 | int | 範囲内の最小分数の分子を表す 32 ビット整数です。非負である必要があります。 |
| demoninator1 | int | 範囲内の最小分数の分母を表す 32 ビット整数です。非負である必要があります。 |
| numerator2 | int | 範囲内の最大分数の分子を表す 32 ビット整数です。非負である必要があります。 |
| demoninator2 | int | 範囲内の最大分数の分母を表す 32 ビット整数です。非負である必要があります。 |

### EncoderParameter(Encoder encoder, String value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-java.lang.String-}
```
public EncoderParameter(Encoder encoder, String value)
```


指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと文字列を使用して、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。文字列は、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納される前に、NULL 終端の ASCII 文字列に変換されます。`P:EncoderParameter.ValueType` プロパティを `EncoderParameterValueType.ValueTypeAscii` に設定し、`P:EncoderParameter.NumberOfValues` プロパティを NULL 終端文字を含む ASCII 文字列の長さに設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | パラメータカテゴリのグローバルに一意な識別子をカプセル化する `Encoder` オブジェクトです。 |
| value | java.lang.String | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納される値を指定する文字列です。 |

### EncoderParameter(Encoder encoder, byte[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---}
```
public EncoderParameter(Encoder encoder, byte[] value)
```


指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと符号なし 8 ビット整数の配列を使用して、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。`P:EncoderParameter.ValueType` プロパティを `EncoderParameterValueType.ValueTypeByte` に設定し、`P:EncoderParameter.NumberOfValues` プロパティを配列の要素数に設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | パラメータカテゴリのグローバルに一意な識別子をカプセル化する `Encoder` オブジェクトです。 |
| value | byte[] | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納される値を指定する 8 ビット符号なし整数の配列です。 |

### EncoderParameter(Encoder encoder, byte[] value, boolean undefined) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-byte---boolean-}
```
public EncoderParameter(Encoder encoder, byte[] value, boolean undefined)
```


指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトとバイト配列を使用して、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。`P:EncoderParameter.ValueType` プロパティを `EncoderParameterValueType.ValueTypeUndefined` または `EncoderParameterValueType.ValueTypeByte` に設定し、`P:EncoderParameter.NumberOfValues` プロパティを配列の要素数に設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | パラメータカテゴリのグローバルに一意な識別子をカプセル化する `Encoder` オブジェクトです。 |
| value | byte[] | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納される値を指定するバイト配列です。 |
| 未定義 | boolean | true の場合、`P:EncoderParameter.ValueType` プロパティは `EncoderParameterValueType.ValueTypeUndefined` に設定されます。false の場合、`P:EncoderParameter.ValueType` プロパティは `EncoderParameterValueType.ValueTypeByte` に設定されます。 |

### EncoderParameter(Encoder encoder, short[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-short---}
```
public EncoderParameter(Encoder encoder, short[] value)
```


指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと 16 ビット整数の配列で [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。`P:EncoderParameter.ValueType` プロパティを `EncoderParameterValueType.ValueTypeShort` に設定し、`P:EncoderParameter.NumberOfValues` プロパティを配列の要素数に設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | パラメータカテゴリのグローバルに一意な識別子をカプセル化する `Encoder` オブジェクトです。 |
| value | short[] | 配列内の 16 ビット整数は、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納される値を指定します。この配列の整数は負であってはなりません。 |

### EncoderParameter(Encoder encoder, long[] value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---}
```
public EncoderParameter(Encoder encoder, long[] value)
```


指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと 64 ビット整数の配列で [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。`P:EncoderParameter.ValueType` プロパティを `EncoderParameterValueType.ValueTypeLong`（32 ビット）に設定し、`P:EncoderParameter.NumberOfValues` プロパティを配列の要素数に設定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | パラメータカテゴリのグローバルに一意な識別子をカプセル化する `Encoder` オブジェクトです。 |
| value | long[] | 配列内の 64 ビット整数は、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納される値を指定します。この配列の整数は負であってはなりません。64 ビット整数は、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納される前に 32 ビット整数に変換されます。 |

### EncoderParameter(Encoder encoder, int[] numerator, int[] denominator) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---}
```
public EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)
```


指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと 32 ビット整数の 2 つの配列で [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。これら 2 つの配列は分数の配列を表します。`P:EncoderParameter.ValueType` プロパティを `EncoderParameterValueType.ValueTypeRational` に設定し、`P:EncoderParameter.NumberOfValues` プロパティを `numerator` 配列の要素数に設定します。この要素数は `denominator` 配列の要素数と同じでなければなりません。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | パラメータカテゴリのグローバルに一意な識別子をカプセル化する `Encoder` オブジェクトです。 |
| 分子 | int[] | 分数の分子を指定する 32 ビット整数の配列です。この配列の整数は負であってはなりません。 |
| 分母 | int[] | 分数の分母を指定する 32 ビット整数の配列です。この配列の整数は負であってはなりません。特定のインデックスの分母は同じインデックスの分子とペアになります。 |

### EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-long---long---}
```
public EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)
```


指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと 64 ビット整数の 2 つの配列で [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。これら 2 つの配列は整数範囲の配列を表します。`P:EncoderParameter.ValueType` プロパティを `EncoderParameterValueType.ValueTypeLongRange` に設定し、`P:EncoderParameter.NumberOfValues` プロパティを `rangebegin` 配列の要素数に設定します。この要素数は `rangeend` 配列の要素数と同じでなければなりません。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | パラメータカテゴリのグローバルに一意な識別子をカプセル化する `Encoder` オブジェクトです。 |
| rangebegin | long[] | 整数範囲の最小値を指定する 64 ビット整数の配列です。この配列の整数は負であってはなりません。64 ビット整数は、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納される前に 32 ビット整数に変換されます。 |
| rangeend | long[] | 整数範囲の最大値を指定する 64 ビット整数の配列です。この配列の整数は負であってはなりません。64 ビット整数は、[EncoderParameters](../../com.aspose.drawing.imaging/encoderparameters) オブジェクトに格納される前に 32 ビット整数に変換されます。特定のインデックスの最大値は同じインデックスの最小値とペアになります。 |

### EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int---int---int---int---}
```
public EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, int[] denominator2)
```


指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと 32 ビット整数の 4 つの配列で [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。これら 4 つの配列は有理数範囲の配列を表します。有理数範囲は、最小分数値から最大分数値までのすべての分数の集合です。`P:EncoderParameter.ValueType` プロパティを `EncoderParameterValueType.ValueTypeRationalRange` に設定し、`P:EncoderParameter.NumberOfValues` プロパティを `numerator1` 配列の要素数に設定します。この要素数は他の 3 つの配列の要素数と同じでなければなりません。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | パラメータカテゴリのグローバルに一意な識別子をカプセル化する `Encoder` オブジェクトです。 |
| numerator1 | int[] | 範囲の最小値の分子を指定する 32 ビット整数の配列です。この配列の整数は負であってはなりません。 |
| denominator1 | int[] | 範囲の最小値の分母を指定する 32 ビット整数の配列です。この配列の整数は負であってはなりません。 |
| numerator2 | int[] | 範囲の最大値の分子を指定する 32 ビット整数の配列です。この配列の整数は負であってはなりません。 |
| denominator2 | int[] | 範囲の最大値の分母を指定する 32 ビット整数の配列です。この配列の整数は負であってはなりません。 |

### EncoderParameter(Encoder encoder, int numberOfValues, int type, int value) {#EncoderParameter-com.aspose.drawing.imaging.Encoder-int-int-int-}
```
public EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)
```


指定された `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトと、値の数、値のデータ型、および [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納された値へのポインタを指定する 3 つの整数を使用して、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) クラスの新しいインスタンスを初期化します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| encoder | [Encoder](../../com.aspose.drawing.imaging/encoder) | パラメータカテゴリのグローバルに一意な識別子をカプセル化する `Encoder` オブジェクトです。 |
| numberOfValues | int | [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納される値の数を指定する整数です。`P:EncoderParameter.NumberOfValues` プロパティはこの値に設定されます。 |
| type | int | `EncoderParameterValueType` 列挙体のメンバーで、[EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納される値のデータ型を指定します。Type と `P:EncoderParameter.ValueType` プロパティはこの値に設定されます。 |
| value | int | `type` パラメーターで指定された型の値の配列へのポインターです。 |

### getEncoder() {#getEncoder--}
```
public Encoder getEncoder()
```


この [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに関連付けられた `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトを取得または設定します。`Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトは、グローバルに一意な識別子 (GUID) をカプセル化し、（例として `Encoder.Quality`、`Encoder.ColorDepth`、または `Encoder.Compression`）この [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納されているパラメータのカテゴリを指定します。

**Returns:**
[Encoder](../../com.aspose.drawing.imaging/encoder)
### setEncoder(Encoder value) {#setEncoder-com.aspose.drawing.imaging.Encoder-}
```
public void setEncoder(Encoder value)
```


この [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに関連付けられた `Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトを取得または設定します。`Encoder`([.getEncoder](../../null/\#getEncoder)/[.setEncoder(Encoder)](../../null/\#setEncoder-Encoder-)) オブジェクトは、グローバルに一意な識別子 (GUID) をカプセル化し、（例として `Encoder.Quality`、`Encoder.ColorDepth`、または `Encoder.Compression`）この [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納されているパラメータのカテゴリを指定します。

**Parameters:**
| パラメーター | 型 | 説明 |
| --- | --- | --- |
| value | [Encoder](../../com.aspose.drawing.imaging/encoder) |  |

### getNumberOfValues() {#getNumberOfValues--}
```
public int getNumberOfValues()
```


この [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトに格納された値の配列の要素数を取得します。

**Returns:**
int
### dispose() {#dispose--}
```
public void dispose()
```


この [EncoderParameter](../../com.aspose.drawing.imaging/encoderparameter) オブジェクトが使用しているすべてのリソースを解放します。

