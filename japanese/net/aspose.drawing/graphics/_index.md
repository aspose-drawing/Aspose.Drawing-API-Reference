---
title: "クラス Graphics"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Graphics クラス。描画サーフェスをカプセル化します。"
type: docs
weight: 500
url: /ja/net/aspose.drawing/graphics/
---
## Graphics class

描画サーフェスをカプセル化します。

```csharp
public class Graphics : IDisposable
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Clip](../../aspose.drawing/graphics/clip/) { get; set; } | この Graphics の描画領域を制限する Region を取得または設定します。 |
| [ClipBounds](../../aspose.drawing/graphics/clipbounds/) { get; } | この `Graphics` のクリッピング領域を境界付けする [`RectangleF`](../rectanglef/) 構造体を取得します。 |
| [CompositingMode](../../aspose.drawing/graphics/compositingmode/) { get; set; } | 合成画像がこの Graphics に描画される方法を指定する値を取得または設定します。 |
| [CompositingQuality](../../aspose.drawing/graphics/compositingquality/) { get; set; } | この Graphics に描画される合成画像のレンダリング品質を取得または設定します。 |
| [DpiX](../../aspose.drawing/graphics/dpix/) { get; } | この Graphics の水平解像度を取得します。 |
| [DpiY](../../aspose.drawing/graphics/dpiy/) { get; } | この Graphics の垂直解像度を取得します。 |
| [InterpolationMode](../../aspose.drawing/graphics/interpolationmode/) { get; set; } | この Graphics に関連付けられた補間モードを取得または設定します。 |
| [IsClipEmpty](../../aspose.drawing/graphics/isclipempty/) { get; } | この Graphics のクリッピング領域が空かどうかを示す値を取得します。 |
| [IsVisibleClipEmpty](../../aspose.drawing/graphics/isvisibleclipempty/) { get; } | この Graphics の可視クリッピング領域が空かどうかを示す値を取得します。 |
| [PageScale](../../aspose.drawing/graphics/pagescale/) { get; set; } | この Graphics の世界単位とページ単位間のスケーリングを取得または設定します。 |
| [PageUnit](../../aspose.drawing/graphics/pageunit/) { get; set; } | この Graphics のページ座標に使用される測定単位を取得または設定します。 |
| [PixelOffsetMode](../../aspose.drawing/graphics/pixeloffsetmode/) { get; set; } | この Graphics のレンダリング中にピクセルがどのようにオフセットされるかを指定する値を取得または設定します。 |
| [RenderingOrigin](../../aspose.drawing/graphics/renderingorigin/) { get; set; } | この Graphics のレンダリング原点を取得または設定します（ディザリングおよびハッチブラシ用）。 |
| [SmoothingMode](../../aspose.drawing/graphics/smoothingmode/) { get; set; } | この Graphics のレンダリング品質を取得または設定します。 |
| [TextContrast](../../aspose.drawing/graphics/textcontrast/) { get; set; } | テキストのレンダリングに対するガンマ補正値を取得または設定します。 |
| [TextRenderingHint](../../aspose.drawing/graphics/textrenderinghint/) { get; set; } | この Graphics に関連付けられたテキストのレンダリングモードを取得または設定します。 |
| [Transform](../../aspose.drawing/graphics/transform/) { get; set; } | この Graphics の幾何学的ワールド変換のコピーを取得または設定します。 |
| [VisibleClipBounds](../../aspose.drawing/graphics/visibleclipbounds/) { get; } | この Graphics の可視クリッピング領域の境界矩形を取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [FromHwnd](../../aspose.drawing/graphics/fromhwnd/)(IntPtr) | 指定されたウィンドウハンドルから新しい Graphics を作成します。 |
| static [FromImage](../../aspose.drawing/graphics/fromimage/)(Image) | 指定された Image から新しい Graphics を作成します。 |
| [AddMetafileComment](../../aspose.drawing/graphics/addmetafilecomment/)(byte[]) | 現在の Metafile にコメントを追加します。 |
| [BeginContainer](../../aspose.drawing/graphics/begincontainer/#begincontainer)() | この Graphics の現在の状態でグラフィック コンテナを保存し、新しいグラフィック コンテナを開いて使用します。 |
| [BeginContainer](../../aspose.drawing/graphics/begincontainer/#begincontainer_1)(Rectangle, Rectangle, GraphicsUnit) | この Graphics の現在の状態でグラフィック コンテナを保存し、指定されたスケール変換を持つ新しいグラフィック コンテナを開いて使用します。 |
| [BeginContainer](../../aspose.drawing/graphics/begincontainer/#begincontainer_2)(RectangleF, RectangleF, GraphicsUnit) | この Graphics の現在の状態でグラフィック コンテナを保存し、指定されたスケール変換を持つ新しいグラフィック コンテナを開いて使用します。 |
| [Clear](../../aspose.drawing/graphics/clear/)(Color) | 描画面全体をクリアし、指定された背景色で塗りつぶします。 |
| [CopyFromScreen](../../aspose.drawing/graphics/copyfromscreen/#copyfromscreen)(Point, Point, Size) | 画面から Graphics の描画面へ、ピクセルの矩形に対応するカラー データのビットブロック転送を実行します。 |
| [CopyFromScreen](../../aspose.drawing/graphics/copyfromscreen/#copyfromscreen_1)(Point, Point, Size, CopyPixelOperation) | 画面から Graphics の描画面へ、ピクセルの矩形に対応するカラー データのビットブロック転送を実行します。 |
| [CopyFromScreen](../../aspose.drawing/graphics/copyfromscreen/#copyfromscreen_2)(int, int, int, int, Size, CopyPixelOperation) | 画面から Graphics の描画面へ、ピクセルの矩形に対応するカラー データのビットブロック転送を実行します。 |
| [Dispose](../../aspose.drawing/graphics/dispose/)() | この Graphics が使用しているすべてのリソースを解放します。 |
| [DrawArc](../../aspose.drawing/graphics/drawarc/#drawarc)(Pen, RectangleF, float, float) | RectangleF 構造体で指定された楕円の一部を表す弧を描画します。 |
| [DrawArc](../../aspose.drawing/graphics/drawarc/#drawarc_1)(Pen, float, float, float, float, float, float) | 座標のペア、幅、高さで指定された楕円の一部を表す弧を描画します。 |
| [DrawBezier](../../aspose.drawing/graphics/drawbezier/#drawbezier)(Pen, PointF, PointF, PointF, PointF) | 4 つの PointF 構造体で定義されたベジェ スプラインを描画します。 |
| [DrawBezier](../../aspose.drawing/graphics/drawbezier/#drawbezier_1)(Pen, float, float, float, float, float, float, float, float) | 点を表す 4 つの座標ペアで定義されたベジェ スプラインを描画します。 |
| [DrawBeziers](../../aspose.drawing/graphics/drawbeziers/#drawbeziers)(Pen, PointF[]) | Point 構造体の配列からベジェ スプラインの系列を描画します。 |
| [DrawBeziers](../../aspose.drawing/graphics/drawbeziers/#drawbeziers_1)(Pen, Point[]) | PointF 構造体の配列からベジェ スプラインの系列を描画します。 |
| [DrawClosedCurve](../../aspose.drawing/graphics/drawclosedcurve/#drawclosedcurve)(Pen, PointF[]) | PointF 構造体の配列で定義された閉じたカーディナル スプラインを描画します。 |
| [DrawClosedCurve](../../aspose.drawing/graphics/drawclosedcurve/#drawclosedcurve_2)(Pen, Point[]) | Point 構造体の配列で定義された閉じたカーディナル スプラインを描画します。 |
| [DrawClosedCurve](../../aspose.drawing/graphics/drawclosedcurve/#drawclosedcurve_1)(Pen, PointF[], float, FillMode) | 指定されたテンションを使用して、PointF 構造体の配列で定義された閉じたカーディナル スプラインを描画します。 |
| [DrawClosedCurve](../../aspose.drawing/graphics/drawclosedcurve/#drawclosedcurve_3)(Pen, Point[], float, FillMode) | 指定されたテンションを使用して、Point 構造体の配列で定義された閉じたカーディナル スプラインを描画します。 |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve)(Pen, PointF[]) | 指定された PointF 構造体の配列を通ってカーディナル スプラインを描画します。 |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_4)(Pen, Point[]) | 指定された Point 構造体の配列を通ってカーディナル スプラインを描画します。 |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_3)(Pen, PointF[], float) | 指定された張力を使用して、指定された PointF 構造体の配列を通ってカーディナル スプラインを描画します。 |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_6)(Pen, Point[], float) | 指定された張力を使用して、指定された Point 構造体の配列を通ってカーディナル スプラインを描画します。 |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_1)(Pen, PointF[], int, int) | 指定された張力を使用して、指定された PointF 構造体の配列を通ってカーディナル スプラインを描画します。描画は配列の先頭からオフセットして開始されます。 |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_2)(Pen, PointF[], int, int, float) | 指定された張力を使用して、指定された PointF 構造体の配列を通ってカーディナル スプラインを描画します。描画は配列の先頭からオフセットして開始されます。 |
| [DrawCurve](../../aspose.drawing/graphics/drawcurve/#drawcurve_5)(Pen, Point[], int, int, float) | 指定された張力を使用して、指定された Point 構造体の配列を通ってカーディナル スプラインを描画します。描画は配列の先頭からオフセットして開始されます。 |
| [DrawEllipse](../../aspose.drawing/graphics/drawellipse/#drawellipse)(Pen, RectangleF) | 境界となる RectangleF によって定義された楕円を描画します。 |
| [DrawEllipse](../../aspose.drawing/graphics/drawellipse/#drawellipse_1)(Pen, float, float, float, float) | 座標のペア、幅、高さで指定された境界矩形によって定義された楕円を描画します。 |
| [DrawIcon](../../aspose.drawing/graphics/drawicon/#drawicon)(Icon, Rectangle) | 指定された Icon が表す画像を、Rectangle 構造体で指定された領域内に描画します。 |
| [DrawIcon](../../aspose.drawing/graphics/drawicon/#drawicon_1)(Icon, int, int) | 指定された Icon が表す画像を、指定された座標に描画します。 |
| [DrawIconUnstretched](../../aspose.drawing/graphics/drawiconunstretched/)(Icon, Rectangle) | 指定された Icon が表す画像を、スケーリングせずに描画します。 |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage)(Image, Point) | 指定された Image を、元の実サイズのままで、指定された位置に描画します。 |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_1)(Image, PointF) | 指定された Image を、元の実サイズのままで、指定された位置に描画します。 |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_2)(Image, PointF[]) | 指定された Image を、指定された位置に、指定された形状とサイズで描画します。 |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_5)(Image, Point[]) | 指定された Е:Image を、指定された位置に、指定された形状とサイズで描画します。 |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_8)(Image, Rectangle) | 指定された Image を、指定された位置に、指定されたサイズで描画します。 |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_14)(Image, RectangleF) | 指定された Image を、指定された位置に、指定されたサイズで描画します。 |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_19)(Image, float, float) | 指定された Image を、元の実サイズのままで、指定された位置に描画します。 |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_16)(Image, int, int) | 指定された画像を、元の実サイズのままで、座標のペアで指定された位置に描画します。 |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_3)(Image, PointF[], RectangleF, GraphicsUnit) | 指定された Image の指定された部分を、指定された位置に、指定されたサイズで描画します。 |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_6)(Image, Point[], Rectangle, GraphicsUnit) | 指定された Image の指定された部分を、指定された位置に、指定されたサイズで描画します。 |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_9)(Image, Rectangle, Rectangle, GraphicsUnit) | 指定された Image の指定された部分を、指定された位置に、指定されたサイズで描画します。 |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_15)(Image, RectangleF, RectangleF, GraphicsUnit) | 指定された Image の指定された部分を、指定された位置に、指定されたサイズで描画します。 |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_21)(Image, float, float, float, float) | 指定された Image を、元の実サイズのままで、指定された位置に、指定されたサイズで描画します。 |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_20)(Image, float, float, RectangleF, GraphicsUnit) | 画像の一部を、指定された位置に描画します。 |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_18)(Image, int, int, int, int) | 指定された Image を、指定された位置に、指定されたサイズで描画します。 |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_17)(Image, int, int, Rectangle, GraphicsUnit) | 画像の一部を、指定された位置に描画します。 |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_4)(Image, PointF[], RectangleF, GraphicsUnit, ImageAttributes) | 指定された Image の指定された部分を、指定された位置に、指定されたサイズで描画します。 |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_7)(Image, Point[], Rectangle, GraphicsUnit, ImageAttributes) | 指定された Image の指定された部分を、指定された位置に、指定されたサイズで描画します。 |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_12)(Image, Rectangle, float, float, float, float, GraphicsUnit) | 指定された Image の指定された部分を、指定された位置に、指定されたサイズで描画します。 |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_10)(Image, Rectangle, int, int, int, int, GraphicsUnit) | 指定された Image の指定された部分を、指定された位置に、指定されたサイズで描画します。 |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_13)(Image, Rectangle, float, float, float, float, GraphicsUnit, ImageAttributes) | 指定された Image の指定された部分を、指定された位置に、指定されたサイズで描画します。 |
| [DrawImage](../../aspose.drawing/graphics/drawimage/#drawimage_11)(Image, Rectangle, int, int, int, int, GraphicsUnit, ImageAttributes) | 指定された Image の指定された部分を、指定された位置に、指定されたサイズで描画します。 |
| [DrawImageUnscaled](../../aspose.drawing/graphics/drawimageunscaled/#drawimageunscaled)(Image, Point) | 指定された画像を、元の実サイズのままで、指定された位置に描画します。 |
| [DrawImageUnscaled](../../aspose.drawing/graphics/drawimageunscaled/#drawimageunscaled_1)(Image, Rectangle) | 指定された画像を、元の実サイズのままで、指定された位置に描画します。 |
| [DrawImageUnscaled](../../aspose.drawing/graphics/drawimageunscaled/#drawimageunscaled_2)(Image, int, int) | 指定された画像を、元の実サイズのままで、座標のペアで指定された位置に描画します。 |
| [DrawImageUnscaled](../../aspose.drawing/graphics/drawimageunscaled/#drawimageunscaled_3)(Image, int, int, int, int) | 指定された画像を、元の実サイズのままで、座標のペアで指定された位置に描画します。 |
| [DrawImageUnscaledAndClipped](../../aspose.drawing/graphics/drawimageunscaledandclipped/)(Image, Rectangle) | 指定された画像をスケーリングせずに描画し、必要に応じて指定された矩形に収まるようにクリップします。 |
| [DrawLine](../../aspose.drawing/graphics/drawline/#drawline)(Pen, Point, Point) | 二つの Point 構造体を結ぶ線を描画します。 |
| [DrawLine](../../aspose.drawing/graphics/drawline/#drawline_1)(Pen, PointF, PointF) | 二つの PointF 構造体を結ぶ線を描画します。 |
| [DrawLine](../../aspose.drawing/graphics/drawline/#drawline_3)(Pen, float, float, float, float) | 座標のペアで指定された二点を結ぶ線を描画します。 |
| [DrawLine](../../aspose.drawing/graphics/drawline/#drawline_2)(Pen, int, int, int, int) | 座標のペアで指定された二点を結ぶ線を描画します。 |
| [DrawLines](../../aspose.drawing/graphics/drawlines/#drawlines)(Pen, PointF[]) | PointF 構造体の配列を接続する一連の線分を描画します。 |
| [DrawLines](../../aspose.drawing/graphics/drawlines/#drawlines_1)(Pen, Point[]) | Point 構造体の配列を接続する一連の線分を描画します。 |
| [DrawPath](../../aspose.drawing/graphics/drawpath/)(Pen, GraphicsPath) | GraphicsPath を描画します。 |
| [DrawPie](../../aspose.drawing/graphics/drawpie/#drawpie)(Pen, RectangleF, float, float) | RectangleF 構造体で指定された楕円と2本の放射線で定義された円弧形状を描画します。 |
| [DrawPie](../../aspose.drawing/graphics/drawpie/#drawpie_1)(Pen, float, float, float, float, float, float) | 座標ペア、幅、高さ、および2本の放射線で指定された楕円で定義された円弧形状を描画します。 |
| [DrawPolygon](../../aspose.drawing/graphics/drawpolygon/#drawpolygon)(Pen, PointF[]) | PointF 構造体の配列で定義された多角形を描画します。 |
| [DrawPolygon](../../aspose.drawing/graphics/drawpolygon/#drawpolygon_1)(Pen, Point[]) | Point 構造体の配列で定義された多角形を描画します。 |
| [DrawRectangle](../../aspose.drawing/graphics/drawrectangle/#drawrectangle)(Pen, Rectangle) | Rectangle 構造体で指定された矩形を描画します。 |
| [DrawRectangle](../../aspose.drawing/graphics/drawrectangle/#drawrectangle_2)(Pen, float, float, float, float) | 座標ペア、幅、および高さで指定された矩形を描画します。 |
| [DrawRectangle](../../aspose.drawing/graphics/drawrectangle/#drawrectangle_1)(Pen, int, int, int, int) | 座標ペア、幅、および高さで指定された矩形を描画します。 |
| [DrawRectangles](../../aspose.drawing/graphics/drawrectangles/#drawrectangles)(Pen, RectangleF[]) | RectangleF 構造体で指定された一連の矩形を描画します。 |
| [DrawRectangles](../../aspose.drawing/graphics/drawrectangles/#drawrectangles_1)(Pen, Rectangle[]) | Rectangle 構造体で指定された一連の矩形を描画します。 |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring)(string, Font, Brush, PointF) | 指定された Brush と Font オブジェクトを使用して、指定された位置に指定されたテキスト文字列を描画します。 |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_2)(string, Font, Brush, RectangleF) | 指定された StringFormat の書式属性を使用して、指定された Brush と Font オブジェクトで、指定された矩形内に指定されたテキスト文字列を描画します。 |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_4)(string, Font, Brush, float, float) | 指定された Brush と Font オブジェクトを使用して、指定された位置に指定されたテキスト文字列を描画します。 |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_1)(string, Font, Brush, PointF, StringFormat) | 指定された StringFormat の書式属性を使用して、指定された Brush と Font オブジェクトで、指定された位置に指定されたテキスト文字列を描画します。 |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_3)(string, Font, Brush, RectangleF, StringFormat) | 指定された StringFormat の書式属性を使用して、指定された Brush と Font オブジェクトで、指定された矩形内に指定されたテキスト文字列を描画します。 |
| [DrawString](../../aspose.drawing/graphics/drawstring/#drawstring_5)(string, Font, Brush, float, float, StringFormat) | 指定された StringFormat の書式属性を使用して、指定された Brush と Font オブジェクトで、指定された位置に指定されたテキスト文字列を描画します。 |
| [EndContainer](../../aspose.drawing/graphics/endcontainer/)(GraphicsContainer) | 現在のグラフィック コンテナを閉じ、BeginContainer メソッドの呼び出しで保存された状態にこの Graphics の状態を復元します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_3)(Metafile, Point, EnumerateMetafileProc) | 指定された[`Metafile`](../../aspose.drawing.imaging/metafile/)のレコードを1つずつ、指定されたポイントに表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_9)(Metafile, PointF, EnumerateMetafileProc) | 指定された[`Metafile`](../../aspose.drawing.imaging/metafile/)のレコードを1つずつ、指定されたポイントに表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_15)(Metafile, PointF[], EnumerateMetafileProc) | 指定された[`Metafile`](../../aspose.drawing.imaging/metafile/)のレコードを1つずつ、指定された平行四辺形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_21)(Metafile, Point[], EnumerateMetafileProc) | 指定された[`Metafile`](../../aspose.drawing.imaging/metafile/)のレコードを1つずつ、指定された平行四辺形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_27)(Metafile, Rectangle, EnumerateMetafileProc) | 指定された[`Metafile`](../../aspose.drawing.imaging/metafile/)のレコードを1つずつ、指定された矩形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_33)(Metafile, RectangleF, EnumerateMetafileProc) | 指定された[`Metafile`](../../aspose.drawing.imaging/metafile/)のレコードを1つずつ、指定された矩形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_4)(Metafile, Point, EnumerateMetafileProc, IntPtr) | 指定された[`Metafile`](../../aspose.drawing.imaging/metafile/)のレコードを1つずつ、指定されたポイントに表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_10)(Metafile, PointF, EnumerateMetafileProc, IntPtr) | 指定された[`Metafile`](../../aspose.drawing.imaging/metafile/)のレコードを1つずつ、指定されたポイントに表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_16)(Metafile, PointF[], EnumerateMetafileProc, IntPtr) | 指定された[`Metafile`](../../aspose.drawing.imaging/metafile/)のレコードを1つずつ、指定された平行四辺形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_22)(Metafile, Point[], EnumerateMetafileProc, IntPtr) | 指定された[`Metafile`](../../aspose.drawing.imaging/metafile/)のレコードを1つずつ、指定された平行四辺形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_28)(Metafile, Rectangle, EnumerateMetafileProc, IntPtr) | 指定された[`Metafile`](../../aspose.drawing.imaging/metafile/)のレコードを1つずつ、指定された矩形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_34)(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) | 指定された[`Metafile`](../../aspose.drawing.imaging/metafile/)のレコードを1つずつ、指定された矩形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_5)(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) | 指定された[`Metafile`](../../aspose.drawing.imaging/metafile/)のレコードを1つずつ、指定された画像属性を使用して指定されたポイントに表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc) | `[`Metafile`](../../aspose.drawing.imaging/metafile/)`から選択された矩形のレコードを1つずつ、指定されたポイントに表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_11)(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) | 指定された[`Metafile`](../../aspose.drawing.imaging/metafile/)のレコードを1つずつ、指定された画像属性を使用して指定されたポイントに表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_6)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc) | `[`Metafile`](../../aspose.drawing.imaging/metafile/)`から選択された矩形のレコードを1つずつ、指定されたポイントに表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_17)(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) | 指定された[`Metafile`](../../aspose.drawing.imaging/metafile/)のレコードを1つずつ、指定された画像属性を使用して指定された平行四辺形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_12)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc) | S[`Metafile`](../../aspose.drawing.imaging/metafile/)から選択された矩形のレコードを1つずつ、指定された平行四辺形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_23)(Metafile, Point[], EnumerateMetafileProc, IntPtr, ImageAttributes) | 指定された[`Metafile`](../../aspose.drawing.imaging/metafile/)のレコードを1つずつ、指定された画像属性を使用して指定された平行四辺形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_18)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc) | `[`Metafile`](../../aspose.drawing.imaging/metafile/)`から選択された矩形のレコードを1つずつ、指定された平行四辺形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_29)(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) | 指定された[`Metafile`](../../aspose.drawing.imaging/metafile/)のレコードを1つずつ、指定された画像属性を使用して指定された矩形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_24)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) | `[`Metafile`](../../aspose.drawing.imaging/metafile/)`から選択された矩形のレコードを1つずつ、指定された矩形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_35)(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) | 指定された[`Metafile`](../../aspose.drawing.imaging/metafile/)のレコードを1つずつ、指定された画像属性を使用して指定された矩形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_30)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc) | `[`Metafile`](../../aspose.drawing.imaging/metafile/)`から選択された矩形のレコードを1つずつ、指定された矩形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_1)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | `[`Metafile`](../../aspose.drawing.imaging/metafile/)`から選択された矩形のレコードを1つずつ、指定されたポイントに表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_7)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | `[`Metafile`](../../aspose.drawing.imaging/metafile/)`から選択された矩形のレコードを1つずつ、指定されたポイントに表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_13)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | `[`Metafile`](../../aspose.drawing.imaging/metafile/)`から選択された矩形のレコードを1つずつ、指定された平行四辺形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_19)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | `[`Metafile`](../../aspose.drawing.imaging/metafile/)`から選択された矩形のレコードを1つずつ、指定された平行四辺形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_25)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) | `[`Metafile`](../../aspose.drawing.imaging/metafile/)`から選択された矩形のレコードを1つずつ、指定された矩形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_31)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) | `[`Metafile`](../../aspose.drawing.imaging/metafile/)`から選択された矩形のレコードを1つずつ、指定された矩形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_2)(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | `[`Metafile`](../../aspose.drawing.imaging/metafile/)`から選択された矩形のレコードを1つずつ、指定された画像属性を使用して指定されたポイントに表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_8)(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | `[`Metafile`](../../aspose.drawing.imaging/metafile/)`から選択された矩形のレコードを1つずつ、指定された画像属性を使用して指定されたポイントに表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_14)(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | `[`Metafile`](../../aspose.drawing.imaging/metafile/)`から選択された矩形のレコードを1つずつ、指定された画像属性を使用して指定された平行四辺形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_20)(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | `[`Metafile`](../../aspose.drawing.imaging/metafile/)`から選択された矩形のレコードを1つずつ、指定された画像属性を使用して指定された平行四辺形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_26)(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | `[`Metafile`](../../aspose.drawing.imaging/metafile/)`から選択された矩形のレコードを1つずつ、指定された画像属性を使用して指定された矩形に表示するためのコールバックメソッドに送信します。 |
| [EnumerateMetafile](../../aspose.drawing/graphics/enumeratemetafile/#enumeratemetafile_32)(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) | `[`Metafile`](../../aspose.drawing.imaging/metafile/)`から選択された矩形のレコードを1つずつ、指定された画像属性を使用して指定された矩形に表示するためのコールバックメソッドに送信します。 |
| [ExcludeClip](../../aspose.drawing/graphics/excludeclip/#excludeclip)(Rectangle) | この Graphics のクリップ領域を、Rectangle で指定された領域を除外するように更新します。 |
| [ExcludeClip](../../aspose.drawing/graphics/excludeclip/#excludeclip_1)(Region) | この Graphics のクリップ領域を、Region で指定された領域を除外するように更新します。 |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve)(Brush, PointF[]) | PointF 構造体の配列で定義された閉じたカーディナルスプライン曲線の内部を塗りつぶします。 |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_3)(Brush, Point[]) | Point 構造体の配列で定義された閉じたカーディナルスプライン曲線の内部を塗りつぶします。 |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_1)(Brush, PointF[], FillMode) | PointF 構造体の配列で定義された閉じたカーディナルスプライン曲線の内部を、指定された塗りモードを使用して塗りつぶします。 |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_4)(Brush, Point[], FillMode) | Point 構造体の配列で定義された閉じたカーディナルスプライン曲線の内部を、指定された塗りモードを使用して塗りつぶします。 |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_2)(Brush, PointF[], FillMode, float) | PointF 構造体の配列で定義された閉じたカーディナルスプライン曲線の内部を、指定された塗りモードとテンションを使用して塗りつぶします。 |
| [FillClosedCurve](../../aspose.drawing/graphics/fillclosedcurve/#fillclosedcurve_5)(Brush, Point[], FillMode, float) | Point 構造体の配列で定義された閉じたカーディナルスプライン曲線の内部を、指定された塗りモードを使用して塗りつぶします。 |
| [FillEllipse](../../aspose.drawing/graphics/fillellipse/#fillellipse)(Brush, RectangleF) | RectangleF 構造体で指定された境界矩形によって定義された楕円の内部を塗りつぶします。 |
| [FillEllipse](../../aspose.drawing/graphics/fillellipse/#fillellipse_1)(Brush, float, float, float, float) | 座標のペア、幅、高さで指定された境界矩形によって定義された楕円の内部を塗りつぶします。 |
| [FillPath](../../aspose.drawing/graphics/fillpath/)(Brush, GraphicsPath) | GraphicsPath の内部を塗りつぶします。 |
| [FillPie](../../aspose.drawing/graphics/fillpie/#fillpie)(Brush, Rectangle, float, float) | Rectangle 構造体で指定された楕円と 2 本の放射線によって定義されたパイセクションの内部を塗りつぶします。 |
| [FillPie](../../aspose.drawing/graphics/fillpie/#fillpie_2)(Brush, float, float, float, float, float, float) | 座標のペア、幅、高さで指定された楕円と 2 本の放射線によって定義されたパイセクションの内部を塗りつぶします。 |
| [FillPie](../../aspose.drawing/graphics/fillpie/#fillpie_1)(Brush, int, int, int, int, int, int) | 座標のペア、幅、高さで指定された楕円と 2 本の放射線によって定義されたパイセクションの内部を塗りつぶします。 |
| [FillPolygon](../../aspose.drawing/graphics/fillpolygon/#fillpolygon)(Brush, PointF[]) | PointF 構造体で指定された点の配列で定義された多角形の内部を塗りつぶします。 |
| [FillPolygon](../../aspose.drawing/graphics/fillpolygon/#fillpolygon_2)(Brush, Point[]) | Point 構造体で指定された点の配列で定義された多角形の内部を塗りつぶします。 |
| [FillPolygon](../../aspose.drawing/graphics/fillpolygon/#fillpolygon_1)(Brush, PointF[], FillMode) | PointF 構造体で指定された点の配列で定義された多角形の内部を、指定された塗りモードを使用して塗りつぶします。 |
| [FillPolygon](../../aspose.drawing/graphics/fillpolygon/#fillpolygon_3)(Brush, Point[], FillMode) | Point 構造体で指定された点の配列で定義された多角形の内部を、指定された塗りモードを使用して塗りつぶします。 |
| [FillRectangle](../../aspose.drawing/graphics/fillrectangle/#fillrectangle)(Brush, RectangleF) | RectangleF 構造体で指定された矩形の内部を塗りつぶします。 |
| [FillRectangle](../../aspose.drawing/graphics/fillrectangle/#fillrectangle_1)(Brush, float, float, float, float) | 座標のペア、幅、高さで指定された矩形の内部を塗りつぶします。 |
| [FillRectangles](../../aspose.drawing/graphics/fillrectangles/#fillrectangles)(Brush, RectangleF[]) | RectangleF 構造体で指定された一連の矩形の内部を塗りつぶします。 |
| [FillRectangles](../../aspose.drawing/graphics/fillrectangles/#fillrectangles_1)(Brush, Rectangle[]) | Rectangle 構造体で指定された一連の矩形の内部を塗りつぶします。 |
| [FillRegion](../../aspose.drawing/graphics/fillregion/)(Brush, Region) | Region の内部を塗りつぶします。 |
| [Flush](../../aspose.drawing/graphics/flush/#flush)() | 保留中のすべてのグラフィック操作を強制的に実行し、操作が完了するのを待たずにすぐに戻ります。 |
| [Flush](../../aspose.drawing/graphics/flush/#flush_1)(FlushIntention) | 指定されたとおり、待機するかしないかの方法で、すべての保留中のグラフィック操作の実行を強制し、操作が完了する前に戻ります。 |
| [GetHdc](../../aspose.drawing/graphics/gethdc/)() | この `Graphics` に関連付けられたデバイスコンテキストのハンドルを取得します。 |
| [GetNearestColor](../../aspose.drawing/graphics/getnearestcolor/)(Color) | 指定された Color 構造体に最も近い色を取得します。 |
| [IntersectClip](../../aspose.drawing/graphics/intersectclip/#intersectclip)(Rectangle) | この `Graphics` のクリップ領域を、現在のクリップ領域と指定された Rectangle 構造体との交差に更新します。 |
| [IntersectClip](../../aspose.drawing/graphics/intersectclip/#intersectclip_1)(RectangleF) | この `Graphics` のクリップ領域を、現在のクリップ領域と指定された RectangleF 構造体との交差に更新します。 |
| [IntersectClip](../../aspose.drawing/graphics/intersectclip/#intersectclip_2)(Region) | この `Graphics` のクリップ領域を、現在のクリップ領域と指定された Region との交差に更新します。 |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible)(Point) | 指定された Point 構造体がこの `Graphics` の表示可能なクリップ領域内に含まれるかどうかを示します。 |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_1)(PointF) | 指定された PointF 構造体がこの `Graphics` の表示可能なクリップ領域内に含まれるかどうかを示します。 |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_2)(Rectangle) | Rectangle 構造体で指定された矩形がこの `Graphics` の表示可能なクリップ領域内に含まれるかどうかを示します。 |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_3)(RectangleF) | RectangleF 構造体で指定された矩形がこの `Graphics` の表示可能なクリップ領域内に含まれるかどうかを示します。 |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_6)(float, float) | 座標のペアで指定された点がこの `Graphics` の表示可能なクリップ領域内に含まれるかどうかを示します。 |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_4)(int, int) | 座標のペアで指定された点がこの `Graphics` の表示可能なクリップ領域内に含まれるかどうかを示します。 |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_7)(float, float, float, float) | 座標のペアと幅および高さで指定された矩形がこの `Graphics` の表示可能なクリップ領域内に含まれるかどうかを示します。 |
| [IsVisible](../../aspose.drawing/graphics/isvisible/#isvisible_5)(int, int, int, int) | 座標のペアと幅および高さで指定された矩形がこの `Graphics` の表示可能なクリップ領域内に含まれるかどうかを示します。 |
| [MeasureCharacterRanges](../../aspose.drawing/graphics/measurecharacterranges/)(string, Font, RectangleF, StringFormat) | 指定された文字列内の文字位置範囲を囲む Region オブジェクトの配列を取得します。 |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring)(string, Font) | 指定されたフォントで描画された指定文字列のサイズを測定します。 |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_5)(string, Font, int) | 指定されたフォントで描画された指定文字列のサイズを測定します。 |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_2)(string, Font, SizeF) | 指定されたフォントで描画された指定文字列のサイズを測定します。 |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_6)(string, Font, int, StringFormat) | 指定されたフォントで描画され、指定された StringFormat で書式設定された指定文字列のサイズを測定します。 |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_1)(string, Font, PointF, StringFormat) | 指定されたフォントで描画され、指定された StringFormat で書式設定された指定文字列のサイズを測定します。 |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_3)(string, Font, SizeF, StringFormat) | 指定されたフォントで描画され、指定された StringFormat で書式設定された指定文字列のサイズを測定します。 |
| [MeasureString](../../aspose.drawing/graphics/measurestring/#measurestring_4)(string, Font, SizeF, StringFormat, out int, out int) | 指定されたフォントで描画され、指定された StringFormat で書式設定された指定文字列のサイズを測定します。 |
| [MultiplyTransform](../../aspose.drawing/graphics/multiplytransform/#multiplytransform)(Matrix) | この `Graphics` のワールド変換に、指定された Matrix を掛け合わせます。 |
| [MultiplyTransform](../../aspose.drawing/graphics/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | この `Graphics` のワールド変換に、指定された順序で指定された Matrix を掛け合わせます。 |
| [ReleaseHdc](../../aspose.drawing/graphics/releasehdc/#releasehdc)() | この `Graphics` の GetHdc メソッドの以前の呼び出しで取得したデバイスコンテキストハンドルを解放します。 |
| [ReleaseHdc](../../aspose.drawing/graphics/releasehdc/#releasehdc_1)(IntPtr) | この `Graphics` の GetHdc メソッドの以前の呼び出しで取得したデバイスコンテキストハンドルを解放します。 |
| [ResetClip](../../aspose.drawing/graphics/resetclip/)() | この `Graphics` のクリップ領域を無限領域にリセットします。 |
| [ResetTransform](../../aspose.drawing/graphics/resettransform/)() | この `Graphics` のワールド変換行列を単位行列にリセットします。 |
| [Restore](../../aspose.drawing/graphics/restore/)(GraphicsState) | この `Graphics` の状態を、[`GraphicsState`](../../aspose.drawing.drawing2d/graphicsstate/) が表す状態に復元します。 |
| [RotateTransform](../../aspose.drawing/graphics/rotatetransform/#rotatetransform)(float) | 指定された回転をこの `Graphics` の変換行列に適用します。 |
| [RotateTransform](../../aspose.drawing/graphics/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | 指定された順序で、指定された回転をこの `Graphics` の変換行列に適用します。 |
| [Save](../../aspose.drawing/graphics/save/)() | この `Graphics` の現在の状態を保存し、保存された状態を [`GraphicsState`](../../aspose.drawing.drawing2d/graphicsstate/) で識別します。 |
| [ScaleTransform](../../aspose.drawing/graphics/scaletransform/#scaletransform)(float, float) | 指定されたスケーリング操作をこの `Graphics` の変換行列の先頭に付加して、オブジェクトの変換行列に適用します。 |
| [ScaleTransform](../../aspose.drawing/graphics/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | 指定された順序で、この Graphics の変換行列に指定されたスケーリング操作を適用します。 |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_2)(Graphics) | この `Graphics` のクリッピング領域を、指定された `Graphics` の Clip プロパティに設定します |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip)(GraphicsPath) | この `Graphics` のクリッピング領域を、指定された [`GraphicsPath`](../../aspose.drawing.drawing2d/graphicspath/) に設定します。 |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_4)(Rectangle) | この `Graphics` のクリッピング領域を、現在のクリップ領域と [`Rectangle`](../rectangle/) 構造体で指定された矩形を組み合わせた指定された操作の結果に設定します。 |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_6)(RectangleF) | この `Graphics` のクリッピング領域を、現在のクリップ領域と [`RectangleF`](../rectanglef/) 構造体で指定された矩形を組み合わせた指定された操作の結果に設定します。 |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_3)(Graphics, CombineMode) | この `Graphics` のクリッピング領域を、現在のクリップ領域と指定された `Graphics` の Clip プロパティを組み合わせた指定された結合操作の結果に設定します。 |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_1)(GraphicsPath, CombineMode) | この `Graphics` のクリッピング領域を、現在のクリップ領域と指定された [`GraphicsPath`](../../aspose.drawing.drawing2d/graphicspath/) を組み合わせた指定操作の結果に設定します。 |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_5)(Rectangle, CombineMode) | この `Graphics` のクリッピング領域を、現在のクリップ領域と [`Rectangle`](../rectangle/) 構造体で指定された矩形を組み合わせた指定された操作の結果に設定します。 |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_7)(RectangleF, CombineMode) | この `Graphics` のクリッピング領域を、現在のクリップ領域と [`RectangleF`](../rectanglef/) 構造体で指定された矩形を組み合わせた指定された操作の結果に設定します。 |
| [SetClip](../../aspose.drawing/graphics/setclip/#setclip_8)(Region, CombineMode) | この Graphics のクリッピング領域を、現在のクリップ領域と指定された Region を組み合わせた指定された操作の結果に設定します。 |
| [TransformPoints](../../aspose.drawing/graphics/transformpoints/#transformpoints)(CoordinateSpace, CoordinateSpace, PointF[]) | この Graphics の現在のワールド変換とページ変換を使用して、ポイントの配列をある座標空間から別の座標空間へ変換します。 |
| [TransformPoints](../../aspose.drawing/graphics/transformpoints/#transformpoints_1)(CoordinateSpace, CoordinateSpace, Point[]) | この Graphics の現在のワールド変換とページ変換を使用して、ポイントの配列をある座標空間から別の座標空間へ変換します。 |
| [TranslateClip](../../aspose.drawing/graphics/translateclip/#translateclip_1)(float, float) | この Graphics のクリッピング領域を、水平方向と垂直方向の指定された量だけ平行移動します。 |
| [TranslateClip](../../aspose.drawing/graphics/translateclip/#translateclip)(int, int) | この Graphics のクリッピング領域を、水平方向と垂直方向の指定された量だけ平行移動します。 |
| [TranslateTransform](../../aspose.drawing/graphics/translatetransform/#translatetransform)(float, float) | この Graphics の変換行列の先頭に指定された平行移動を前置して、座標系の原点を変更します。 |
| [TranslateTransform](../../aspose.drawing/graphics/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | この Graphics の変換行列に指定された平行移動を指定された順序で適用して、座標系の原点を変更します。 |

## その他のメンバー

| 名前 | 説明 |
| --- | --- |
| delegate [DrawImageAbort](../../aspose.drawing/graphics.drawimageabort) | `[`DrawImage`](./drawimage/)` メソッドの実行を早期にキャンセルし、画像の描画を停止すべきタイミングを決定するためのコールバック メソッドを提供します。 |
| delegate [EnumerateMetafileProc](../../aspose.drawing/graphics.enumeratemetafileproc) | `[`EnumerateMetafile`](./enumeratemetafile/)` メソッドのためのコールバック メソッドを提供します。 |

### 参照

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


