---
title: "クラス FontFamily"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "System.Drawing.FontFamily クラス。基本的なデザインが似ており、スタイルにいくつかのバリエーションがあるフォントファミリのグループを定義します。このクラスは継承できません。"
type: docs
weight: 500
url: /ja/net/system.drawing/fontfamily/
---
## FontFamily class

類似した基本デザインとスタイルのバリエーションを持つフォントファミリのグループを定義します。このクラスは継承できません。

```csharp
public sealed class FontFamily : IDisposable
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [FontFamily](fontfamily/#constructor)(string) | `FontFamily` クラスの新しいインスタンスを指定された名前で初期化します。 |
| [FontFamily](fontfamily/#constructor_1)(string, FontCollection) | `FontFamily` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| static [GenericMonospace](../../system.drawing/fontfamily/genericmonospace/) { get; } | 汎用の等幅 FontFamily を取得します。 |
| static [GenericSansSerif](../../system.drawing/fontfamily/genericsansserif/) { get; } | 汎用のサンセリフ FontFamily オブジェクトを取得します。 |
| static [GenericSerif](../../system.drawing/fontfamily/genericserif/) { get; } | 汎用のセリフ FontFamily を取得します。 |
| [Name](../../system.drawing/fontfamily/name/) { get; } | この FontFamily の名前を取得します。 |
| static [Families](../../system.drawing/fontfamily/families/) { get; } | 現在のグラフィックスコンテキストに関連付けられたすべての FontFamily オブジェクトを含む配列を取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Dispose](../../system.drawing/fontfamily/dispose/)() | この FontFamily が使用しているすべてのリソースを解放します。 |
| override [Equals](../../system.drawing/fontfamily/equals/)(object) | 指定されたオブジェクトが FontFamily であり、この FontFamily と同一かどうかを示します。 |
| [GetCellAscent](../../system.drawing/fontfamily/getcellascent/)(FontStyle) | 指定されたスタイルの FontFamily のセル上昇量（デザイン単位）を返します。 |
| [GetCellDescent](../../system.drawing/fontfamily/getcelldescent/)(FontStyle) | 指定されたスタイルの FontFamily のセル下降量（デザイン単位）を返します。 |
| [GetEmHeight](../../system.drawing/fontfamily/getemheight/)(FontStyle) | 指定されたスタイルの EM スクエアの高さ（フォントデザイン単位）を取得します。 |
| override [GetHashCode](../../system.drawing/fontfamily/gethashcode/)() | この FontFamily のハッシュコードを取得します。 |
| [GetLineSpacing](../../system.drawing/fontfamily/getlinespacing/)(FontStyle) | 指定されたスタイルの FontFamily の行間隔（デザイン単位）を返します。行間隔は、連続する 2 行のテキストのベースライン間の垂直距離です。 |
| [GetName](../../system.drawing/fontfamily/getname/)(int) | 指定された言語でこの FontFamily の名前を返します。 |
| [IsStyleAvailable](../../system.drawing/fontfamily/isstyleavailable/)(FontStyle) | 指定された FontStyle 列挙体が利用可能かどうかを示します。 |

### 参照

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


