---
title: "クラス GraphicsPath"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Drawing2D.GraphicsPath クラス。接続された線と曲線の系列を表します"
type: docs
weight: 230
url: /ja/net/aspose.drawing.drawing2d/graphicspath/
---
## GraphicsPath class

接続された線と曲線の系列を表します。

```csharp
public class GraphicsPath : IDisposable
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [GraphicsPath](graphicspath/#constructor)() | GraphicsPath クラスの新しいインスタンスを、FillMode 値 Alternate で初期化します。 |
| [GraphicsPath](graphicspath/#constructor_1)(FillMode) | 指定された FillMode 列挙体を使用して `GraphicsPath` クラスの新しいインスタンスを初期化します。 |
| [GraphicsPath](graphicspath/#constructor_2)(PointF[], byte[]) | 指定された [`PathPointType`](../pathpointtype/) と PointF 配列を使用して `GraphicsPath` クラスの新しいインスタンスを初期化します。 |
| [GraphicsPath](graphicspath/#constructor_4)(Point[], byte[]) | 指定された [`PathPointType`](../pathpointtype/) と Point 配列を使用して `GraphicsPath` クラスの新しいインスタンスを初期化します。 |
| [GraphicsPath](graphicspath/#constructor_3)(PointF[], byte[], FillMode) | 指定された PathPointType と PointF 配列、および指定された FillMode 列挙体要素を使用して `GraphicsPath` クラスの新しいインスタンスを初期化します.. |
| [GraphicsPath](graphicspath/#constructor_5)(Point[], byte[], FillMode) | 指定された PathPointType と Point 配列、および指定された FillMode 列挙体要素を使用して `GraphicsPath` クラスの新しいインスタンスを初期化します.. |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [FillMode](../../aspose.drawing.drawing2d/graphicspath/fillmode/) { get; set; } | この GraphicsPath 内のシェイプの内部がどのように塗りつぶされるかを決定する FillMode 列挙体を取得または設定します。 |
| [PathData](../../aspose.drawing.drawing2d/graphicspath/pathdata/) { get; } | この GraphicsPath のポイントとタイプの配列をカプセル化する PathData を取得します。 |
| [PathPoints](../../aspose.drawing.drawing2d/graphicspath/pathpoints/) { get; } | パス内のポイントを取得します。 |
| [PathTypes](../../aspose.drawing.drawing2d/graphicspath/pathtypes/) { get; } | PathPoints 配列内の対応するポイントのタイプを取得します。 |
| [PointCount](../../aspose.drawing.drawing2d/graphicspath/pointcount/) { get; } | PathPoints または PathTypes 配列の要素数を取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [AddArc](../../aspose.drawing.drawing2d/graphicspath/addarc/#addarc)(RectangleF, float, float) | 現在の図形に楕円弧を追加します。 |
| [AddArc](../../aspose.drawing.drawing2d/graphicspath/addarc/#addarc_1)(float, float, float, float, float, float) | 現在の図形に楕円弧を追加します。 |
| [AddBezier](../../aspose.drawing.drawing2d/graphicspath/addbezier/#addbezier)(PointF, PointF, PointF, PointF) | 現在の図形に 3 次ベジエ曲線を追加します。 |
| [AddBezier](../../aspose.drawing.drawing2d/graphicspath/addbezier/#addbezier_1)(float, float, float, float, float, float, float, float) | 現在の図形に 3 次ベジエ曲線を追加します。 |
| [AddBeziers](../../aspose.drawing.drawing2d/graphicspath/addbeziers/#addbeziers)(PointF[]) | 現在の図形に接続された 3 次ベジエ曲線のシーケンスを追加します。 |
| [AddBeziers](../../aspose.drawing.drawing2d/graphicspath/addbeziers/#addbeziers_1)(Point[]) | 現在の図形に接続された 3 次ベジエ曲線のシーケンスを追加します。 |
| [AddClosedCurve](../../aspose.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve)(PointF[]) | このパスに閉じた曲線を追加します。曲線が配列内の各ポイントを通過するため、カーディナルスプライン曲線が使用されます。 |
| [AddClosedCurve](../../aspose.drawing.drawing2d/graphicspath/addclosedcurve/#addclosedcurve_1)(PointF[], float) | このパスに閉じた曲線を追加します。曲線が配列内の各ポイントを通過するため、カーディナルスプライン曲線が使用されます。 |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve)(PointF[]) | 現在の図形にスプライン曲線を追加します。カーディナルスプライン曲線が使用されます。これは、曲線が配列内の各点を通過するためです。 |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_3)(Point[]) | 現在の図形にスプライン曲線を追加します。カーディナルスプライン曲線が使用されます。これは、曲線が配列内の各点を通過するためです。 |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_2)(PointF[], float) | 現在の図形にスプライン曲線を追加します。 |
| [AddCurve](../../aspose.drawing.drawing2d/graphicspath/addcurve/#addcurve_1)(PointF[], int, int, float) | 現在の図形にスプライン曲線を追加します。 |
| [AddEllipse](../../aspose.drawing.drawing2d/graphicspath/addellipse/#addellipse)(RectangleF) | 現在のパスに楕円を追加します。 |
| [AddEllipse](../../aspose.drawing.drawing2d/graphicspath/addellipse/#addellipse_1)(float, float, float, float) | 現在のパスに楕円を追加します。 |
| [AddLine](../../aspose.drawing.drawing2d/graphicspath/addline/#addline)(PointF, PointF) | この GraphicsPath に線分を追加します。 |
| [AddLine](../../aspose.drawing.drawing2d/graphicspath/addline/#addline_1)(float, float, float, float) | この GraphicsPath に線分を追加します。 |
| [AddLines](../../aspose.drawing.drawing2d/graphicspath/addlines/#addlines)(PointF[]) | この GraphicsPath の末尾に接続された線分の系列を追加します。 |
| [AddLines](../../aspose.drawing.drawing2d/graphicspath/addlines/#addlines_1)(Point[]) | この GraphicsPath の末尾に接続された線分の系列を追加します。 |
| [AddPath](../../aspose.drawing.drawing2d/graphicspath/addpath/)(GraphicsPath, bool) | 指定された GraphicsPath をこのパスに追加します。 |
| [AddPie](../../aspose.drawing.drawing2d/graphicspath/addpie/#addpie)(Rectangle, float, float) | このパスにパイ形状の輪郭を追加します。 |
| [AddPie](../../aspose.drawing.drawing2d/graphicspath/addpie/#addpie_1)(float, float, float, float, float, float) | このパスにパイ形状の輪郭を追加します。 |
| [AddPolygon](../../aspose.drawing.drawing2d/graphicspath/addpolygon/#addpolygon)(PointF[]) | このパスに多角形を追加します。 |
| [AddPolygon](../../aspose.drawing.drawing2d/graphicspath/addpolygon/#addpolygon_1)(Point[]) | このパスに多角形を追加します。 |
| [AddRectangle](../../aspose.drawing.drawing2d/graphicspath/addrectangle/#addrectangle)(Rectangle) | このパスに矩形を追加します。 |
| [AddRectangle](../../aspose.drawing.drawing2d/graphicspath/addrectangle/#addrectangle_1)(RectangleF) | このパスに矩形を追加します。 |
| [AddRectangles](../../aspose.drawing.drawing2d/graphicspath/addrectangles/#addrectangles)(RectangleF[]) | このパスに矩形の系列を追加します。 |
| [AddRectangles](../../aspose.drawing.drawing2d/graphicspath/addrectangles/#addrectangles_1)(Rectangle[]) | このパスに矩形の系列を追加します。 |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring)(string, FontFamily, int, float, Point, StringFormat) | このパスにテキスト文字列を追加します。 |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_1)(string, FontFamily, int, float, PointF, StringFormat) | このパスにテキスト文字列を追加します。 |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_2)(string, FontFamily, int, float, Rectangle, StringFormat) | このパスにテキスト文字列を追加します。 |
| [AddString](../../aspose.drawing.drawing2d/graphicspath/addstring/#addstring_3)(string, FontFamily, int, float, RectangleF, StringFormat) | このパスにテキスト文字列を追加します。 |
| [Clone](../../aspose.drawing.drawing2d/graphicspath/clone/)() | 現在のパスオブジェクトのコピーを作成します。 |
| [CloseAllFigures](../../aspose.drawing.drawing2d/graphicspath/closeallfigures/)() | このパス内のすべての開いている図形を閉じ、新しい図形を開始します。各開いている図形は、終点から始点へ線を接続して閉じられます。 |
| [CloseFigure](../../aspose.drawing.drawing2d/graphicspath/closefigure/)() | 現在の図形を閉じ、新しい図形を開始します。現在の図形が接続された線と曲線のシーケンスを含む場合、メソッドは終点から始点へ線を接続してループを閉じます。 |
| [Dispose](../../aspose.drawing.drawing2d/graphicspath/dispose/)() | この GraphicsPath が使用しているすべてのリソースを解放します。 |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten)() | このパス内の各曲線を接続された線分のシーケンスに変換します。 |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten_1)(Matrix) | 指定された変換を適用し、次にこの GraphicsPath の各曲線を変換します。 |
| [Flatten](../../aspose.drawing.drawing2d/graphicspath/flatten/#flatten_2)(Matrix, float) | この GraphicsPath の各曲線を接続された線分のシーケンスに変換します。 |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds)() | この GraphicsPath を囲む矩形を返します。 |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds_1)(Matrix) | 指定された行列でこのパスが変換されたときに、この GraphicsPath を囲む矩形を返します。 |
| [GetBounds](../../aspose.drawing.drawing2d/graphicspath/getbounds/#getbounds_2)(Matrix, Pen) | 指定された行列で現在のパスが変換され、指定されたペンで描画されたときに、この GraphicsPath を囲む矩形を返します。 |
| [GetLastPoint](../../aspose.drawing.drawing2d/graphicspath/getlastpoint/)() | この `GraphicsPath` の PathPoints 配列の最後の点を取得します。 |
| [IsOutlineVisible](../../aspose.drawing.drawing2d/graphicspath/isoutlinevisible/)(PointF, Pen) | 指定されたペンで描画されたときに、この GraphicsPath の輪郭（内部）に指定された点が含まれるかどうかを示します。 |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible)(Point) | 指定された点がこの GraphicsPath の内部に含まれるかどうかを示します。 |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_2)(PointF) | 指定された点がこの GraphicsPath の内部に含まれるかどうかを示します。 |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_6)(float, float) | 指定された点がこの GraphicsPath の内部に含まれるかどうかを示します。 |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_4)(int, int) | 指定された点がこの GraphicsPath の内部に含まれるかどうかを示します。 |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_1)(Point, Graphics) | 指定された Graphics を使用して、指定された点がこの GraphicsPath の内部に含まれるかどうかを示します。 |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_3)(PointF, Graphics) | 指定された Graphics を使用して、指定された点がこの GraphicsPath の内部に含まれるかどうかを示します。 |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_7)(float, float, Graphics) | 指定された Graphics を使用して、指定された点がこの GraphicsPath の内部に含まれるかどうかを示します。 |
| [IsVisible](../../aspose.drawing.drawing2d/graphicspath/isvisible/#isvisible_5)(int, int, Graphics) | 指定された Graphics を使用して、指定された点がこの GraphicsPath の内部に含まれるかどうかを示します。 |
| [Reset](../../aspose.drawing.drawing2d/graphicspath/reset/)() | [`PathPoints`](./pathpoints/) と [`PathTypes`](./pathtypes/) 配列を空にし、[`FillMode`](../fillmode/) を Alternate に設定します。 |
| [Reverse](../../aspose.drawing.drawing2d/graphicspath/reverse/)() | この `GraphicsPath` の [`PathPoints`](./pathpoints/) 配列内のポイントの順序を逆にします。 |
| [SetMarkers](../../aspose.drawing.drawing2d/graphicspath/setmarkers/)() | この `GraphicsPath` にマーカーを設定します。 |
| [StartFigure](../../aspose.drawing.drawing2d/graphicspath/startfigure/)() | 現在の図形を閉じずに新しい図形を開始します。パスに追加されるすべての後続ポイントはこの新しい図形に追加されます。 |
| [Transform](../../aspose.drawing.drawing2d/graphicspath/transform/)(Matrix) | この GraphicsPath に変換行列を適用します。 |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp)(PointF[], RectangleF) | 矩形と平行四辺形で定義されたワープ変換をこの `GraphicsPath` に適用します。 |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_1)(PointF[], RectangleF, Matrix) | 矩形と平行四辺形で定義されたワープ変換をこの `GraphicsPath` に適用します。 |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_2)(PointF[], RectangleF, Matrix, WarpMode) | 矩形と平行四辺形で定義されたワープ変換をこの `GraphicsPath` に適用します。 |
| [Warp](../../aspose.drawing.drawing2d/graphicspath/warp/#warp_3)(PointF[], RectangleF, Matrix, WarpMode, float) | 矩形と平行四辺形で定義されたワープ変換をこの `GraphicsPath` に適用します。 |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen)(Pen) | パスに追加のアウトラインを追加します。 |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen_1)(Pen, Matrix) | GraphicsPath に追加のアウトラインを追加します。 |
| [Widen](../../aspose.drawing.drawing2d/graphicspath/widen/#widen_2)(Pen, Matrix, float) | この GraphicsPath を、指定されたペンで描画されたときに塗りつぶされる領域を囲む曲線に置き換えます。 |

### 参照

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


