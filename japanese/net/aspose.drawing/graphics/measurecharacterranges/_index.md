---
title: "Graphics.MeasureCharacterRanges"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Graphics メソッド。指定された文字列内の文字位置範囲を囲む Region オブジェクトの配列を取得します。"
type: docs
weight: 610
url: /ja/net/aspose.drawing/graphics/measurecharacterranges/
---
## Graphics.MeasureCharacterRanges method

指定された文字列内の文字位置範囲を囲む Region オブジェクトの配列を取得します。

```csharp
public Region[] MeasureCharacterRanges(string text, Font font, RectangleF layoutRect, 
    StringFormat stringFormat)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| text | String | 測定する文字列です。 |
| font | Font | 文字列のテキスト形式を定義するフォント。 |
| layoutRect | RectangleF | 文字列のレイアウト矩形を指定する RectangleF 構造体。 |
| stringFormat | StringFormat | 文字列の書式情報（行間など）を表す StringFormat。 |

### 戻り値

このメソッドは Region オブジェクトの配列を返します。各オブジェクトは指定された文字列内の文字位置範囲を境界付けします。

### 参照

* class [Region](../../region/)
* class [Font](../../font/)
* struct [RectangleF](../../rectanglef/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


