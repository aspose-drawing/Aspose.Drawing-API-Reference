---
title: "クラス CustomLineCap"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "System.Drawing.Drawing2D.CustomLineCap クラス。カスタムのユーザー定義ラインキャップをカプセル化します"
type: docs
weight: 200
url: /ja/net/system.drawing.drawing2d/customlinecap/
---
## CustomLineCap class

カスタムのユーザー定義ライン キャップをカプセル化します。

```csharp
public class CustomLineCap : ICloneable, IDisposable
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
| [BaseCap](../../system.drawing.drawing2d/customlinecap/basecap/) { get; set; } | この CustomLineCap が基づく LineCap 列挙体を取得または設定します。 |
| [BaseInset](../../system.drawing.drawing2d/customlinecap/baseinset/) { get; set; } | キャップとライン間の距離を取得または設定します。 |
| [StrokeJoin](../../system.drawing.drawing2d/customlinecap/strokejoin/) { get; set; } | この CustomLineCap オブジェクトを構成するラインの結合方法を決定する LineJoin 列挙体を取得または設定します。 |
| [WidthScale](../../system.drawing.drawing2d/customlinecap/widthscale/) { get; set; } | Pen オブジェクトの幅に対するスケール量を取得または設定し、この CustomLineCap クラスオブジェクトを拡大縮小します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Clone](../../system.drawing.drawing2d/customlinecap/clone/)() | この CustomLineCap の正確なコピーを作成します。 |
| [Dispose](../../system.drawing.drawing2d/customlinecap/dispose/)() | この CustomLineCap オブジェクトが使用しているすべてのリソースを解放します。 |
| [GetStrokeCaps](../../system.drawing.drawing2d/customlinecap/getstrokecaps/)(out LineCap, out LineCap) | このカスタムキャップを構成するラインの開始と終了に使用されるキャップを取得します。 |
| [SetStrokeCaps](../../system.drawing.drawing2d/customlinecap/setstrokecaps/)(LineCap, LineCap) | このカスタムキャップを構成するラインの開始と終了に使用されるキャップを設定します。 |

### 参照

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


