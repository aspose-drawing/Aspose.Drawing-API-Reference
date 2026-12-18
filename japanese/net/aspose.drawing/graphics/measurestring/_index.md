---
title: "Graphics.MeasureString"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Graphics メソッド。指定された Font で描画された指定文字列を測定します。"
type: docs
weight: 620
url: /ja/net/aspose.drawing/graphics/measurestring/
---
## MeasureString(string, Font) {#measurestring}

指定されたフォントで描画された指定文字列のサイズを測定します。

```csharp
public SizeF MeasureString(string text, Font font)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| text | String | 測定する文字列です。 |
| font | Font | 文字列のテキスト形式を定義するフォント。 |

### 戻り値

このメソッドは、PageUnit プロパティで指定された単位で、*font* パラメータで描画された *text* パラメータで指定された文字列のサイズを表す SizeF 構造体を返します。

### 参照

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF) {#measurestring_2}

指定されたフォントで描画された指定文字列のサイズを測定します。

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| text | String | 測定する文字列です。 |
| font | Font | 文字列のテキスト形式を定義するフォント。 |
| layoutArea | SizeF | テキストの最大レイアウト領域を指定する SizeF 構造体です。 |

### 戻り値

このメソッドは、PageUnit プロパティで指定された単位で、*font* パラメータで描画された *text* パラメータで指定された文字列のサイズを表す SizeF 構造体を返します。

### 参照

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int) {#measurestring_5}

指定されたフォントで描画された指定文字列のサイズを測定します。

```csharp
public SizeF MeasureString(string text, Font font, int width)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| text | String | 測定する文字列です。 |
| font | Font | 文字列のテキスト形式を定義するフォント。 |
| 幅 | Int32 | 文字列の最大幅（ピクセル単位）です。 |

### 戻り値

このメソッドは、PageUnit プロパティで指定された単位で、*font* パラメータで描画された *text* パラメータで指定された文字列のサイズを表す SizeF 構造体を返します。

### 参照

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, PointF, StringFormat) {#measurestring_1}

指定されたフォントで描画され、指定された StringFormat で書式設定された指定文字列のサイズを測定します。

```csharp
public SizeF MeasureString(string text, Font font, PointF origin, StringFormat stringFormat)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| text | String | 測定する文字列です。 |
| font | Font | Font は文字列のテキスト形式を定義します。 |
| origin | PointF | 文字列の左上隅を表す PointF 構造体です。 |
| stringFormat | StringFormat | 文字列の書式情報（行間など）を表す StringFormat。 |

### 戻り値

このメソッドは、PageUnit プロパティで指定された単位で、*font* パラメータと *stringFormat* パラメータで描画された *text* パラメータで指定された文字列のサイズを表す SizeF 構造体を返します。

### 参照

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* struct [PointF](../../pointf/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int, StringFormat) {#measurestring_6}

指定されたフォントで描画され、指定された StringFormat で書式設定された指定文字列のサイズを測定します。

```csharp
public SizeF MeasureString(string text, Font font, int width, StringFormat format)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| text | String | 測定する文字列です。 |
| font | Font | 文字列のテキスト形式を定義するフォント。 |
| 幅 | Int32 | 文字列の最大幅です。 |
| format | StringFormat | 文字列の書式情報（行間など）を表す StringFormat。 |

### 戻り値

このメソッドは、PageUnit プロパティで指定された単位で、*font* パラメータと *format* パラメータで描画された *text* パラメータで指定された文字列のサイズを表す SizeF 構造体を返します。

### 参照

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat) {#measurestring_3}

指定されたフォントで描画され、指定された StringFormat で書式設定された指定文字列のサイズを測定します。

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| text | String | 測定する文字列です。 |
| font | Font | Font は文字列のテキスト形式を定義します。 |
| layoutArea | SizeF | テキストの最大レイアウト領域を指定する SizeF 構造体です。 |
| stringFormat | StringFormat | 文字列の書式情報（行間など）を表す StringFormat。 |

### 戻り値

このメソッドは、PageUnit プロパティで指定された単位で、*font* パラメータと *stringFormat* パラメータで描画された *text* パラメータで指定された文字列のサイズを表す SizeF 構造体を返します。

### 参照

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat, out int, out int) {#measurestring_4}

指定されたフォントで描画され、指定された StringFormat で書式設定された指定文字列のサイズを測定します。

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat, 
    out int charactersFitted, out int linesFilled)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| text | String | 測定する文字列です。 |
| font | Font | Font は文字列のテキスト形式を定義します。 |
| layoutArea | SizeF | テキストの最大レイアウト領域を指定する SizeF 構造体です。 |
| stringFormat | StringFormat | 文字列の書式情報（行間など）を表す StringFormat。 |
| charactersFitted | Int32& | 文字列内の文字数です。 |
| linesFilled | Int32& | 文字列内のテキスト行数です。 |

### 戻り値

このメソッドは、PageUnit プロパティで指定された単位で、*font* パラメータと *stringFormat* パラメータで描画された *text* パラメータで指定された文字列のサイズを表す SizeF 構造体を返します。

### 参照

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


