---
title: "TextRenderingHint"
second_title: "Aspose.Drawing for Java API リファレンス"
description: "テキストレンダリングの品質を指定します。"
type: docs
weight: 14
url: /ja/java/com.aspose.drawing.text/textrenderinghint/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class TextRenderingHint extends System.Enum
```

テキストレンダリングの品質を指定します。
## フィールド

| フィールド | 説明 |
| --- | --- |
| [SystemDefault](#SystemDefault) | 各文字はグリフビットマップを使用して描画され、システム既定のレンダリングヒントが適用されます。 |
| [SingleBitPerPixelGridFit](#SingleBitPerPixelGridFit) | 各文字はグリフビットマップを使用して描画されます。 |
| [SingleBitPerPixel](#SingleBitPerPixel) | 各文字はグリフビットマップを使用して描画されます。 |
| [AntiAliasGridFit](#AntiAliasGridFit) | 各文字はヒント付きのアンチエイリアスされたグリフビットマップを使用して描画されます。 |
| [AntiAlias](#AntiAlias) | 各文字はヒントなしのアンチエイリアスされたグリフビットマップを使用して描画されます。 |
| [ClearTypeGridFit](#ClearTypeGridFit) | 各文字はヒント付きのグリフ ClearType ビットマップを使用して描画されます。 |
### SystemDefault {#SystemDefault}
```
public static final int SystemDefault
```


各文字はグリフビットマップを使用して描画され、システム既定のレンダリングヒントが適用されます。テキストは、ユーザーがシステムで選択したフォントスムージング設定に従って描画されます。

### SingleBitPerPixelGridFit {#SingleBitPerPixelGridFit}
```
public static final int SingleBitPerPixelGridFit
```


各文字はグリフビットマップを使用して描画されます。ヒントは、ステムや曲線上の文字の外観を改善するために使用されます。

### SingleBitPerPixel {#SingleBitPerPixel}
```
public static final int SingleBitPerPixel
```


各文字はグリフビットマップを使用して描画されます。ヒントは使用されません。

### AntiAliasGridFit {#AntiAliasGridFit}
```
public static final int AntiAliasGridFit
```


各文字はヒント付きのアンチエイリアスされたグリフビットマップを使用して描画されます。アンチエイリアスにより品質は大幅に向上しますが、パフォーマンスコストが高くなります。

### AntiAlias {#AntiAlias}
```
public static final int AntiAlias
```


各文字はヒントなしのアンチエイリアスされたグリフビットマップを使用して描画されます。アンチエイリアスにより品質が向上します。ヒントがオフになっているため、ステム幅の違いが目立つ場合があります。

### ClearTypeGridFit {#ClearTypeGridFit}
```
public static final int ClearTypeGridFit
```


各文字はヒント付きのグリフ ClearType ビットマップを使用して描画されます。最高品質の設定です。ClearType フォント機能を活用するために使用されます。

