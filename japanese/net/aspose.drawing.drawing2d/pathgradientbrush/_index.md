---
title: "クラス PathGradientBrush"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Drawing2D.PathGradientBrush クラス。GraphicsPath オブジェクトの内部をグラデーションで塗りつぶす Brush オブジェクトをカプセル化します。このクラスは継承できません"
type: docs
weight: 360
url: /ja/net/aspose.drawing.drawing2d/pathgradientbrush/
---
## PathGradientBrush class

GraphicsPath オブジェクトの内部をグラデーションで塗りつぶす Brush オブジェクトをカプセル化します。このクラスは継承できません。

```csharp
public sealed class PathGradientBrush : Brush
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [PathGradientBrush](pathgradientbrush/#constructor)(GraphicsPath) | 指定されたパスで `PathGradientBrush` クラスの新しいインスタンスを初期化します。 |
| [PathGradientBrush](pathgradientbrush/#constructor_1)(PointF[]) | 指定されたポイントで `PathGradientBrush` クラスの新しいインスタンスを初期化します。 |
| [PathGradientBrush](pathgradientbrush/#constructor_3)(Point[]) | 指定されたポイントで `PathGradientBrush` クラスの新しいインスタンスを初期化します。 |
| [PathGradientBrush](pathgradientbrush/#constructor_2)(PointF[], WrapMode) | 指定されたポイントとラップモードを使用して、`PathGradientBrush` クラスの新しいインスタンスを初期化します。 |
| [PathGradientBrush](pathgradientbrush/#constructor_4)(Point[], WrapMode) | 指定されたポイントとラップモードを使用して、`PathGradientBrush` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Blend](../../aspose.drawing.drawing2d/pathgradientbrush/blend/) { get; set; } | Blend を取得または設定します。Blend は、グラデーションのカスタムフェールオフを定義する位置と係数を指定します。 |
| [CenterColor](../../aspose.drawing.drawing2d/pathgradientbrush/centercolor/) { get; set; } | パス グラデーションの中心の色を取得または設定します。 |
| [CenterPoint](../../aspose.drawing.drawing2d/pathgradientbrush/centerpoint/) { get; set; } | パス グラデーションの中心点を取得または設定します。 |
| [FocusScales](../../aspose.drawing.drawing2d/pathgradientbrush/focusscales/) { get; set; } | グラデーションの減衰の焦点ポイントを取得または設定します。 |
| [InterpolationColors](../../aspose.drawing.drawing2d/pathgradientbrush/interpolationcolors/) { get; set; } | ColorBlend を取得または設定します。ColorBlend は、マルチカラーの線形グラデーションを定義します。 |
| [Rectangle](../../aspose.drawing.drawing2d/pathgradientbrush/rectangle/) { get; } | この `PathGradientBrush` の境界矩形を取得します。 |
| [SurroundColors](../../aspose.drawing.drawing2d/pathgradientbrush/surroundcolors/) { get; set; } | この `PathGradientBrush` が塗りつぶすパスのポイントに対応する色の配列を取得または設定します。 |
| [Transform](../../aspose.drawing.drawing2d/pathgradientbrush/transform/) { get; set; } | この `PathGradientBrush` のローカル幾何変換を定義する Matrix のコピーを取得または設定します。 |
| [WrapMode](../../aspose.drawing.drawing2d/pathgradientbrush/wrapmode/) { get; set; } | この `PathGradientBrush` のラップモードを示す WrapMode を取得または設定します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| override [Clone](../../aspose.drawing.drawing2d/pathgradientbrush/clone/)() | この `PathGradientBrush` の正確なコピーを作成します。 |
| [Dispose](../../aspose.drawing/brush/dispose/)() | この Brush オブジェクトが使用しているすべてのリソースを解放します。 |
| [MultiplyTransform](../../aspose.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform)(Matrix) | ブラシの変換行列に、ブラシの変換行列と別の行列を掛け合わせた積で更新します。 |
| [MultiplyTransform](../../aspose.drawing.drawing2d/pathgradientbrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | ブラシの変換行列に、ブラシの変換行列と別の行列を掛け合わせた積で更新します。 |
| [ResetTransform](../../aspose.drawing.drawing2d/pathgradientbrush/resettransform/)() | Transform プロパティを単位行列にリセットします。 |
| [RotateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform)(float) | ローカル幾何変換を指定された量だけ回転させます。このメソッドは回転を変換に前置します。 |
| [RotateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | ローカル幾何変換を指定された順序で指定された量だけ回転させます。 |
| [ScaleTransform](../../aspose.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform)(float, float) | ローカル幾何変換を指定された量だけ拡大縮小します。このメソッドは拡大縮小行列を変換に前置します。 |
| [ScaleTransform](../../aspose.drawing.drawing2d/pathgradientbrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | ローカル幾何変換を指定された順序で指定された量だけ拡大縮小します。 |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape)(float) | 中心色と1つの周囲色への線形減衰を持つグラデーションを作成します。 |
| [SetBlendTriangularShape](../../aspose.drawing.drawing2d/pathgradientbrush/setblendtriangularshape/#setblendtriangularshape_1)(float, float) | 中心色と各周囲色への線形減衰を持つグラデーションを作成します。 |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape)(float) | パスの中心からパスの境界まで色が変化するグラデーションブラシを作成します。色の遷移はベル型曲線に基づいています。 |
| [SetSigmaBellShape](../../aspose.drawing.drawing2d/pathgradientbrush/setsigmabellshape/#setsigmabellshape_1)(float, float) | パスの中心からパスの境界まで色が変化するグラデーションブラシを作成します。色の遷移はベル型曲線に基づいています。 |
| [TranslateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform)(float, float) | 指定された平行移動をローカル幾何変換に適用します。このメソッドは変換の先頭に平行移動を追加します。 |
| [TranslateTransform](../../aspose.drawing.drawing2d/pathgradientbrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | 指定された順序で指定された平行移動をローカル幾何変換に適用します。 |

### 参照

* class [Brush](../../aspose.drawing/brush/)
* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


