---
title: "Color.FromArgb"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Color メソッド。32 ビット ARGB 値から Color 構造体を作成します。"
type: docs
weight: 1430
url: /ja/net/aspose.drawing/color/fromargb/
---
## FromArgb(int) {#fromargb}

32 ビット ARGB 値から Color 構造体を作成します。

```csharp
public static Color FromArgb(int argb)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| argb | Int32 | 32 ビット ARGB 値を指定する値です。 |

### 戻り値

このメソッドが作成する Color 構造体です。

### 参照

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, Color) {#fromargb_1}

指定された Color 構造体から新しいアルファ値を指定して Color 構造体を作成します。このメソッドはアルファ値に 32 ビットの値を渡すことを許可しますが、値は 8 ビットに制限されます。

```csharp
public static Color FromArgb(int alpha, Color baseColor)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| alpha | Int32 | 新しい Color のアルファ値です。有効な値は 0 から 255 です。 |
| baseColor | Color | 新しい Color を作成する元となる Color です。 |

### 戻り値

このメソッドが作成する Color です。

### 参照

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int) {#fromargb_2}

指定された 8 ビットのカラー値（赤、緑、青）から Color 構造体を作成します。アルファ値は暗黙的に 255（完全に不透明）です。このメソッドは各カラー成分に 32 ビットの値を渡すことを許可しますが、各成分の値は 8 ビットに制限されます。

```csharp
public static Color FromArgb(int red, int green, int blue)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| red | Int32 | 新しい Color の赤成分の値です。有効な値は 0 から 255 です。 |
| green | Int32 | 新しい Color の緑成分の値です。有効な値は 0 から 255 です。 |
| blue | Int32 | 新しい Color の青成分の値です。有効な値は 0 から 255 です。 |

### 戻り値

このメソッドが作成する Color です。

### 参照

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int, int) {#fromargb_3}

4 つの ARGB コンポーネント（アルファ、赤、緑、青）の値から Color 構造体を作成します。このメソッドは各コンポーネントに 32 ビットの値を渡すことを許可しますが、各コンポーネントの値は 8 ビットに制限されます。

```csharp
public static Color FromArgb(int alpha, int red, int green, int blue)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| alpha | Int32 | アルファ成分です。有効な値は 0 から 255 です。 |
| red | Int32 | 赤成分です。有効な値は 0 から 255 です。 |
| green | Int32 | 緑成分です。有効な値は 0 から 255 です。 |
| blue | Int32 | 青成分です。有効な値は 0 から 255 です。 |

### 戻り値

このメソッドが作成する Color です。

### 参照

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)


