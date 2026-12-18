---
title: "クラス Matrix"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Drawing2D.Matrix クラス。幾何変換を表す 3×3 アフィン行列をカプセル化します。このクラスは継承できません"
type: docs
weight: 330
url: /ja/net/aspose.drawing.drawing2d/matrix/
---
## Matrix class

幾何変換を表す 3×3 のアフィン行列をカプセル化します。このクラスは継承できません。

```csharp
public sealed class Matrix : IDisposable
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Matrix](matrix/#constructor)() | Matrix クラスの新しいインスタンスを単位行列として初期化します。 |
| [Matrix](matrix/#constructor_1)(Rectangle, Point[]) | 指定された矩形と点の配列で定義された幾何変換に対して、`Matrix` クラスの新しいインスタンスを初期化します。 |
| [Matrix](matrix/#constructor_2)(RectangleF, PointF[]) | 指定された矩形と点の配列で定義された幾何変換に対して、`Matrix` クラスの新しいインスタンスを初期化します。 |
| [Matrix](matrix/#constructor_3)(float, float, float, float, float, float) | 指定された要素で Matrix クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Elements](../../aspose.drawing.drawing2d/matrix/elements/) { get; } | この Matrix の要素を表す浮動小数点値の配列を取得します。 |
| [IsIdentity](../../aspose.drawing.drawing2d/matrix/isidentity/) { get; } | この Matrix が単位行列かどうかを示す値を取得します。 |
| [IsInvertible](../../aspose.drawing.drawing2d/matrix/isinvertible/) { get; } | この Matrix が可逆かどうかを示す値を取得します。 |
| [OffsetX](../../aspose.drawing.drawing2d/matrix/offsetx/) { get; } | この Matrix の x 平行移動値（dx 値、または第3行第1列の要素）を取得します。 |
| [OffsetY](../../aspose.drawing.drawing2d/matrix/offsety/) { get; } | この Matrix の y 平行移動値（`dy` 値、または第3行第2列の要素）を取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Clone](../../aspose.drawing.drawing2d/matrix/clone/)() | この Matrix の正確なコピーを作成します。 |
| [Dispose](../../aspose.drawing.drawing2d/matrix/dispose/)() | この Matrix が使用しているすべてのリソースを解放します。 |
| [Invert](../../aspose.drawing.drawing2d/matrix/invert/)() | この Matrix が可逆であれば、逆行列に変換します。 |
| [Multiply](../../aspose.drawing.drawing2d/matrix/multiply/#multiply)(Matrix) | 指定された *matrix* パラメーターの行列でこの Matrix を掛け合わせ、指定された Matrix を前置します。 |
| [Multiply](../../aspose.drawing.drawing2d/matrix/multiply/#multiply_1)(Matrix, MatrixOrder) | 指定された *matrix* パラメーターの行列でこの Matrix を掛け合わせ、*order* パラメーターで指定された順序で実行します。 |
| [Reset](../../aspose.drawing.drawing2d/matrix/reset/)() | この Matrix を単位行列の要素にリセットします。 |
| [Rotate](../../aspose.drawing.drawing2d/matrix/rotate/#rotate)(float) | 原点を中心に、指定された角度で時計回りの回転をこの Matrix の前に追加します。 |
| [Rotate](../../aspose.drawing.drawing2d/matrix/rotate/#rotate_1)(float, MatrixOrder) | この Matrix に対して、原点（x と y が 0 の座標）を中心に、angle パラメーターで指定された量だけ時計回りの回転を適用します。 |
| [RotateAt](../../aspose.drawing.drawing2d/matrix/rotateat/#rotateat)(float, PointF) | point パラメーターで指定された点を中心に時計回りの回転をこの Matrix に適用し、回転を前置します。 |
| [RotateAt](../../aspose.drawing.drawing2d/matrix/rotateat/#rotateat_1)(float, PointF, MatrixOrder) | 指定された順序で、指定された点を中心に時計回りの回転をこの Matrix に適用します。 |
| [Scale](../../aspose.drawing.drawing2d/matrix/scale/#scale)(float, float) | 指定されたスケールベクトルを前置して、この Matrix に適用します。 |
| [Scale](../../aspose.drawing.drawing2d/matrix/scale/#scale_1)(float, float, MatrixOrder) | 指定された順序で、指定されたスケールベクトル（scaleX と scaleY）をこの Matrix に適用します。 |
| [Shear](../../aspose.drawing.drawing2d/matrix/shear/#shear)(float, float) | 指定されたせん断ベクトルを前置して、この Matrix に適用します。 |
| [Shear](../../aspose.drawing.drawing2d/matrix/shear/#shear_1)(float, float, MatrixOrder) | 指定された順序で、指定されたせん断ベクトルをこの Matrix に適用します。 |
| [TransformPoints](../../aspose.drawing.drawing2d/matrix/transformpoints/#transformpoints)(PointF[]) | この Matrix が表す幾何変換を、指定された点の配列に適用します。 |
| [TransformPoints](../../aspose.drawing.drawing2d/matrix/transformpoints/#transformpoints_1)(Point[]) | この Matrix が表す幾何変換を、指定された点の配列に適用します。 |
| [TransformVectors](../../aspose.drawing.drawing2d/matrix/transformvectors/)(PointF[]) | 配列内の各ベクトルを行列で乗算します。この行列の平行移動要素（第3行）は無視されます。 |
| [Translate](../../aspose.drawing.drawing2d/matrix/translate/#translate)(float, float) | 指定された平行移動ベクトル（offsetX と offsetY）を、この Matrix の先頭に付加して適用します。 |
| [Translate](../../aspose.drawing.drawing2d/matrix/translate/#translate_1)(float, float, MatrixOrder) | 指定された順序で、指定された平行移動ベクトルをこの Matrix に適用します。 |

### 参照

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


