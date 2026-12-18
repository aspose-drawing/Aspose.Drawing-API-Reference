---
title: "クラス Bitmap"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Bitmap クラス。グラフィック画像のピクセルデータと属性からなるビットマップをカプセル化します。Bitmap はピクセルデータで定義された画像を操作するために使用されるオブジェクトです。"
type: docs
weight: 10
url: /ja/net/aspose.drawing/bitmap/
---
## Bitmap class

ビットマップをカプセル化します。ビットマップはグラフィック画像のピクセルデータと属性で構成されます。`Bitmap` はピクセルデータで定義された画像を操作するために使用されるオブジェクトです。

```csharp
public class Bitmap : Image
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Bitmap](bitmap/#constructor)(Image) | 指定された既存の画像から `Bitmap` クラスの新しいインスタンスを初期化します。 |
| [Bitmap](bitmap/#constructor_6)(Stream) | 指定されたデータストリームから `Bitmap` クラスの新しいインスタンスを初期化します。 |
| [Bitmap](bitmap/#constructor_8)(string) | 指定されたファイルから `Bitmap` クラスの新しいインスタンスを初期化します。 |
| [Bitmap](bitmap/#constructor_1)(Image, Size) | 指定された既存の画像から、指定されたサイズにスケーリングされた `Bitmap` クラスの新しいインスタンスを初期化します。 |
| [Bitmap](bitmap/#constructor_3)(int, int) | 指定されたサイズで `Bitmap` クラスの新しいインスタンスを初期化します。 |
| [Bitmap](bitmap/#constructor_7)(Stream, bool) | 指定されたデータストリームから `Bitmap` クラスの新しいインスタンスを初期化します。 |
| [Bitmap](bitmap/#constructor_9)(string, bool) | 指定されたファイルから `Bitmap` クラスの新しいインスタンスを初期化します。 |
| [Bitmap](bitmap/#constructor_2)(Image, int, int) | 指定された既存の画像から、指定されたサイズにスケーリングされた `Bitmap` クラスの新しいインスタンスを初期化します。 |
| [Bitmap](bitmap/#constructor_4)(int, int, PixelFormat) | 指定されたサイズとフォーマットで `Bitmap` クラスの新しいインスタンスを初期化します。 |
| [Bitmap](bitmap/#constructor_5)(int, int, int, PixelFormat, int[]) | 指定されたサイズとピクセルデータで `Bitmap` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | この Image のビット単位の組み合わせを表す整数（[`ImageFlags`](../../aspose.drawing.imaging/imageflags/)）を取得します。 |
| override [FrameDimensionsList](../../aspose.drawing/bitmap/framedimensionslist/) { get; } | この Image 内のフレームの次元を表す GUID の配列を取得します。 |
| override [Height](../../aspose.drawing/bitmap/height/) { get; } | この Bitmap の高さ（ピクセル単位）を取得します。 |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | この Image の水平解像度（インチあたりピクセル数）を取得します。 |
| override [Palette](../../aspose.drawing/bitmap/palette/) { get; set; } | この Image に使用されるカラーパレットを取得または設定します。 |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | この画像の幅と高さを取得します。 |
| override [PixelFormat](../../aspose.drawing/bitmap/pixelformat/) { get; } | この Image のピクセル形式を取得します。 |
| override [PropertyIdList](../../aspose.drawing/bitmap/propertyidlist/) { get; } | この Image に保存されているプロパティ項目の ID を取得します。 |
| override [PropertyItems](../../aspose.drawing/bitmap/propertyitems/) { get; } | この Image に保存されているすべてのプロパティ項目（メタデータの一部）を取得します。 |
| override [RawFormat](../../aspose.drawing/bitmap/rawformat/) { get; } | この Image のファイル形式を取得します。 |
| [Size](../../aspose.drawing/image/size/) { get; } | この画像の幅と高さ（ピクセル単位）を取得します。 |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | 画像に関する追加データを提供するオブジェクトを取得または設定します。 |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | この Image の垂直解像度（インチあたりピクセル数）を取得します。 |
| override [Width](../../aspose.drawing/bitmap/width/) { get; } | この Bitmap の幅（ピクセル単位）を取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | この Image の正確なコピーを作成します。 |
| [Clone](../../aspose.drawing/bitmap/clone/#clone)(Rectangle, PixelFormat) | Rectangle 構造体で定義され、指定された PixelFormat 列挙体を使用したこの Bitmap のセクションのコピーを作成します。 |
| [Clone](../../aspose.drawing/bitmap/clone/#clone_1)(RectangleF, PixelFormat) | 指定された PixelFormat 列挙体で定義されたこの Bitmap のセクションのコピーを作成します。 |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | この Image が使用しているすべてのリソースを解放します。 |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | 指定された単位で画像の境界を取得します。 |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | 指定された次元のフレーム数を返します。 |
| [GetPixel](../../aspose.drawing/bitmap/getpixel/)(int, int) | この Bitmap の指定されたピクセルの色を取得します。 |
| override [GetPropertyItem](../../aspose.drawing/bitmap/getpropertyitem/)(int) | この Image から指定されたプロパティ項目を取得します。 |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | この Image のサムネイルを返します。 |
| [LockBits](../../aspose.drawing/bitmap/lockbits/)(Rectangle, ImageLockMode, PixelFormat) | Bitmap をシステムメモリにロックします。 |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent)() | この Bitmap の指定された色を透明にします。 |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent_1)(Color) | この Bitmap の指定された色を透明にします。 |
| [ReadArgb32Pixels](../../aspose.drawing/bitmap/readargb32pixels/)(int[]) | ARGB32 形式のビットマップピクセルを指定された配列に読み取ります。 |
| override [RemovePropertyItem](../../aspose.drawing/bitmap/removepropertyitem/)(int) | この Image から指定されたプロパティ項目を削除します。 |
| override [RotateFlip](../../aspose.drawing/bitmap/rotateflip/)(RotateFlipType) | このメソッドは Image を回転、反転、または回転と反転を行います。 |
| [Save](../../aspose.drawing/image/save/)(string) | この Image を指定されたファイルまたはストリームに保存します。 |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | この image を指定された形式で指定されたストリームに保存します。 |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | この Image を指定された形式で指定されたファイルに保存します。 |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | この image を指定されたストリームに、指定されたエンコーダーと画像エンコーダーパラメータを使用して保存します。 |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | この Image を指定されたファイルに、指定されたエンコーダーと画像エンコーダーパラメータを使用して保存します。 |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | 以前の Image.Save(...) メソッドの呼び出しで指定されたファイルまたはストリームにフレームを追加します。このメソッドを使用して、複数フレーム画像から選択したフレームを別の複数フレーム画像に保存します。 |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | 以前の Image.Save(...) メソッドの呼び出しで指定されたファイルまたはストリームにフレームを追加します。 |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | 次元とインデックスで指定されたフレームを選択します。 |
| [SetPixel](../../aspose.drawing/bitmap/setpixel/)(int, int, Color) | この Bitmap の指定されたピクセルの色を設定します。 |
| override [SetPropertyItem](../../aspose.drawing/bitmap/setpropertyitem/)(PropertyItem) | この Image にプロパティ項目（メタデータの一部）を格納します。 |
| [SetResolution](../../aspose.drawing/bitmap/setresolution/)(float, float) | この Bitmap の解像度を設定します。 |
| [UnlockBits](../../aspose.drawing/bitmap/unlockbits/)(BitmapData) | この Bitmap をシステムメモリからアンロックします。 |
| [WriteArgb32Pixels](../../aspose.drawing/bitmap/writeargb32pixels/)(int[]) | ビットマップにピクセルを書き込みます。 |

### 参照

* class [Image](../image/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


