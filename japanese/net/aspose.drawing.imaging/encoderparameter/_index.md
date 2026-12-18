---
title: "クラス EncoderParameter"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Imaging.EncoderParameter クラス。画像エンコーダーに値または値の配列を渡すために使用されます。"
type: docs
weight: 670
url: /ja/net/aspose.drawing.imaging/encoderparameter/
---
## EncoderParameter class

画像エンコーダーに値または値の配列を渡すために使用されます。

```csharp
public sealed class EncoderParameter : IDisposable
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [EncoderParameter](encoderparameter/#constructor)(Encoder, byte) | `EncoderParameter` クラスの新しいインスタンスを、指定された Encoder オブジェクトと 1 つの符号なし 8 ビット整数で初期化します。ValueType プロパティを ValueTypeByte に設定し、NumberOfValues プロパティを 1 に設定します。 |
| [EncoderParameter](encoderparameter/#constructor_2)(Encoder, byte[]) | `EncoderParameter` クラスの新しいインスタンスを、指定された Encoder オブジェクトと符号なし 8 ビット整数の配列で初期化します。ValueType プロパティを ValueTypeByte に設定し、NumberOfValues プロパティを配列の要素数に設定します。 |
| [EncoderParameter](encoderparameter/#constructor_11)(Encoder, long) | `EncoderParameter` クラスの新しいインスタンスを、指定された Encoder オブジェクトと 1 つの 64 ビット整数で初期化します。ValueType プロパティを ValueTypeLong（32 ビット）に設定し、NumberOfValues プロパティを 1 に設定します。 |
| [EncoderParameter](encoderparameter/#constructor_13)(Encoder, long[]) | `EncoderParameter` クラスの新しいインスタンスを、指定された Encoder オブジェクトと 64 ビット整数の配列で初期化します。ValueType プロパティを ValueTypeLong（32 ビット）に設定し、NumberOfValues プロパティを配列の要素数に設定します。 |
| [EncoderParameter](encoderparameter/#constructor_4)(Encoder, short) | `EncoderParameter` クラスの新しいインスタンスを、指定された Encoder オブジェクトと 1 つの 16 ビット整数で初期化します。ValueType プロパティを ValueTypeShort に設定し、NumberOfValues プロパティを 1 に設定します。 |
| [EncoderParameter](encoderparameter/#constructor_5)(Encoder, short[]) | `EncoderParameter` クラスの新しいインスタンスを、指定された Encoder オブジェクトと 16 ビット整数の配列で初期化します。ValueType プロパティを ValueTypeShort に設定し、NumberOfValues プロパティを配列の要素数に設定します。 |
| [EncoderParameter](encoderparameter/#constructor_15)(Encoder, string) | `EncoderParameter` クラスの新しいインスタンスを、指定された Encoder オブジェクトと文字列で初期化します。文字列は EncoderParameter オブジェクトに格納される前に、NULL 終端の ASCII 文字列に変換されます。ValueType プロパティを ValueTypeAscii に設定し、NumberOfValues プロパティを NULL 終端子を含む ASCII 文字列の長さに設定します。 |
| [EncoderParameter](encoderparameter/#constructor_1)(Encoder, byte, bool) | `EncoderParameter` クラスの新しいインスタンスを、指定された Encoder オブジェクトと 1 つの 8 ビット値で初期化します。ValueType プロパティを ValueTypeUndefined または ValueTypeByte に設定し、NumberOfValues プロパティを 1 に設定します。 |
| [EncoderParameter](encoderparameter/#constructor_3)(Encoder, byte[], bool) | `EncoderParameter` クラスの新しいインスタンスを、指定された Encoder オブジェクトとバイト配列で初期化します。ValueType プロパティを ValueTypeUndefined または ValueTypeByte に設定し、NumberOfValues プロパティを配列の要素数に設定します。 |
| [EncoderParameter](encoderparameter/#constructor_6)(Encoder, int, int) | `EncoderParameter` クラスの新しいインスタンスを、指定された Encoder オブジェクトと 32 ビット整数のペアで初期化します。この整数のペアは分数を表し、最初の整数が分子、2 番目の整数が分母です。ValueType プロパティを ValueTypeRational に設定し、NumberOfValues プロパティを 1 に設定します。 |
| [EncoderParameter](encoderparameter/#constructor_9)(Encoder, int[], int[]) | `EncoderParameter` クラスの新しいインスタンスを、指定された Encoder オブジェクトと 32 ビット整数の 2 つの配列で初期化します。これら 2 つの配列は分数の配列を表します。ValueType プロパティを ValueTypeRational に設定し、NumberOfValues プロパティを *numerator* 配列の要素数に設定します。この要素数は *denominator* 配列の要素数と同じでなければなりません。 |
| [EncoderParameter](encoderparameter/#constructor_12)(Encoder, long, long) | `EncoderParameter` クラスの新しいインスタンスを、指定された Encoder オブジェクトと 64 ビット整数のペアで初期化します。この整数のペアは整数の範囲を表し、最初の整数が範囲内の最小値、2 番目の整数が最大値です。ValueType プロパティを ValueTypeLongRange に設定し、NumberOfValues プロパティを 1 に設定します。 |
| [EncoderParameter](encoderparameter/#constructor_14)(Encoder, long[], long[]) | `EncoderParameter` クラスの新しいインスタンスを、指定された Encoder オブジェクトと 64 ビット整数の 2 つの配列で初期化します。これらの 2 つの配列は整数範囲の配列を表します。ValueType プロパティを ValueTypeLongRange に設定し、NumberOfValues プロパティを *rangebegin* 配列の要素数に設定します。この要素数は *rangeend* 配列の要素数と同じでなければなりません。 |
| [EncoderParameter](encoderparameter/#constructor_7)(Encoder, int, int, int) | `EncoderParameter` クラスの新しいインスタンスを、指定された Encoder オブジェクトと 3 つの整数で初期化します。これらの整数は、値の数、値のデータ型、および EncoderParameter オブジェクトに格納された値へのポインタを指定します。 |
| [EncoderParameter](encoderparameter/#constructor_8)(Encoder, int, int, int, int) | 指定された Encoder オブジェクトと 4 つの 32 ビット整数を使用して `EncoderParameter` クラスの新しいインスタンスを初期化します。4 つの整数は分数の範囲を表します。最初の 2 つの整数は範囲内の最小分数を表し、残りの 2 つの整数は範囲内の最大分数を表します。ValueType プロパティを ValueTypeRationalRange に設定し、NumberOfValues プロパティを 1 に設定します。 |
| [EncoderParameter](encoderparameter/#constructor_10)(Encoder, int[], int[], int[], int[]) | 指定された Encoder オブジェクトと 4 つの 32 ビット整数配列を使用して `EncoderParameter` クラスの新しいインスタンスを初期化します。4 つの配列は配列有理範囲を表します。有理範囲とは、最小分数値から最大分数値までのすべての分数の集合です。ValueType プロパティを ValueTypeRationalRange に設定し、NumberOfValues プロパティを *numerator1* 配列の要素数に設定します。この要素数は他の 3 つの配列の要素数と同じでなければなりません。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Encoder](../../aspose.drawing.imaging/encoderparameter/encoder/) { get; set; } | この EncoderParameter オブジェクトに関連付けられた Encoder オブジェクトを取得または設定します。Encoder オブジェクトは、グローバルに一意な識別子 (GUID) をカプセル化し、この EncoderParameter オブジェクトに格納されるパラメータのカテゴリ（例: Quality、ColorDepth、または Compression）を指定します。 |
| [NumberOfValues](../../aspose.drawing.imaging/encoderparameter/numberofvalues/) { get; } | この EncoderParameter オブジェクトに格納されている値の配列の要素数を取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Dispose](../../aspose.drawing.imaging/encoderparameter/dispose/)() | この EncoderParameter オブジェクトが使用しているすべてのリソースを解放します。 |

### 参照

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


