---
title: "クラス Image"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Image クラス。Bitmap と Metafile の派生クラスに機能を提供する抽象基底クラスです。"
type: docs
weight: 550
url: /ja/net/aspose.drawing/image/
---
## Image class

Bitmap と Metafile の派生クラスに機能を提供する抽象基底クラスです。

```csharp
public abstract class Image : IDisposable
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Image](image/)() | `Image` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | この Image のビット単位の組み合わせを表す整数（[`ImageFlags`](../../aspose.drawing.imaging/imageflags/)）を取得します。 |
| abstract [FrameDimensionsList](../../aspose.drawing/image/framedimensionslist/) { get; } | この Image 内のフレームの次元を表す GUID の配列を取得します。 |
| abstract [Height](../../aspose.drawing/image/height/) { get; } | この Image の高さ（ピクセル単位）を取得します。 |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | この Image の水平解像度（インチあたりピクセル数）を取得します。 |
| abstract [Palette](../../aspose.drawing/image/palette/) { get; set; } | この Image に使用されるカラーパレットを取得または設定します。 |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | この画像の幅と高さを取得します。 |
| abstract [PixelFormat](../../aspose.drawing/image/pixelformat/) { get; } | この Image のピクセル形式を取得します。 |
| abstract [PropertyIdList](../../aspose.drawing/image/propertyidlist/) { get; } | この Image に保存されているプロパティ項目の ID を取得します。 |
| abstract [PropertyItems](../../aspose.drawing/image/propertyitems/) { get; } | この Image に保存されているすべてのプロパティ項目（メタデータの一部）を取得します。 |
| abstract [RawFormat](../../aspose.drawing/image/rawformat/) { get; } | この Image のファイル形式を取得します。 |
| [Size](../../aspose.drawing/image/size/) { get; } | この画像の幅と高さ（ピクセル単位）を取得します。 |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | 画像に関する追加データを提供するオブジェクトを取得または設定します。 |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | この Image の垂直解像度（インチあたりピクセル数）を取得します。 |
| abstract [Width](../../aspose.drawing/image/width/) { get; } | この Image の幅（ピクセル単位）を取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [FromFile](../../aspose.drawing/image/fromfile/)(string) | 指定されたファイルから Image を作成します。 |
| static [FromStream](../../aspose.drawing/image/fromstream/#fromstream)(Stream) | 指定されたデータストリームから Image を作成します。 |
| static [FromStream](../../aspose.drawing/image/fromstream/#fromstream_1)(Stream, bool) | 指定されたデータストリームから Image を作成します。そのストリームに埋め込まれたカラーマネジメント情報をオプションで使用します。 |
| [Clone](../../aspose.drawing/image/clone/)() | この Image の正確なコピーを作成します。 |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | この Image が使用しているすべてのリソースを解放します。 |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | 指定された単位で画像の境界を取得します。 |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | 指定された次元のフレーム数を返します。 |
| abstract [GetPropertyItem](../../aspose.drawing/image/getpropertyitem/)(int) | この Image から指定されたプロパティ項目を取得します。 |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | この Image のサムネイルを返します。 |
| abstract [RemovePropertyItem](../../aspose.drawing/image/removepropertyitem/)(int) | この Image から指定されたプロパティ項目を削除します。 |
| abstract [RotateFlip](../../aspose.drawing/image/rotateflip/)(RotateFlipType) | このメソッドは Image を回転、反転、または回転と反転を行います。 |
| [Save](../../aspose.drawing/image/save/#save_2)(string) | この Image を指定されたファイルまたはストリームに保存します。 |
| [Save](../../aspose.drawing/image/save/#save_1)(Stream, ImageFormat) | この image を指定された形式で指定されたストリームに保存します。 |
| [Save](../../aspose.drawing/image/save/#save_4)(string, ImageFormat) | この Image を指定された形式で指定されたファイルに保存します。 |
| [Save](../../aspose.drawing/image/save/#save)(Stream, ImageCodecInfo, EncoderParameters) | この image を指定されたストリームに、指定されたエンコーダーと画像エンコーダーパラメータを使用して保存します。 |
| [Save](../../aspose.drawing/image/save/#save_3)(string, ImageCodecInfo, EncoderParameters) | この Image を指定されたファイルに、指定されたエンコーダーと画像エンコーダーパラメータを使用して保存します。 |
| [SaveAdd](../../aspose.drawing/image/saveadd/#saveadd_1)(EncoderParameters) | 以前の Image.Save(...) メソッドの呼び出しで指定されたファイルまたはストリームにフレームを追加します。このメソッドを使用して、複数フレーム画像から選択したフレームを別の複数フレーム画像に保存します。 |
| [SaveAdd](../../aspose.drawing/image/saveadd/#saveadd)(Image, EncoderParameters) | 以前の Image.Save(...) メソッドの呼び出しで指定されたファイルまたはストリームにフレームを追加します。 |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | 次元とインデックスで指定されたフレームを選択します。 |
| abstract [SetPropertyItem](../../aspose.drawing/image/setpropertyitem/)(PropertyItem) | この Image にプロパティ項目（メタデータの一部）を格納します。 |
| static [FromHbitmap](../../aspose.drawing/image/fromhbitmap/)(IntPtr) | GDI ビットマップへのハンドルから Bitmap を作成します。 |
| static [GetPixelFormatSize](../../aspose.drawing/image/getpixelformatsize/)(PixelFormat) | 指定されたピクセル形式の、1 ピクセルあたりのビット数で表される色深度を返します。 |
| static [IsAlphaPixelFormat](../../aspose.drawing/image/isalphapixelformat/)(PixelFormat) | この Image のピクセル形式がアルファ情報を含むかどうかを示す値を返します。 |

## その他のメンバー

| 名前 | 説明 |
| --- | --- |
| delegate [GetThumbnailImageAbort](../../aspose.drawing/image.getthumbnailimageabort) | [`GetThumbnailImage`](./getthumbnailimage/) メソッドが実行を早期にキャンセルすべきかを判断するためのコールバックメソッドを提供します。 |

### 参照

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


