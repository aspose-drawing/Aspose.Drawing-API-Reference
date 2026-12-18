---
title: "クラス Icon"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Icon クラス。オブジェクトを表すために使用される小さなビットマップ画像である Windows アイコンを表します。アイコンは透明ビットマップと考えることができ、サイズはシステムによって決定されます。"
type: docs
weight: 540
url: /ja/net/aspose.drawing/icon/
---
## Icon class

Windows アイコンを表します。これはオブジェクトを表すために使用される小さなビットマップ画像です。アイコンは透明ビットマップと考えることができますが、サイズはシステムによって決定されます。

```csharp
public sealed class Icon : ICloneable, IDisposable, ISerializable
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Icon](icon/#constructor_2)(Stream) | 指定されたデータストリームから `Icon` クラスの新しいインスタンスを初期化します。 |
| [Icon](icon/#constructor_5)(string) | 指定されたファイル名から `Icon` クラスの新しいインスタンスを初期化します。 |
| [Icon](icon/#constructor)(Icon, Size) | `Icon` クラスの新しいインスタンスを初期化し、要求されたサイズに一致するアイコンのバージョンを検索しようとします。 |
| [Icon](icon/#constructor_3)(Stream, Size) | 指定されたサイズで、指定されたストリームから `Icon` クラスの新しいインスタンスを初期化します。 |
| [Icon](icon/#constructor_6)(string, Size) | 指定されたサイズで、指定されたファイルから `Icon` クラスの新しいインスタンスを初期化します。 |
| [Icon](icon/#constructor_8)(Type, string) | 指定されたアセンブリ内のリソースから `Icon` クラスの新しいインスタンスを初期化します。 |
| [Icon](icon/#constructor_1)(Icon, int, int) | `Icon` クラスの新しいインスタンスを初期化し、要求されたサイズに一致するアイコンのバージョンを検索しようとします。。 |
| [Icon](icon/#constructor_4)(Stream, int, int) | 指定されたデータストリームから、指定された幅と高さで `Icon` クラスの新しいインスタンスを初期化します。 |
| [Icon](icon/#constructor_7)(string, int, int) | 指定されたファイルから、指定された幅と高さで `Icon` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Handle](../../aspose.drawing/icon/handle/) { get; } | この Icon のハンドルを取得します。これはハンドルのコピーではありません。解放しないでください。 |
| [Height](../../aspose.drawing/icon/height/) { get; } | この Icon の高さを取得します。 |
| [Size](../../aspose.drawing/icon/size/) { get; } | この Icon のサイズを取得します。 |
| [Width](../../aspose.drawing/icon/width/) { get; } | この Icon の幅を取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [ExtractAssociatedIcon](../../aspose.drawing/icon/extractassociatedicon/)(string) | 指定されたファイルに含まれる画像のアイコン表現を返します。 |
| static [FromHandle](../../aspose.drawing/icon/fromhandle/)(IntPtr) | 指定された Windows のアイコンハンドル (HICON) から GDI+ アイコンを作成します。 |
| [Clone](../../aspose.drawing/icon/clone/)() | Icon をクローンし、重複した画像を作成します。 |
| [Dispose](../../aspose.drawing/icon/dispose/)() | アンマネージド リソースの解放、リリース、またはリセットに関連するアプリケーション定義のタスクを実行します。 |
| [Save](../../aspose.drawing/icon/save/)(Stream) | この Icon を指定された出力ストリームに保存します。 |
| [ToBitmap](../../aspose.drawing/icon/tobitmap/)() | この Icon を GDI+ ビットマップに変換します。 |
| override [ToString](../../aspose.drawing/icon/tostring/)() | Icon を説明する人間が読める文字列を取得します。 |

### 参照

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


