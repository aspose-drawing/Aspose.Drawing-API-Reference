---
title: "クラス FontFamily"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.FontFamily クラス。基本的なデザインが似ており、スタイルにいくつかのバリエーションがあるフォントファミリーのグループを定義します。このクラスは継承できません。"
type: docs
weight: 480
url: /ja/net/aspose.drawing/fontfamily/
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
| static [GenericMonospace](../../aspose.drawing/fontfamily/genericmonospace/) { get; } | 汎用の等幅 FontFamily を取得します。 |
| static [GenericSansSerif](../../aspose.drawing/fontfamily/genericsansserif/) { get; } | 汎用のサンセリフ FontFamily オブジェクトを取得します。 |
| static [GenericSerif](../../aspose.drawing/fontfamily/genericserif/) { get; } | 汎用のセリフ FontFamily を取得します。 |
| [Name](../../aspose.drawing/fontfamily/name/) { get; } | この FontFamily の名前を取得します。 |
| static [Families](../../aspose.drawing/fontfamily/families/) { get; } | 現在のグラフィックスコンテキストに関連付けられたすべての FontFamily オブジェクトを含む配列を取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Dispose](../../aspose.drawing/fontfamily/dispose/)() | この FontFamily が使用しているすべてのリソースを解放します。 |
| override [Equals](../../aspose.drawing/fontfamily/equals/)(object) | 指定されたオブジェクトが FontFamily であり、この FontFamily と同一かどうかを示します。 |
| [GetCellAscent](../../aspose.drawing/fontfamily/getcellascent/)(FontStyle) | 指定されたスタイルの FontFamily のセル上昇量（デザイン単位）を返します。 |
| [GetCellDescent](../../aspose.drawing/fontfamily/getcelldescent/)(FontStyle) | 指定されたスタイルの FontFamily のセル下降量（デザイン単位）を返します。 |
| [GetEmHeight](../../aspose.drawing/fontfamily/getemheight/)(FontStyle) | 指定されたスタイルの EM スクエアの高さ（フォントデザイン単位）を取得します。 |
| override [GetHashCode](../../aspose.drawing/fontfamily/gethashcode/)() | この FontFamily のハッシュコードを取得します。 |
| [GetLineSpacing](../../aspose.drawing/fontfamily/getlinespacing/)(FontStyle) | 指定されたスタイルの FontFamily の行間隔（デザイン単位）を返します。行間隔は、連続する 2 行のテキストのベースライン間の垂直距離です。 |
| [GetName](../../aspose.drawing/fontfamily/getname/)(int) | 指定された言語でこの FontFamily の名前を返します。 |
| [IsStyleAvailable](../../aspose.drawing/fontfamily/isstyleavailable/)(FontStyle) | 指定された FontStyle 列挙体が利用可能かどうかを示します。 |

### 参照

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


