---
title: "Bitmap.Bitmap"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Bitmap コンストラクタ。指定されたサイズで Bitmap クラスの新しいインスタンスを初期化します。"
type: docs
weight: 10
url: /ja/net/aspose.drawing/bitmap/bitmap/
---
## Bitmap(int, int) {#constructor_3}

指定されたサイズで [`Bitmap`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Bitmap(int width, int height)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 幅 | Int32 | 新しい Bitmap の幅（ピクセル単位）。 |
| 高さ | Int32 | 新しい Bitmap の高さ（ピクセル単位）。 |

## 備考

現在サポートされている唯一の内部ビットマップ形式は `PixelFormat.Format32bppPArgb` と同等です。

### 参照

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string) {#constructor_8}

指定されたファイルから [`Bitmap`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Bitmap(string filename)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| filename | String | ビットマップファイルの名前。 |

### 参照

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string, bool) {#constructor_9}

指定されたファイルから [`Bitmap`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Bitmap(string filename, bool useIcm)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| filename | String | ビットマップファイルの名前。 |
| useIcm | Boolean | この Bitmap に対してカラー補正を使用する場合は true、そうでない場合は false。 |

### 参照

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream) {#constructor_6}

指定されたデータストリームから [`Bitmap`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Bitmap(Stream stream)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| stream | Stream | 画像の読み込みに使用されるデータストリーム。 |

### 参照

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream, bool) {#constructor_7}

指定されたデータストリームから [`Bitmap`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Bitmap(Stream stream, bool useIcm)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| stream | Stream | 画像の読み込みに使用されるデータストリーム。 |
| useIcm | Boolean | `true` はこの Bitmap のカラー補正を使用することを意味し、`false` は使用しないことを意味します。 |

### 参照

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, PixelFormat) {#constructor_4}

指定されたサイズとフォーマットで [`Bitmap`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Bitmap(int width, int height, PixelFormat format)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 幅 | Int32 | 新しい Bitmap の幅（ピクセル単位）。 |
| 高さ | Int32 | 新しい Bitmap の高さ（ピクセル単位）。 |
| format | PixelFormat | 新しい Bitmap の PixelFormat 列挙体。 |

### 参照

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, int, PixelFormat, int[]) {#constructor_5}

指定されたサイズとピクセルデータで [`Bitmap`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Bitmap(int width, int height, int stride, PixelFormat format, int[] data)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 幅 | Int32 | 新しい Bitmap の幅（ピクセル単位）。 |
| 高さ | Int32 | 新しい Bitmap の高さ（ピクセル単位）。 |
| stride | Int32 | 1 つの走査行の開始位置と次の走査行の開始位置とのバイトオフセットで、4 の倍数である必要があります。 |
| format | PixelFormat | 新しい Bitmap の PixelFormat 列挙体。 |
| データ | Int32[] | ピクセルデータ。 |

### 参照

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image) {#constructor}

指定された既存の画像から [`Bitmap`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Bitmap(Image original)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| original | Image | 新しい Bitmap を作成する元となる Image。 |

### 参照

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, Size) {#constructor_1}

指定された既存の画像から、指定されたサイズにスケーリングされた [`Bitmap`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Bitmap(Image original, Size newSize)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| original | Image | 新しい Bitmap を作成する元となる Image |
| newSize | Size | 新しい Bitmap のサイズを表す Size 構造体。 |

### 参照

* class [Image](../../image/)
* struct [Size](../../size/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, int, int) {#constructor_2}

指定された既存の画像から、指定されたサイズにスケーリングされた [`Bitmap`](../) クラスの新しいインスタンスを初期化します。

```csharp
public Bitmap(Image original, int width, int height)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| original | Image | 新しい Bitmap を作成する元となる Image。 |
| 幅 | Int32 | 新しい Bitmap の幅（ピクセル単位）。 |
| 高さ | Int32 | 新しい Bitmap の高さ（ピクセル単位）。 |

### 参照

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


