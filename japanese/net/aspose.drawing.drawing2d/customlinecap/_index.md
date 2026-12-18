---
title: "クラス CustomLineCap"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Aspose.Drawing.Drawing2D.CustomLineCap クラス。カスタムのユーザー定義ラインキャップをカプセル化します"
type: docs
weight: 170
url: /ja/net/aspose.drawing.drawing2d/customlinecap/
---
## CustomLineCap class

カスタムのユーザー定義ライン キャップをカプセル化します。

```csharp
public class CustomLineCap : IDisposable
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [CustomLineCap](customlinecap/#constructor)(GraphicsPath, GraphicsPath) | `CustomLineCap` クラスの新しいインスタンスを、指定されたアウトラインと塗りで初期化します。 |
| [CustomLineCap](customlinecap/#constructor_1)(GraphicsPath, GraphicsPath, LineCap) | 指定された既存の LineCap 列挙体から、指定されたアウトラインと塗りを使用して `CustomLineCap` クラスの新しいインスタンスを初期化します。 |
| [CustomLineCap](customlinecap/#constructor_2)(GraphicsPath, GraphicsPath, LineCap, float) | 指定された既存の LineCap 列挙体から、指定されたアウトライン、塗り、そしてインセットを使用して `CustomLineCap` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [BaseCap](../../aspose.drawing.drawing2d/customlinecap/basecap/) { get; set; } | この CustomLineCap が基づく LineCap 列挙体を取得または設定します。 |
| [BaseInset](../../aspose.drawing.drawing2d/customlinecap/baseinset/) { get; set; } | キャップとライン間の距離を取得または設定します。 |
| [StrokeJoin](../../aspose.drawing.drawing2d/customlinecap/strokejoin/) { get; set; } | この CustomLineCap オブジェクトを構成するラインの結合方法を決定する LineJoin 列挙体を取得または設定します。 |
| [WidthScale](../../aspose.drawing.drawing2d/customlinecap/widthscale/) { get; set; } | Pen オブジェクトの幅に対するスケール量を取得または設定し、この CustomLineCap クラスオブジェクトを拡大縮小します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Clone](../../aspose.drawing.drawing2d/customlinecap/clone/)() | この CustomLineCap の正確なコピーを作成します。 |
| [Dispose](../../aspose.drawing.drawing2d/customlinecap/dispose/)() | この CustomLineCap オブジェクトが使用しているすべてのリソースを解放します。 |
| [GetStrokeCaps](../../aspose.drawing.drawing2d/customlinecap/getstrokecaps/)(out LineCap, out LineCap) | このカスタムキャップを構成するラインの開始と終了に使用されるキャップを取得します。 |
| [SetStrokeCaps](../../aspose.drawing.drawing2d/customlinecap/setstrokecaps/)(LineCap, LineCap) | このカスタムキャップを構成するラインの開始と終了に使用されるキャップを設定します。 |

### 参照

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


