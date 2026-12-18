---
title: "クラス Pen"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Pen クラス。線や曲線を描画するために使用されるオブジェクトを定義します。"
type: docs
weight: 880
url: /ja/net/aspose.drawing/pen/
---
## Pen class

線や曲線を描画するために使用されるオブジェクトを定義します。

```csharp
public class Pen : IDisposable
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Pen](pen/#constructor)(Brush) | 指定された Brush を使用して `Pen` クラスの新しいインスタンスを初期化します。 |
| [Pen](pen/#constructor_2)(Color) | 指定された Color を使用して `Pen` クラスの新しいインスタンスを初期化します。 |
| [Pen](pen/#constructor_1)(Brush, float) | 指定された Brush と Width を使用して Pen クラスの新しいインスタンスを初期化します。 |
| [Pen](pen/#constructor_3)(Color, float) | 指定された Color と Width プロパティを使用して Pen クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Alignment](../../aspose.drawing/pen/alignment/) { get; set; } | この Pen の配置を取得または設定します。 |
| [Brush](../../aspose.drawing/pen/brush/) { get; set; } | このペンの属性を決定する Brush を取得または設定します。 |
| [Color](../../aspose.drawing/pen/color/) { get; set; } | このペンの色を取得または設定します。 |
| [CompoundArray](../../aspose.drawing/pen/compoundarray/) { get; set; } | 複合ペンを指定する値の配列を取得または設定します。複合ペンは平行線と間隔で構成された複合線を描画します。 |
| [CustomEndCap](../../aspose.drawing/pen/customendcap/) { get; set; } | このペンで描画された線の終端に使用するカスタムキャップを取得または設定します。 |
| [CustomStartCap](../../aspose.drawing/pen/customstartcap/) { get; set; } | このペンで描画された線の開始点に使用するカスタムキャップを取得または設定します。 |
| [DashCap](../../aspose.drawing/pen/dashcap/) { get; set; } | このペンで描画された破線を構成するダッシュの終端に使用されるキャップスタイルを取得または設定します。 |
| [DashOffset](../../aspose.drawing/pen/dashoffset/) { get; set; } | 線の開始点からダッシュパターンの開始までの距離を取得または設定します。 |
| [DashPattern](../../aspose.drawing/pen/dashpattern/) { get; set; } | カスタムダッシュとスペースの配列を取得または設定します。 |
| [DashStyle](../../aspose.drawing/pen/dashstyle/) { get; set; } | このペンで描画された破線に使用されるスタイルを取得または設定します。 |
| [EndCap](../../aspose.drawing/pen/endcap/) { get; set; } | このペンで描画された線の終端に使用されるキャップスタイルを取得または設定します。 |
| [LineJoin](../../aspose.drawing/pen/linejoin/) { get; set; } | このペンで描画された連続する2本の線の端部に対する結合スタイルを取得または設定します。 |
| [MiterLimit](../../aspose.drawing/pen/miterlimit/) { get; set; } | 斜め角の結合部の厚さの上限を取得または設定します。 |
| [PenType](../../aspose.drawing/pen/pentype/) { get; } | このペンで描画された線のスタイルを取得します。 |
| [StartCap](../../aspose.drawing/pen/startcap/) { get; set; } | このペンで描画された線の開始点に使用されるキャップスタイルを取得または設定します。 |
| [Transform](../../aspose.drawing/pen/transform/) { get; set; } | このペンの幾何変換のコピーを取得または設定します。 |
| [Width](../../aspose.drawing/pen/width/) { get; set; } | 描画に使用される Graphics オブジェクトの単位で、このペンの幅を取得または設定します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Clone](../../aspose.drawing/pen/clone/)() | このペンの正確なコピーを作成します。 |
| [Dispose](../../aspose.drawing/pen/dispose/)() | このペンが使用しているすべてのリソースを解放します。 |
| [MultiplyTransform](../../aspose.drawing/pen/multiplytransform/#multiplytransform)(Matrix) | このペンの変換行列に指定された Matrix を掛けます。 |
| [MultiplyTransform](../../aspose.drawing/pen/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | このペンの変換行列に、指定された順序で指定された Matrix を掛けます。 |
| [ResetTransform](../../aspose.drawing/pen/resettransform/)() | このペンの幾何変換行列を単位行列にリセットします。 |
| [RotateTransform](../../aspose.drawing/pen/rotatetransform/#rotatetransform)(float) | ローカルの幾何変換を指定された角度だけ回転させます。このメソッドは回転を変換の先頭に追加します。 |
| [RotateTransform](../../aspose.drawing/pen/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | ローカルの幾何変換を、指定された順序で指定された角度だけ回転させます。 |
| [ScaleTransform](../../aspose.drawing/pen/scaletransform/#scaletransform)(float, float) | ローカルの幾何変換を指定された係数で拡大縮小します。このメソッドは拡大縮小行列を変換の先頭に追加します。 |
| [ScaleTransform](../../aspose.drawing/pen/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | ローカルの幾何変換を、指定された順序で指定された係数で拡大縮小します。 |
| [SetLineCap](../../aspose.drawing/pen/setlinecap/)(LineCap, LineCap, DashCap) | `Pen` によって描画された線の終端に使用されるキャップのスタイルを決定する値を設定します。 |
| [TranslateTransform](../../aspose.drawing/pen/translatetransform/#translatetransform)(float, float) | 指定された寸法でローカル幾何変換を平行移動します。このメソッドは平行移動を変換の先頭に追加します。 |
| [TranslateTransform](../../aspose.drawing/pen/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | 指定された順序で、指定された寸法によりローカル幾何変換を平行移動します。 |

### 参照

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


