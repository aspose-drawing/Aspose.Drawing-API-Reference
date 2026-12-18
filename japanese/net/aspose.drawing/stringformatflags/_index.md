---
title: "列挙体 StringFormatFlags"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.StringFormatFlags 列挙体。テキスト文字列の表示およびレイアウト情報を指定します。"
type: docs
weight: 1100
url: /ja/net/aspose.drawing/stringformatflags/
---
## StringFormatFlags enumeration

テキスト文字列の表示およびレイアウト情報を指定します。

```csharp
[Flags]
public enum StringFormatFlags
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| DirectionRightToLeft | `1` | テキストは右から左へ表示されます。 |
| DirectionVertical | `2` | テキストは垂直方向に配置されます。 |
| FitBlackBox | `4` | 文字の一部が文字列のレイアウト矩形からはみ出すことが許可されます。デフォルトでは、はみ出しを防ぐために文字が再配置されます。 |
| DisplayFormatControl | `20` | 左から右へのマークなどの制御文字は、出力で代表的なグリフで表示されます。 |
| NoFontFallback | `400` | 要求されたフォントでサポートされていない文字に対する代替フォントへのフォールバックは無効になっています。欠落した文字は、通常は空白の四角形であるフォントの欠損グリフで表示されます。 |
| MeasureTrailingSpaces | `800` | 各行末尾の後続スペースを含めます。デフォルトでは、MeasureString メソッドが返す境界矩形は各行末尾のスペースを除外します。このフラグを設定すると、測定にそのスペースを含めることができます。 |
| NoWrap | `1000` | 矩形内での書式設定時に行間のテキスト折り返しが無効になります。矩形の代わりに点が渡された場合、または指定された矩形の行長さがゼロの場合、このフラグは暗黙的に適用されます。 |
| LineLimit | `2000` | 書式設定矩形には全行のみが配置されます。デフォルトでは、テキストの末尾まで、またはクリッピングの結果として表示可能な行がなくなるまでレイアウトが続きます（どちらが先に起こっても）。デフォルト設定では、行の高さの整数倍でない書式設定矩形により、最後の行が部分的に隠れることがあります。全行のみが表示されるようにするには、この値を指定し、少なくとも1行分の高さと同等の高さを持つ書式設定矩形を提供するよう注意してください。 |
| NoClip | `4000` | グリフのはみ出し部分や、書式設定矩形の外に達した折り返しされていないテキストの表示が許可されます。デフォルトでは、書式設定矩形の外に出たすべてのテキストとグリフの部分はクリップされます。 |

### 参照

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


