---
title: "EncoderParameter.EncoderParameter"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "EncoderParameter コンストラクタ。指定された Encoder オブジェクトと 1 つの符号なし 8 ビット整数で EncoderParameter クラスの新しいインスタンスを初期化します。ValueType プロパティを ValueTypeByte に設定し、NumberOfValues プロパティを 1 に設定します。"
type: docs
weight: 10
url: /ja/net/aspose.drawing.imaging/encoderparameter/encoderparameter/
---
## EncoderParameter(Encoder, byte) {#constructor}

[`EncoderParameter`](../) クラスの新しいインスタンスを、指定された Encoder オブジェクトと 1 つの符号なし 8 ビット整数で初期化します。ValueType プロパティを ValueTypeByte に設定し、NumberOfValues プロパティを 1 に設定します。

```csharp
public EncoderParameter(Encoder encoder, byte value)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| encoder | エンコーダ | パラメータ カテゴリのグローバルに一意な識別子をカプセル化する Encoder オブジェクトです。 |
| 値 | Byte | EncoderParameter オブジェクトに格納される値を指定する 8 ビット符号なし整数です。 |

### 参照

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, byte, bool) {#constructor_1}

指定された Encoder オブジェクトと 1 つの 8 ビット値で [`EncoderParameter`](../) クラスの新しいインスタンスを初期化します。ValueType プロパティを ValueTypeUndefined または ValueTypeByte に設定し、NumberOfValues プロパティを 1 に設定します。

```csharp
public EncoderParameter(Encoder encoder, byte value, bool undefined)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| encoder | エンコーダ | パラメータ カテゴリのグローバルに一意な識別子をカプセル化する Encoder オブジェクトです。 |
| 値 | Byte | EncoderParameter オブジェクトに格納される値を指定するバイトです。 |
| 未定義 | Boolean | true の場合、ValueType プロパティは ValueTypeUndefined に設定されます。false の場合、ValueType プロパティは ValueTypeByte に設定されます。 |

### 参照

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, short) {#constructor_4}

指定された Encoder オブジェクトと 1 つの 16 ビット整数で [`EncoderParameter`](../) クラスの新しいインスタンスを初期化します。ValueType プロパティを ValueTypeShort に設定し、NumberOfValues プロパティを 1 に設定します。

```csharp
public EncoderParameter(Encoder encoder, short value)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| encoder | エンコーダ | パラメータ カテゴリのグローバルに一意な識別子をカプセル化する Encoder オブジェクトです。 |
| 値 | Int16 | EncoderParameter オブジェクトに格納される値を指定する 16 ビット整数です。負の値は許可されません。 |

### 参照

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long) {#constructor_11}

指定された Encoder オブジェクトと 1 つの 64 ビット整数で [`EncoderParameter`](../) クラスの新しいインスタンスを初期化します。ValueType プロパティを ValueTypeLong (32 ビット) に設定し、NumberOfValues プロパティを 1 に設定します。

```csharp
public EncoderParameter(Encoder encoder, long value)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| encoder | エンコーダ | パラメータ カテゴリのグローバルに一意な識別子をカプセル化する Encoder オブジェクトです。 |
| 値 | Int64 | EncoderParameter オブジェクトに格納される値を指定する 64 ビット整数です。負の値は許可されません。このパラメータは EncoderParameter オブジェクトに格納される前に 32 ビット整数に変換されます。 |

### 参照

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int, int) {#constructor_6}

指定された Encoder オブジェクトと 2 つの 32 ビット整数のペアで [`EncoderParameter`](../) クラスの新しいインスタンスを初期化します。この整数のペアは分数を表し、最初の整数が分子、2 番目の整数が分母です。ValueType プロパティを ValueTypeRational に設定し、NumberOfValues プロパティを 1 に設定します。

```csharp
public EncoderParameter(Encoder encoder, int numerator, int denominator)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| encoder | エンコーダ | パラメータ カテゴリのグローバルに一意な識別子をカプセル化する Encoder オブジェクトです。 |
| 分子 | Int32 | 分数の分子を表す 32 ビット整数です。負の値は許可されません。 |
| 分母 | Int32 | 分数の分母を表す 32 ビット整数です。負の値は許可されません。 |

### 参照

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long, long) {#constructor_12}

指定された Encoder オブジェクトと 2 つの 64 ビット整数のペアで [`EncoderParameter`](../) クラスの新しいインスタンスを初期化します。この整数のペアは整数の範囲を表し、最初の整数が範囲内の最小値、2 番目の整数が最大値です。ValueType プロパティを ValueTypeLongRange に設定し、NumberOfValues プロパティを 1 に設定します。

```csharp
public EncoderParameter(Encoder encoder, long rangebegin, long rangeend)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| encoder | エンコーダ | パラメータ カテゴリのグローバルに一意な識別子をカプセル化する Encoder オブジェクトです。 |
| 範囲開始 | Int64 | 整数の範囲内で最小の数を表す 64 ビット整数です。負の値は許可されません。このパラメータは EncoderParameter オブジェクトに格納される前に 32 ビット整数に変換されます。 |
| 範囲終了 | Int64 | 整数の範囲内で最大の数を表す 64 ビット整数です。負の値は許可されません。このパラメータは EncoderParameter オブジェクトに格納される前に 32 ビット整数に変換されます。 |

### 参照

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int, int, int, int) {#constructor_8}

指定された Encoder オブジェクトと 4 つの 32 ビット整数で [`EncoderParameter`](../) クラスの新しいインスタンスを初期化します。これらの 4 つの整数は分数の範囲を表し、最初の 2 つの整数が範囲内の最小分数、残りの 2 つの整数が最大分数を表します。ValueType プロパティを ValueTypeRationalRange に設定し、NumberOfValues プロパティを 1 に設定します。

```csharp
public EncoderParameter(Encoder encoder, int numerator1, int demoninator1, int numerator2, 
    int demoninator2)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| encoder | エンコーダ | パラメータ カテゴリのグローバルに一意な識別子をカプセル化する Encoder オブジェクトです。 |
| 分子1 | Int32 | 範囲内で最小の分数の分子を表す 32 ビット整数です。負の値は許可されません。 |
| demoninator1 | Int32 | 範囲内の最小分数の分母を表す 32 ビット整数です。非負である必要があります。 |
| numerator2 | Int32 | 範囲内の最大分数の分子を表す 32 ビット整数です。非負である必要があります。 |
| demoninator2 | Int32 | 範囲内の最大分数の分母を表す 32 ビット整数です。非負である必要があります。 |

### 参照

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, string) {#constructor_15}

指定された Encoder オブジェクトと文字列で、[`EncoderParameter`](../) クラスの新しいインスタンスを初期化します。文字列は EncoderParameter オブジェクトに格納される前に、NULL 終端の ASCII 文字列に変換されます。ValueType プロパティを ValueTypeAscii に設定し、NumberOfValues プロパティを NULL 終端子を含む ASCII 文字列の長さに設定します。

```csharp
public EncoderParameter(Encoder encoder, string value)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| encoder | エンコーダ | パラメータ カテゴリのグローバルに一意な識別子をカプセル化する Encoder オブジェクトです。 |
| 値 | String | EncoderParameter オブジェクトに格納される値を指定する文字列です。 |

### 参照

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, byte[]) {#constructor_2}

指定された Encoder オブジェクトと符号なし 8 ビット整数の配列で、[`EncoderParameter`](../) クラスの新しいインスタンスを初期化します。ValueType プロパティを ValueTypeByte に設定し、NumberOfValues プロパティを配列の要素数に設定します。

```csharp
public EncoderParameter(Encoder encoder, byte[] value)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| encoder | エンコーダ | パラメータ カテゴリのグローバルに一意な識別子をカプセル化する Encoder オブジェクトです。 |
| 値 | Byte[] | EncoderParameter オブジェクトに格納される値を指定する 8 ビット符号なし整数の配列です。 |

### 参照

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, byte[], bool) {#constructor_3}

指定された Encoder オブジェクトとバイト配列で、[`EncoderParameter`](../) クラスの新しいインスタンスを初期化します。ValueType プロパティを ValueTypeUndefined または ValueTypeByte に設定し、NumberOfValues プロパティを配列の要素数に設定します。

```csharp
public EncoderParameter(Encoder encoder, byte[] value, bool undefined)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| encoder | エンコーダ | パラメータ カテゴリのグローバルに一意な識別子をカプセル化する Encoder オブジェクトです。 |
| 値 | Byte[] | EncoderParameter オブジェクトに格納される値を指定するバイト配列です。 |
| 未定義 | Boolean | true の場合、ValueType プロパティは ValueTypeUndefined に設定されます。false の場合、ValueType プロパティは ValueTypeByte に設定されます。 |

### 参照

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, short[]) {#constructor_5}

指定された Encoder オブジェクトと 16 ビット整数の配列で、[`EncoderParameter`](../) クラスの新しいインスタンスを初期化します。ValueType プロパティを ValueTypeShort に設定し、NumberOfValues プロパティを配列の要素数に設定します。

```csharp
public EncoderParameter(Encoder encoder, short[] value)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| encoder | エンコーダ | パラメータ カテゴリのグローバルに一意な識別子をカプセル化する Encoder オブジェクトです。 |
| 値 | Int16[] | EncoderParameter オブジェクトに格納される値を指定する 16 ビット整数の配列です。配列内の整数は非負である必要があります。 |

### 参照

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long[]) {#constructor_13}

指定された Encoder オブジェクトと 64 ビット整数の配列で、[`EncoderParameter`](../) クラスの新しいインスタンスを初期化します。ValueType プロパティを ValueTypeLong (32 ビット) に設定し、NumberOfValues プロパティを配列の要素数に設定します。

```csharp
public EncoderParameter(Encoder encoder, long[] value)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| encoder | エンコーダ | パラメータ カテゴリのグローバルに一意な識別子をカプセル化する Encoder オブジェクトです。 |
| 値 | Int64[] | EncoderParameter オブジェクトに格納される値を指定する 64 ビット整数の配列です。配列内の整数は非負である必要があります。64 ビット整数は EncoderParameter オブジェクトに格納される前に 32 ビット整数に変換されます。 |

### 参照

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int[], int[]) {#constructor_9}

指定された Encoder オブジェクトと 32 ビット整数の 2 つの配列で、[`EncoderParameter`](../) クラスの新しいインスタンスを初期化します。2 つの配列は分数の配列を表します。ValueType プロパティを ValueTypeRational に設定し、NumberOfValues プロパティを *numerator* 配列の要素数に設定します。この要素数は *denominator* 配列の要素数と同じである必要があります。

```csharp
public EncoderParameter(Encoder encoder, int[] numerator, int[] denominator)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| encoder | エンコーダ | パラメータ カテゴリのグローバルに一意な識別子をカプセル化する Encoder オブジェクトです。 |
| 分子 | Int32[] | 分数の分子を指定する 32 ビット整数の配列です。配列内の整数は非負である必要があります。 |
| 分母 | Int32[] | 分数の分母を指定する 32 ビット整数の配列です。配列内の整数は非負である必要があります。特定のインデックスの分母は同じインデックスの分子とペアになります。 |

### 参照

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, long[], long[]) {#constructor_14}

指定された Encoder オブジェクトと 64 ビット整数の 2 つの配列で、[`EncoderParameter`](../) クラスの新しいインスタンスを初期化します。2 つの配列は整数範囲の配列を表します。ValueType プロパティを ValueTypeLongRange に設定し、NumberOfValues プロパティを *rangebegin* 配列の要素数に設定します。この要素数は *rangeend* 配列の要素数と同じである必要があります。

```csharp
public EncoderParameter(Encoder encoder, long[] rangebegin, long[] rangeend)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| encoder | エンコーダ | パラメータ カテゴリのグローバルに一意な識別子をカプセル化する Encoder オブジェクトです。 |
| 範囲開始 | Int64[] | 整数範囲の最小値を指定する 64 ビット整数の配列です。配列内の整数は非負である必要があります。64 ビット整数は EncoderParameter オブジェクトに格納される前に 32 ビット整数に変換されます。 |
| 範囲終了 | Int64[] | 整数範囲の最大値を指定する 64 ビット整数の配列です。配列内の整数は非負である必要があります。64 ビット整数は EncoderParameters オブジェクトに格納される前に 32 ビット整数に変換されます。特定のインデックスの最大値は同じインデックスの最小値とペアになります。 |

### 参照

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int[], int[], int[], int[]) {#constructor_10}

指定された Encoder オブジェクトと 32 ビット整数の 4 つの配列で、[`EncoderParameter`](../) クラスの新しいインスタンスを初期化します。4 つの配列は有理数範囲の配列を表します。有理数範囲とは、最小分数値から最大分数値までのすべての分数の集合です。ValueType プロパティを ValueTypeRationalRange に設定し、NumberOfValues プロパティを *numerator1* 配列の要素数に設定します。この要素数は他の 3 つの配列の要素数と同じである必要があります。

```csharp
public EncoderParameter(Encoder encoder, int[] numerator1, int[] denominator1, int[] numerator2, 
    int[] denominator2)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| encoder | エンコーダ | パラメータ カテゴリのグローバルに一意な識別子をカプセル化する Encoder オブジェクトです。 |
| 分子1 | Int32[] | 範囲の最小値の分子を指定する 32 ビット整数の配列です。配列内の整数は負であってはなりません。 |
| denominator1 | Int32[] | 範囲の最小値の分母を指定する 32 ビット整数の配列です。配列内の整数は負であってはなりません。 |
| numerator2 | Int32[] | 範囲の最大値の分子を指定する 32 ビット整数の配列です。配列内の整数は負であってはなりません。 |
| denominator2 | Int32[] | 範囲の最大値の分母を指定する 32 ビット整数の配列です。配列内の整数は負であってはなりません。 |

### 参照

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EncoderParameter(Encoder, int, int, int) {#constructor_7}

指定された Encoder オブジェクトと、値の数、値のデータ型、および EncoderParameter オブジェクトに格納された値へのポインタを指定する 3 つの整数を使用して、[`EncoderParameter`](../) クラスの新しいインスタンスを初期化します。

```csharp
public EncoderParameter(Encoder encoder, int numberOfValues, int type, int value)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| encoder | エンコーダ | パラメータ カテゴリのグローバルに一意な識別子をカプセル化する Encoder オブジェクトです。 |
| numberOfValues | Int32 | EncoderParameter オブジェクトに格納されている値の数を指定する整数です。NumberOfValues プロパティはこの値に設定されます。 |
| type | Int32 | EncoderParameter オブジェクトに格納された値のデータ型を指定する EncoderParameterValueType 列挙体のメンバーです。Type および ValueType プロパティはこの値に設定されます。 |
| 値 | Int32 | *type* パラメータで指定された型の値の配列へのポインタです。 |

### 参照

* class [Encoder](../../encoder/)
* class [EncoderParameter](../)
* namespace [Aspose.Drawing.Imaging](../../encoderparameter/)
* assembly [Aspose.Drawing.Common](../../../)


