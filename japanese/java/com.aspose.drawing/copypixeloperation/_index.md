---
title: "CopyPixelOperation"
second_title: "Aspose.Drawing for Java API リファレンス"
description: "コピー ピクセル操作におけるソースカラーが、宛先カラーとどのように合成されて最終カラーになるかを決定します。"
type: docs
weight: 18
url: /ja/java/com.aspose.drawing/copypixeloperation/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class CopyPixelOperation extends System.Enum
```

コピー ピクセル操作におけるソースカラーが、宛先カラーとどのように合成されて最終カラーになるかを決定します。
## フィールド

| フィールド | 説明 |
| --- | --- |
| [NoMirrorBitmap](#NoMirrorBitmap) | ビットマップは鏡像化されていません。 |
| [Blackness](#Blackness) | 物理パレットのインデックス 0 に関連付けられた色を使用して、宛先領域が塗りつぶされます。 |
| [NotSourceErase](#NotSourceErase) | ソースと宛先の色はブール `OR` 演算子で結合され、結果の色が反転されます。 |
| [NotSourceCopy](#NotSourceCopy) | 反転されたソース領域が宛先にコピーされます。 |
| [SourceErase](#SourceErase) | 宛先領域の反転された色は、ブール `AND` 演算子を使用してソース領域の色と結合されます。 |
| [DestinationInvert](#DestinationInvert) | 宛先領域が反転されます。 |
| [PatInvert](#PatInvert) | 宛先デバイスコンテキストで現在選択されているブラシの色は、ブール `XOR` 演算子を使用して宛先の色と結合されます。 |
| [SourceInvert](#SourceInvert) | ソース領域と宛先領域の色は、ブール `XOR` 演算子で結合されます。 |
| [SourceAnd](#SourceAnd) | ソース領域と宛先領域の色は、ブール `AND` 演算子で結合されます。 |
| [MergePaint](#MergePaint) | 反転されたソース領域の色は、ブール `OR` 演算子を使用して宛先領域の色とマージされます。 |
| [MergeCopy](#MergeCopy) | ソース領域の色は、宛先デバイスコンテキストの選択されたブラシの色と、ブール `AND` 演算子を使用してマージされます。 |
| [SourceCopy](#SourceCopy) | ソース領域は直接宛先領域にコピーされます。 |
| [SourcePaint](#SourcePaint) | ソース領域と宛先領域の色は、ブール `OR` 演算子を使用して結合されます。 |
| [PatCopy](#PatCopy) | 宛先デバイスコンテキストで現在選択されているブラシが、宛先ビットマップにコピーされます。 |
| [PatPaint](#PatPaint) | 宛先デバイスコンテキストで現在選択されているブラシの色は、反転されたソース領域の色とブール `OR` 演算子を使用して結合されます。 |
| [Whiteness](#Whiteness) | 宛先領域は、物理パレットのインデックス 1 に対応する色を使用して塗りつぶされます。 |
| [CaptureBlt](#CaptureBlt) | ウィンドウの上にレイヤーされたウィンドウは、結果の画像に含まれます。 |
### NoMirrorBitmap {#NoMirrorBitmap}
```
public static final int NoMirrorBitmap
```


ビットマップは鏡像化されていません。

### Blackness {#Blackness}
```
public static final int Blackness
```


宛先領域は、物理パレットのインデックス 0 に対応する色を使用して塗りつぶされます。（この色はデフォルトの物理パレットでは黒です。）

### NotSourceErase {#NotSourceErase}
```
public static final int NotSourceErase
```


ソースと宛先の色はブール `OR` 演算子で結合され、結果の色が反転されます。

### NotSourceCopy {#NotSourceCopy}
```
public static final int NotSourceCopy
```


反転されたソース領域が宛先にコピーされます。

### SourceErase {#SourceErase}
```
public static final int SourceErase
```


宛先領域の反転された色は、ブール `AND` 演算子を使用してソース領域の色と結合されます。

### DestinationInvert {#DestinationInvert}
```
public static final int DestinationInvert
```


宛先領域が反転されます。

### PatInvert {#PatInvert}
```
public static final int PatInvert
```


宛先デバイスコンテキストで現在選択されているブラシの色は、ブール `XOR` 演算子を使用して宛先の色と結合されます。

### SourceInvert {#SourceInvert}
```
public static final int SourceInvert
```


ソース領域と宛先領域の色は、ブール `XOR` 演算子で結合されます。

### SourceAnd {#SourceAnd}
```
public static final int SourceAnd
```


ソース領域と宛先領域の色は、ブール `AND` 演算子で結合されます。

### MergePaint {#MergePaint}
```
public static final int MergePaint
```


反転されたソース領域の色は、ブール `OR` 演算子を使用して宛先領域の色とマージされます。

### MergeCopy {#MergeCopy}
```
public static final int MergeCopy
```


ソース領域の色は、宛先デバイスコンテキストの選択されたブラシの色と、ブール `AND` 演算子を使用してマージされます。

### SourceCopy {#SourceCopy}
```
public static final int SourceCopy
```


ソース領域は直接宛先領域にコピーされます。

### SourcePaint {#SourcePaint}
```
public static final int SourcePaint
```


ソース領域と宛先領域の色は、ブール `OR` 演算子を使用して結合されます。

### PatCopy {#PatCopy}
```
public static final int PatCopy
```


宛先デバイスコンテキストで現在選択されているブラシが、宛先ビットマップにコピーされます。

### PatPaint {#PatPaint}
```
public static final int PatPaint
```


宛先デバイスコンテキストで現在選択されているブラシの色は、反転されたソース領域の色とブール `OR` 演算子を使用して結合されます。この操作の結果は、ブール `OR` 演算子を使用して宛先領域の色と結合されます。

### Whiteness {#Whiteness}
```
public static final int Whiteness
```


宛先領域は、物理パレットのインデックス 1 に対応する色を使用して塗りつぶされます。（この色はデフォルトの物理パレットでは白です。）

### CaptureBlt {#CaptureBlt}
```
public static final int CaptureBlt
```


ウィンドウの上にレイヤーされたウィンドウは、結果の画像に含まれます。デフォルトでは、画像はあなたのウィンドウのみを含みます。なお、これは通常、印刷デバイスコンテキストでは使用できません。

