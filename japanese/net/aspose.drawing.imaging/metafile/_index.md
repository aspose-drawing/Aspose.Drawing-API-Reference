---
title: "クラス Metafile"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Imaging.Metafile クラス。グラフィック メタファイルを定義します。メタファイルは、記録、構築、再生、表示できる一連のグラフィック操作を記述するレコードを含みます。このクラスは継承できません。"
type: docs
weight: 770
url: /ja/net/aspose.drawing.imaging/metafile/
---
## Metafile class

グラフィック メタファイルを定義します。メタファイルは、記録（構築）および再生（表示）できる一連のグラフィック操作を記述するレコードを含みます。このクラスは継承できません。

```csharp
public sealed class Metafile : Image
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Metafile](metafile/#constructor_2)(Stream) | 指定されたデータストリームから `Metafile` クラスの新しいインスタンスを初期化します。 |
| [Metafile](metafile/#constructor_6)(string) | 指定されたファイル名から `Metafile` クラスの新しいインスタンスを初期化します。 |
| [Metafile](metafile/#constructor_1)(IntPtr, bool) | 指定されたハンドルから `Metafile` クラスの新しいインスタンスを初期化します。 |
| [Metafile](metafile/#constructor)(IntPtr, EmfType) | デバイス コンテキストへの指定されたハンドルと、Metafile の形式を指定する EmfType 列挙体から `Metafile` クラスの新しいインスタンスを初期化します。 |
| [Metafile](metafile/#constructor_3)(Stream, IntPtr) | 指定されたデータストリームとデバイス コンテキストへの Windows ハンドルから `Metafile` クラスの新しいインスタンスを初期化します。 /&gt;. |
| [Metafile](metafile/#constructor_7)(string, IntPtr) | 指定されたファイル名から `Metafile` クラスの新しいインスタンスを初期化します。 |
| [Metafile](metafile/#constructor_4)(Stream, IntPtr, EmfType) | 指定されたデータストリーム、デバイス コンテキストへの Windows ハンドル、および Metafile の形式を指定する EmfType 列挙体から `Metafile` クラスの新しいインスタンスを初期化します。 |
| [Metafile](metafile/#constructor_5)(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) | 指定されたデータストリーム、デバイス コンテキストへの Windows ハンドル、および Metafile の形式を指定する EmfType 列挙体から `Metafile` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | この Image に対する [`ImageFlags`](../imageflags/) のビット単位の組み合わせを表す整数を取得します。 |
| override [FrameDimensionsList](../../aspose.drawing.imaging/metafile/framedimensionslist/) { get; } | この Image 内のフレームの次元を表す GUID の配列を取得します。 |
| override [Height](../../aspose.drawing.imaging/metafile/height/) { get; } | この Metafile の高さ（ピクセル単位）を取得します。 |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | この Image の水平解像度（インチあたりピクセル数）を取得します。 |
| override [Palette](../../aspose.drawing.imaging/metafile/palette/) { get; set; } | この Image に使用されるカラーパレットを取得または設定します。 |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | この画像の幅と高さを取得します。 |
| override [PixelFormat](../../aspose.drawing.imaging/metafile/pixelformat/) { get; } | この Image のピクセル形式を取得します。 |
| override [PropertyIdList](../../aspose.drawing.imaging/metafile/propertyidlist/) { get; } | この Image に保存されているプロパティ項目の ID を取得します。 |
| override [PropertyItems](../../aspose.drawing.imaging/metafile/propertyitems/) { get; } | この Image に保存されているすべてのプロパティ項目（メタデータの一部）を取得します。 |
| override [RawFormat](../../aspose.drawing.imaging/metafile/rawformat/) { get; } | この Image のファイル形式を取得します。 |
| [Size](../../aspose.drawing/image/size/) { get; } | この画像の幅と高さ（ピクセル単位）を取得します。 |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | 画像に関する追加データを提供するオブジェクトを取得または設定します。 |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | この Image の垂直解像度（インチあたりピクセル数）を取得します。 |
| override [Width](../../aspose.drawing.imaging/metafile/width/) { get; } | この Metafile の幅（ピクセル単位）を取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | この Image の正確なコピーを作成します。 |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | この Image が使用しているすべてのリソースを解放します。 |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | 指定された単位で画像の境界を取得します。 |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | 指定された次元のフレーム数を返します。 |
| [GetHenhmetafile](../../aspose.drawing.imaging/metafile/gethenhmetafile/)() | 拡張メタファイルへの Windows ハンドルを返します。 |
| [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/)() | この Metafile に関連付けられた MetafileHeader を返します。 |
| override [GetPropertyItem](../../aspose.drawing.imaging/metafile/getpropertyitem/)(int) | この Image から指定されたプロパティ項目を取得します。 |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | この Image のサムネイルを返します。 |
| [PlayRecord](../../aspose.drawing.imaging/metafile/playrecord/)(EmfPlusRecordType, int, int, byte[]) | 個々のメタファイル レコードを再生します。 |
| override [RemovePropertyItem](../../aspose.drawing.imaging/metafile/removepropertyitem/)(int) | この Image から指定されたプロパティ項目を削除します。 |
| override [RotateFlip](../../aspose.drawing.imaging/metafile/rotateflip/)(RotateFlipType) | このメソッドは Image を回転、反転、または回転と反転を行います。 |
| [Save](../../aspose.drawing/image/save/)(string) | この Image を指定されたファイルまたはストリームに保存します。 |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | この image を指定された形式で指定されたストリームに保存します。 |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | この Image を指定された形式で指定されたファイルに保存します。 |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | この image を指定されたストリームに、指定されたエンコーダーと画像エンコーダーパラメータを使用して保存します。 |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | この Image を指定されたファイルに、指定されたエンコーダーと画像エンコーダーパラメータを使用して保存します。 |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | 以前の Image.Save(...) メソッドの呼び出しで指定されたファイルまたはストリームにフレームを追加します。このメソッドを使用して、複数フレーム画像から選択したフレームを別の複数フレーム画像に保存します。 |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | 以前の Image.Save(...) メソッドの呼び出しで指定されたファイルまたはストリームにフレームを追加します。 |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | 次元とインデックスで指定されたフレームを選択します。 |
| override [SetPropertyItem](../../aspose.drawing.imaging/metafile/setpropertyitem/)(PropertyItem) | この Image にプロパティ項目（メタデータの一部）を格納します。 |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader)(Stream) | 指定された Metafile に関連付けられた MetafileHeader を返します。 |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader_1)(string) | 指定された Metafile に関連付けられた MetafileHeader を返します。 |

### 参照

* class [Image](../../aspose.drawing/image/)
* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


