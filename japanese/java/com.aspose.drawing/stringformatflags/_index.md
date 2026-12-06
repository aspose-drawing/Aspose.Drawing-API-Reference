---
title: "StringFormatFlags"
second_title: "Aspose.Drawing for Java API リファレンス"
description: "テキスト文字列の表示およびレイアウト情報を指定します。"
type: docs
weight: 48
url: /ja/java/com.aspose.drawing/stringformatflags/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class StringFormatFlags extends System.Enum
```

テキスト文字列の表示およびレイアウト情報を指定します。
## フィールド

| フィールド | 説明 |
| --- | --- |
| [DirectionRightToLeft](#DirectionRightToLeft) | テキストは右から左へ表示されます。 |
| [DirectionVertical](#DirectionVertical) | テキストは垂直方向に配置されます。 |
| [FitBlackBox](#FitBlackBox) | 文字の一部が文字列のレイアウト矩形からはみ出すことが許可されます。 |
| [DisplayFormatControl](#DisplayFormatControl) | 左から右へのマークなどの制御文字は、出力で代表的なグリフで表示されます。 |
| [NoFontFallback](#NoFontFallback) | 要求されたフォントでサポートされていない文字に対する代替フォントへのフォールバックは無効化されています。 |
| [MeasureTrailingSpaces](#MeasureTrailingSpaces) | 各行の末尾にある空白文字を含みます。 |
| [NoWrap](#NoWrap) | 矩形内で書式設定する際の行間のテキスト折り返しは無効です。 |
| [LineLimit](#LineLimit) | 書式設定矩形には全行のみが配置されます。 |
| [NoClip](#NoClip) | グリフのはみ出し部分や、折り返されていないテキストが書式設定矩形の外に達しても表示が許可されます。 |
| [ExactAlignment](#ExactAlignment) | 正確な配置、正しいパディング GDI+ |
### DirectionRightToLeft {#DirectionRightToLeft}
```
public static final int DirectionRightToLeft
```


テキストは右から左へ表示されます。

### DirectionVertical {#DirectionVertical}
```
public static final int DirectionVertical
```


テキストは垂直方向に配置されます。

### FitBlackBox {#FitBlackBox}
```
public static final int FitBlackBox
```


文字の一部が文字列のレイアウト矩形からはみ出すことが許可されます。デフォルトでは、はみ出しを防ぐために文字が再配置されます。

### DisplayFormatControl {#DisplayFormatControl}
```
public static final int DisplayFormatControl
```


左から右へのマークなどの制御文字は、出力で代表的なグリフで表示されます。

### NoFontFallback {#NoFontFallback}
```
public static final int NoFontFallback
```


要求されたフォントでサポートされていない文字に対する代替フォントへのフォールバックは無効です。欠落した文字はフォントの欠損グリフ（通常は空白の四角）で表示されます。

### MeasureTrailingSpaces {#MeasureTrailingSpaces}
```
public static final int MeasureTrailingSpaces
```


各行末の末尾スペースを含めます。デフォルトでは、MeasureString メソッドが返す境界矩形は各行末のスペースを除外します。このフラグを設定すると、測定にそのスペースを含めることができます。

### NoWrap {#NoWrap}
```
public static final int NoWrap
```


矩形内で書式設定する際の行間のテキスト折り返しは無効です。このフラグは、矩形の代わりにポイントが渡された場合、または指定された矩形の行長さがゼロの場合に暗黙的に適用されます。

### LineLimit {#LineLimit}
```
public static final int LineLimit
```


書式設定矩形には全行のみが配置されます。デフォルトでは、レイアウトはテキストの末尾まで、またはクリッピングの結果として表示できる行がなくなるまで（どちらか早い方）続きます。デフォルト設定では、行の高さの整数倍でない書式設定矩形により、最後の行が部分的に隠れることがあります。全行のみが表示されるようにするには、この値を指定し、少なくとも1行分の高さの書式設定矩形を提供するよう注意してください。

### NoClip {#NoClip}
```
public static final int NoClip
```


グリフのはみ出し部分や、折り返されていないテキストが書式設定矩形の外に達しても表示が許可されます。デフォルトでは、書式設定矩形の外に達したすべてのテキストとグリフ部分はクリップされます。

### ExactAlignment {#ExactAlignment}
```
public static final int ExactAlignment
```


正確な配置、正しいパディング GDI+

