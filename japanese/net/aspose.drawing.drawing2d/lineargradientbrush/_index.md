---
title: "クラス LinearGradientBrush"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Drawing2D.LinearGradientBrush クラス。線形グラデーションを持つブラシをカプセル化します。このクラスは継承できません"
type: docs
weight: 310
url: /ja/net/aspose.drawing.drawing2d/lineargradientbrush/
---
## LinearGradientBrush class

線形グラデーションを持つ Brush をカプセル化します。このクラスは継承できません。

```csharp
public sealed class LinearGradientBrush : Brush
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [LinearGradientBrush](lineargradientbrush/#constructor)(Point, Point, Color, Color) | 指定されたポイントとカラーで `LinearGradientBrush` クラスの新しいインスタンスを初期化します。 |
| [LinearGradientBrush](lineargradientbrush/#constructor_1)(PointF, PointF, Color, Color) | 指定されたポイントとカラーで `LinearGradientBrush` クラスの新しいインスタンスを初期化します。 |
| [LinearGradientBrush](lineargradientbrush/#constructor_3)(Rectangle, Color, Color, float) | 矩形、開始色と終了色、および向き角度に基づいて `LinearGradientBrush` クラスの新しいインスタンスを初期化します。 |
| [LinearGradientBrush](lineargradientbrush/#constructor_2)(Rectangle, Color, Color, LinearGradientMode) | 矩形、開始色と終了色、および向きに基づいて `LinearGradientBrush` クラスの新しいインスタンスを初期化します。 |
| [LinearGradientBrush](lineargradientbrush/#constructor_6)(RectangleF, Color, Color, float) | 矩形、開始色と終了色、および向き角度に基づいて `LinearGradientBrush` クラスの新しいインスタンスを初期化します。 |
| [LinearGradientBrush](lineargradientbrush/#constructor_5)(RectangleF, Color, Color, LinearGradientMode) | 矩形、開始色と終了色、および向きモードに基づいて `LinearGradientBrush` クラスの新しいインスタンスを初期化します。 |
| [LinearGradientBrush](lineargradientbrush/#constructor_4)(Rectangle, Color, Color, float, bool) | 矩形、開始色と終了色、および向き角度に基づいて `LinearGradientBrush` クラスの新しいインスタンスを初期化します。 |
| [LinearGradientBrush](lineargradientbrush/#constructor_7)(RectangleF, Color, Color, float, bool) | 矩形、開始色と終了色、および向き角度に基づいて `LinearGradientBrush` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Blend](../../aspose.drawing.drawing2d/lineargradientbrush/blend/) { get; set; } | Blend を取得または設定します。Blend は、グラデーションのカスタムフェールオフを定義する位置と係数を指定します。 |
| [GammaCorrection](../../aspose.drawing.drawing2d/lineargradientbrush/gammacorrection/) { get; set; } | この LinearGradientBrush に対してガンマ補正が有効かどうかを示す値を取得または設定します。 |
| [InterpolationColors](../../aspose.drawing.drawing2d/lineargradientbrush/interpolationcolors/) { get; set; } | ColorBlend を取得または設定します。ColorBlend は、マルチカラーの線形グラデーションを定義します。 |
| [LinearColors](../../aspose.drawing.drawing2d/lineargradientbrush/linearcolors/) { get; set; } | グラデーションの開始色と終了色を取得または設定します。 |
| [Rectangle](../../aspose.drawing.drawing2d/lineargradientbrush/rectangle/) { get; } | グラデーションの開始点と終了点を定義する矩形領域を取得します。 |
| [Transform](../../aspose.drawing.drawing2d/lineargradientbrush/transform/) { get; set; } | この LinearGradientBrush のローカル幾何変換を定義するコピー Matrix を取得または設定します。 |
| [WrapMode](../../aspose.drawing.drawing2d/lineargradientbrush/wrapmode/) { get; set; } | この LinearGradientBrush のラップモードを示す WrapMode 列挙体を取得または設定します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| override [Clone](../../aspose.drawing.drawing2d/lineargradientbrush/clone/)() | この LinearGradientBrush の正確なコピーを作成します。 |
| [Dispose](../../aspose.drawing/brush/dispose/)() | この Brush オブジェクトが使用しているすべてのリソースを解放します。 |
| [MultiplyTransform](../../aspose.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform)(Matrix) | この LinearGradientBrush のローカル幾何変換を表す Matrix に、指定された Matrix を前置して掛け算します。 |
| [MultiplyTransform](../../aspose.drawing.drawing2d/lineargradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | この LinearGradientBrush のローカル幾何変換を表す Matrix に、指定された順序で指定された Matrix を掛け算します。 |
| [ResetTransform](../../aspose.drawing.drawing2d/lineargradientbrush/resettransform/)() | Transform プロパティを単位行列にリセットします。 |
| [RotateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform)(float) | ローカル幾何変換を指定された量だけ回転させます。このメソッドは回転を変換に前置します。 |
| [RotateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | ローカル幾何変換を指定された順序で指定された量だけ回転させます。 |
| [ScaleTransform](../../aspose.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform)(float, float) | ローカル幾何変換を指定された量だけ拡大縮小します。このメソッドは拡大縮小行列を変換に前置します。 |
| [ScaleTransform](../../aspose.drawing.drawing2d/lineargradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | ローカル幾何変換を指定された順序で指定された量だけ拡大縮小します。 |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | 中心色と、両端が単一色へ向かう線形フェールオフを持つ線形グラデーションを作成します。 |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/lineargradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | 中心色と、両端が単一色へ向かう線形フェールオフを持つ線形グラデーションを作成します。 |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape)(float) | 鐘形曲線に基づくグラデーションフェールオフを作成します。 |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/lineargradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | 鐘形曲線に基づくグラデーションフェールオフを作成します。 |
| [TranslateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform)(float, float) | ローカル幾何変換を指定された寸法だけ平行移動します。このメソッドは平行移動を変換に前置します。 |
| [TranslateTransform](../../aspose.drawing.drawing2d/lineargradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | ローカル幾何変換を指定された順序で指定された寸法だけ平行移動します。 |

### 参照

* class [Brush](../../aspose.drawing/brush/)
* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


