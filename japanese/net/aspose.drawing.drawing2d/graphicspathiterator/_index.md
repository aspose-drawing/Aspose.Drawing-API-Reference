---
title: "クラス GraphicsPathIterator"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Drawing2D.GraphicsPathIterator クラス。GraphicsPath のサブパスを反復処理し、各サブパスに含まれる形状のタイプをテストする機能を提供します。このクラスは継承できません"
type: docs
weight: 240
url: /ja/net/aspose.drawing.drawing2d/graphicspathiterator/
---
## GraphicsPathIterator class

GraphicsPath のサブパスを反復処理し、各サブパスに含まれる形状のタイプをテストする機能を提供します。このクラスは継承できません。

```csharp
public sealed class GraphicsPathIterator : IDisposable
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [GraphicsPathIterator](graphicspathiterator/)(GraphicsPath) | `GraphicsPathIterator` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Count](../../aspose.drawing.drawing2d/graphicspathiterator/count/) { get; } | パス内のポイント数を取得します。 |
| [SubpathCount](../../aspose.drawing.drawing2d/graphicspathiterator/subpathcount/) { get; } | パス内のサブパス数を取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [CopyData](../../aspose.drawing.drawing2d/graphicspathiterator/copydata/)(ref PointF[], ref byte[], int, int) | 関連付けられた[`GraphicsPath`](../graphicspath/)の GraphicsPath.PathPoints プロパティと GraphicsPath.PathTypes プロパティの配列を、指定された 2 つの配列にコピーします。 |
| [Dispose](../../aspose.drawing.drawing2d/graphicspathiterator/dispose/)() | アンマネージド リソースの解放、リリース、またはリセットに関連するアプリケーション定義のタスクを実行します。 |
| [Enumerate](../../aspose.drawing.drawing2d/graphicspathiterator/enumerate/)(ref PointF[], ref byte[]) | 関連付けられた[`GraphicsPath`](../graphicspath/)の GraphicsPath.PathPoints プロパティと GraphicsPath.PathTypes プロパティの配列を、指定された 2 つの配列にコピーします。 |
| [HasCurve](../../aspose.drawing.drawing2d/graphicspathiterator/hascurve/)() | この `GraphicsPathIterator` に関連付けられたパスが曲線を含むかどうかを示します。 |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker)(GraphicsPath) | この `GraphicsPathIterator` オブジェクトには、[`GraphicsPath`](../graphicspath/) オブジェクトが関連付けられています。このメソッドは、関連付けられた [`GraphicsPath`](../graphicspath/) をパス内の次のマーカーへ進め、現在のマーカーと次のマーカー（またはパスの終端）の間に含まれるすべてのポイントを、パラメーターとして渡された 2 番目の [`GraphicsPath`](../graphicspath/) オブジェクトにコピーします。 |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker_1)(out int, out int) | `GraphicsPathIterator` をパス内の次のマーカーへ進め、開始インデックスと終了インデックスを [out] パラメーターで返します。 |
| [NextPathType](../../aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/)(out byte, out int, out int) | 同じタイプを持つ次のデータポイント群の開始インデックスと終了インデックスを取得します。 |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath)(GraphicsPath, out bool) | この `GraphicsPathIterator` の関連パスから次の図形（サブパス）を取得します。 |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath_1)(out int, out int, out bool) | `GraphicsPathIterator` をパス内の次のサブパスへ移動します。次のサブパスの開始インデックスと終了インデックスは [out] パラメーターに格納されます。 |
| [Rewind](../../aspose.drawing.drawing2d/graphicspathiterator/rewind/)() | この `GraphicsPathIterator` を関連パスの先頭に巻き戻します。 |

### 参照

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


