---
title: "クラス TextureBrush"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.TextureBrush クラス。TextureBrush クラスの各プロパティは、画像を使用して形状の内部を塗りつぶす Brush オブジェクトです。このクラスは継承できません。"
type: docs
weight: 1210
url: /ja/net/aspose.drawing/texturebrush/
---
## TextureBrush class

TextureBrush クラスの各プロパティは、画像を使用して形状の内部を塗りつぶす Brush オブジェクトです。このクラスは継承できません。

```csharp
public sealed class TextureBrush : Brush
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [TextureBrush](texturebrush/#constructor)(Image) | 指定された画像を使用する `TextureBrush` クラスの新しいインスタンスを初期化します。 |
| [TextureBrush](texturebrush/#constructor_3)(Image, RectangleF) | 指定された画像と境界矩形を使用する `TextureBrush` クラスの新しいインスタンスを初期化します。 |
| [TextureBrush](texturebrush/#constructor_1)(Image, WrapMode) | 指定された画像とラップモードを使用する `TextureBrush` クラスの新しいインスタンスを初期化します。 |
| [TextureBrush](texturebrush/#constructor_4)(Image, RectangleF, ImageAttributes) | 指定された画像、境界矩形、および画像属性を使用する `TextureBrush` クラスの新しいインスタンスを初期化します。 |
| [TextureBrush](texturebrush/#constructor_2)(Image, WrapMode, RectangleF) | 指定された画像、ラップモード、境界矩形を使用する `TextureBrush` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Image](../../aspose.drawing/texturebrush/image/) { get; } | この TextureBrush オブジェクトに関連付けられた Image オブジェクトを取得します。 |
| [Transform](../../aspose.drawing/texturebrush/transform/) { get; set; } | この TextureBrush オブジェクトに関連付けられた画像のローカル幾何変換を定義する Matrix オブジェクトのコピーを取得または設定します。 |
| [WrapMode](../../aspose.drawing/texturebrush/wrapmode/) { get; set; } | この TextureBrush オブジェクトのラップモードを示す WrapMode 列挙体を取得または設定します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| override [Clone](../../aspose.drawing/texturebrush/clone/)() | この TextureBrush オブジェクトの正確なコピーを作成します。 |
| [Dispose](../../aspose.drawing/brush/dispose/)() | この Brush オブジェクトが使用しているすべてのリソースを解放します。 |
| [MultiplyTransform](../../aspose.drawing/texturebrush/multiplytransform/#multiplytransform)(Matrix) | この TextureBrush オブジェクトのローカル幾何変換を表す Matrix オブジェクトに、指定された Matrix オブジェクトを前置して乗算します。 |
| [MultiplyTransform](../../aspose.drawing/texturebrush/multiplytransform/#multiplytransform_1)(Matrix, MatrixOrder) | この TextureBrush オブジェクトのローカル幾何変換を表す Matrix オブジェクトに、指定された順序で指定された Matrix オブジェクトを乗算します。 |
| [ResetTransform](../../aspose.drawing/texturebrush/resettransform/)() | この TextureBrush オブジェクトの Transform プロパティを単位行列にリセットします。 |
| [RotateTransform](../../aspose.drawing/texturebrush/rotatetransform/#rotatetransform)(float) | この TextureBrush オブジェクトのローカル幾何変換を指定された量だけ回転させます。このメソッドは回転を変換に前置します。 |
| [RotateTransform](../../aspose.drawing/texturebrush/rotatetransform/#rotatetransform_1)(float, MatrixOrder) | この TextureBrush オブジェクトのローカル幾何変換を、指定された順序で指定された量だけ回転させます。 |
| [ScaleTransform](../../aspose.drawing/texturebrush/scaletransform/#scaletransform)(float, float) | この TextureBrush オブジェクトのローカル幾何変換を指定された量だけ拡大縮小します。このメソッドは拡大縮小行列を変換に前置します。 |
| [ScaleTransform](../../aspose.drawing/texturebrush/scaletransform/#scaletransform_1)(float, float, MatrixOrder) | この TextureBrush オブジェクトのローカル幾何変換を、指定された順序で指定された量だけ拡大縮小します。 |
| [TranslateTransform](../../aspose.drawing/texturebrush/translatetransform/#translatetransform)(float, float) | この TextureBrush オブジェクトのローカル幾何変換を指定された寸法だけ平行移動します。このメソッドは平行移動を変換に前置します。 |
| [TranslateTransform](../../aspose.drawing/texturebrush/translatetransform/#translatetransform_1)(float, float, MatrixOrder) | この TextureBrush オブジェクトのローカル幾何変換を、指定された順序で指定された寸法だけ平行移動します。 |

### 参照

* class [Brush](../brush/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


