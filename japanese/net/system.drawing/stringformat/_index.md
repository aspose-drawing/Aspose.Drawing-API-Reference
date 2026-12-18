---
title: "クラス StringFormat"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "System.Drawing.StringFormat クラス。配置方向やタブ位置などのテキストレイアウト情報、エリプシス挿入や数字の国別置換、OpenType 機能などの表示操作をカプセル化します。このクラスは継承できません。"
type: docs
weight: 1090
url: /ja/net/system.drawing/stringformat/
---
## StringFormat class

テキストレイアウト情報（配置、向き、タブストップなど）や表示操作（省略記号の挿入や数字のローカライズ置換など）および OpenType 機能をカプセル化します。このクラスは継承できません。

```csharp
public sealed class StringFormat : IDisposable
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [StringFormat](stringformat/#constructor)() | `StringFormat` クラスの新しいインスタンスを初期化します。 |
| [StringFormat](stringformat/#constructor_1)(StringFormat) | 指定された既存の StringFormat オブジェクトから `StringFormat` クラスの新しいインスタンスを初期化します。 |
| [StringFormat](stringformat/#constructor_2)(StringFormatFlags) | 指定された StringFormatFlags 列挙体を使用して `StringFormat` クラスの新しいインスタンスを初期化します。 |
| [StringFormat](stringformat/#constructor_3)(StringFormatFlags, int) | 指定された [`StringFormatFlags`](../stringformatflags/) 列挙体と語言語を使用して `StringFormat` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| static [GenericDefault](../../system.drawing/stringformat/genericdefault/) { get; } | 汎用のデフォルト StringFormat オブジェクトを取得します。 |
| static [GenericTypographic](../../system.drawing/stringformat/generictypographic/) { get; } | 汎用の組版用 StringFormat オブジェクトを取得します。 |
| [Alignment](../../system.drawing/stringformat/alignment/) { get; set; } | 垂直平面上のテキスト配置情報を取得または設定します。 |
| [DigitSubstitutionLanguage](../../system.drawing/stringformat/digitsubstitutionlanguage/) { get; } | ローカル数字が西洋数字に置き換えられる際に使用される言語を取得します。 |
| [DigitSubstitutionMethod](../../system.drawing/stringformat/digitsubstitutionmethod/) { get; } | 数字置換に使用される方法を取得します。 |
| [FormatFlags](../../system.drawing/stringformat/formatflags/) { get; set; } | 書式情報を含む StringFormatFlags 列挙体を取得または設定します。 |
| [HotkeyPrefix](../../system.drawing/stringformat/hotkeyprefix/) { get; set; } | この StringFormat オブジェクトの HotkeyPrefix オブジェクトを取得または設定します。 |
| [LineAlignment](../../system.drawing/stringformat/linealignment/) { get; set; } | 水平平面上の行揃えを取得または設定します。 |
| [Trimming](../../system.drawing/stringformat/trimming/) { get; set; } | この StringFormat オブジェクトの StringTrimming 列挙体を取得または設定します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Clone](../../system.drawing/stringformat/clone/)() | この `StringFormat` オブジェクトの正確なコピーを作成します。 |
| [Dispose](../../system.drawing/stringformat/dispose/)() | この StringFormat オブジェクトが使用しているすべてのリソースを解放します。 |
| [GetTabStops](../../system.drawing/stringformat/gettabstops/)(out float) | この StringFormat オブジェクトのタブストップを取得します。 |
| [SetDigitSubstitution](../../system.drawing/stringformat/setdigitsubstitution/)(int, StringDigitSubstitute) | ローカル数字が西洋数字に置き換えられる際に使用される言語と方法を指定します。 |
| [SetMeasurableCharacterRanges](../../system.drawing/stringformat/setmeasurablecharacterranges/)(CharacterRange[]) | MeasureCharacterRanges メソッドの呼び出しで測定される文字範囲を表す CharacterRange 構造体の配列を指定します。 |
| [SetTabStops](../../system.drawing/stringformat/settabstops/)(float, float[]) | この StringFormat オブジェクトのタブストップを設定します。 |

### 参照

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


