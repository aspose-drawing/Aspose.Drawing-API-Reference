---
title: "列挙体 TextRenderingHint"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Text.TextRenderingHint 列挙体。テキストレンダリングの品質を指定します。"
type: docs
weight: 1200
url: /ja/net/aspose.drawing.text/textrenderinghint/
---
## TextRenderingHint enumeration

テキストレンダリングの品質を指定します。

```csharp
public enum TextRenderingHint
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| SystemDefault | `0` | 各文字はそのグリフビットマップを使用して描画され、システムのデフォルトレンダリングヒントが適用されます。テキストは、ユーザーがシステムに対して選択したフォントスムージング設定に従って描画されます。 |
| SingleBitPerPixelGridFit | `1` | 各文字はそのグリフビットマップを使用して描画されます。ヒンティングは、ステムや曲線上の文字の外観を改善するために使用されます。 |
| SingleBitPerPixel | `2` | 各文字はそのグリフビットマップを使用して描画されます。ヒンティングは使用されません。 |
| AntiAliasGridFit | `3` | 各文字はヒンティング付きのアンチエイリアスされたグリフビットマップを使用して描画されます。アンチエイリアスにより品質は大幅に向上しますが、パフォーマンスコストが高くなります。 |
| AntiAlias | `4` | 各文字はヒンティングなしのアンチエイリアスされたグリフビットマップを使用して描画されます。アンチエイリアスにより品質が向上します。ヒンティングがオフになっているため、ステム幅の差が目立つことがあります。 |
| ClearTypeGridFit | `5` | 各文字はヒンティング付きのグリフClearTypeビットマップを使用して描画されます。最高品質の設定です。ClearTypeフォント機能を活用するために使用されます。 |

### 参照

* namespace [Aspose.Drawing.Text](../../aspose.drawing.text/)
* assembly [Aspose.Drawing.Common](../../)


