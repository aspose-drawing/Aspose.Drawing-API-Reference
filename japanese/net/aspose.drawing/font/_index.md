---
title: "クラス Font"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Font クラス。フォントの顔、サイズ、スタイル属性など、テキストの特定の書式を定義します。このクラスは継承できません。"
type: docs
weight: 470
url: /ja/net/aspose.drawing/font/
---
## Font class

フォントの種類、サイズ、スタイル属性など、テキストの特定のフォーマットを定義します。このクラスは継承できません。

```csharp
public sealed class Font : IDisposable
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Font](font/#constructor)(Font, FontStyle) | 指定された既存の Font と FontStyle 列挙体を使用して `Font` クラスの新しいインスタンスを初期化します.. |
| [Font](font/#constructor_1)(FontFamily, float) | `Font` クラスの新しいインスタンスを初期化します。 |
| [Font](font/#constructor_7)(string, float) | 指定されたサイズを使用して `Font` クラスの新しいインスタンスを初期化します。 |
| [Font](font/#constructor_2)(FontFamily, float, FontStyle) | 指定されたサイズとスタイルを使用して `Font` クラスの新しいインスタンスを初期化します.. |
| [Font](font/#constructor_6)(FontFamily, float, GraphicsUnit) | 指定されたサイズと単位を使用して `Font` クラスの新しいインスタンスを初期化します。スタイルを Regular に設定します。 |
| [Font](font/#constructor_8)(string, float, FontStyle) | 指定されたサイズとスタイルを使用して `Font` クラスの新しいインスタンスを初期化します。 |
| [Font](font/#constructor_12)(string, float, GraphicsUnit) | 指定されたサイズと単位を使用して `Font` クラスの新しいインスタンスを初期化します。スタイルは Regular に設定されます。 |
| [Font](font/#constructor_3)(FontFamily, float, FontStyle, GraphicsUnit) | 指定されたサイズ、スタイル、単位を使用して `Font` クラスの新しいインスタンスを初期化します。 |
| [Font](font/#constructor_9)(string, float, FontStyle, GraphicsUnit) | 指定されたサイズ、スタイル、単位を使用して `Font` クラスの新しいインスタンスを初期化します。 |
| [Font](font/#constructor_4)(FontFamily, float, FontStyle, GraphicsUnit, byte) | 指定されたサイズ、スタイル、単位、文字セットを使用して `Font` クラスの新しいインスタンスを初期化します.. |
| [Font](font/#constructor_10)(string, float, FontStyle, GraphicsUnit, byte) | 指定されたサイズ、スタイル、単位、文字セットを使用して `Font` クラスの新しいインスタンスを初期化します。 |
| [Font](font/#constructor_5)(FontFamily, float, FontStyle, GraphicsUnit, byte, bool) | 指定されたサイズ、スタイル、単位、文字セットを使用して `Font` クラスの新しいインスタンスを初期化します.. |
| [Font](font/#constructor_11)(string, float, FontStyle, GraphicsUnit, byte, bool) | 指定されたサイズ、スタイル、単位、文字セットを使用して `Font` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Bold](../../aspose.drawing/font/bold/) { get; } | この Font が太字かどうかを示す値を取得します。 |
| [FontFamily](../../aspose.drawing/font/fontfamily/) { get; } | この Font に関連付けられた FontFamily を取得します。 |
| [GdiCharSet](../../aspose.drawing/font/gdicharset/) { get; } | この Font が使用する GDI 文字セットを指定するバイト値を取得します。 |
| [GdiVerticalFont](../../aspose.drawing/font/gdiverticalfont/) { get; } | この Font が GDI 縦書きフォントから派生しているかどうかを示す値を取得します.. |
| [Height](../../aspose.drawing/font/height/) { get; } | このフォントの行間隔を取得します。 |
| [IsSystemFont](../../aspose.drawing/font/issystemfont/) { get; } | フォントが SystemFonts のメンバーかどうかを示す値を取得します。 |
| [Italic](../../aspose.drawing/font/italic/) { get; } | この Font がイタリック体かどうかを示す値を取得します。 |
| [Name](../../aspose.drawing/font/name/) { get; } | この Font のフェイス名を取得します。 |
| [OriginalFontName](../../aspose.drawing/font/originalfontname/) { get; } | 元々指定されたフォントの名前を取得します。 |
| [Size](../../aspose.drawing/font/size/) { get; } | Unit プロパティで指定された単位で測定されたこの Font の em サイズを取得します。 |
| [SizeInPoints](../../aspose.drawing/font/sizeinpoints/) { get; } | この Font のポイント単位の em サイズを取得します。 |
| [Strikeout](../../aspose.drawing/font/strikeout/) { get; } | この Font がフォントに横線を指定しているかどうかを示す値を取得します。 |
| [Style](../../aspose.drawing/font/style/) { get; } | このフォントのスタイル情報を取得します。 |
| [SystemFontName](../../aspose.drawing/font/systemfontname/) { get; } | IsSystemFont プロパティが true を返す場合、システムフォントの名前を取得します。 |
| [Underline](../../aspose.drawing/font/underline/) { get; } | このフォントが下線付きかどうかを示す値を取得します。 |
| [Unit](../../aspose.drawing/font/unit/) { get; } | このフォントの測定単位を取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Clone](../../aspose.drawing/font/clone/)() | このフォントの正確なコピーを作成します。 |
| [Dispose](../../aspose.drawing/font/dispose/)() | このフォントが使用しているすべてのリソースを解放します。 |
| override [Equals](../../aspose.drawing/font/equals/)(object) | 指定されたオブジェクトがフォントであり、FontFamily、GdiVerticalFont、GdiCharSet、Style、Size、Unit プロパティの値がこのフォントと同じかどうかを示します。 |
| override [GetHashCode](../../aspose.drawing/font/gethashcode/)() | このフォントのハッシュコードを取得します。 |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight)() | このフォントの行間（ピクセル単位）を返します。 |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight_2)(float) | 指定された垂直解像度のデバイスに描画されたときの、このフォントの高さ（ピクセル単位）を返します。 |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight_1)(Graphics) | 指定された Graphics の現在の単位で、このフォントの行間を返します。 |
| override [ToString](../../aspose.drawing/font/tostring/)() | このフォントの人間が読みやすい文字列表現を返します。 |

### 参照

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


