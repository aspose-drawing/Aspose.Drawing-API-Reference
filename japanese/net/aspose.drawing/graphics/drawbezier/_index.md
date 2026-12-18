---
title: "Graphics.DrawBezier"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Graphics メソッド。4 つの PointF 構造体で定義された Bézier スプラインを描画します"
type: docs
weight: 270
url: /ja/net/aspose.drawing/graphics/drawbezier/
---
## DrawBezier(Pen, PointF, PointF, PointF, PointF) {#drawbezier}

4 つの PointF 構造体で定義されたベジェ スプラインを描画します。

```csharp
public void DrawBezier(Pen pen, PointF pt1, PointF pt2, PointF pt3, PointF pt4)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| ペン | Pen | 曲線の色、幅、スタイルを決定する Pen |
| pt1 | PointF | 曲線の開始点を表す PointF 構造体 |
| pt2 | PointF | 曲線の最初の制御点を表す PointF 構造体 |
| pt3 | PointF | 曲線の第二の制御点を表す PointF 構造体 |
| pt4 | PointF | 曲線の終了点を表す PointF 構造体 |

### 参照

* class [Pen](../../pen/)
* struct [PointF](../../pointf/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## DrawBezier(Pen, float, float, float, float, float, float, float, float) {#drawbezier_1}

点を表す 4 つの座標ペアで定義されたベジェ スプラインを描画します。

```csharp
public void DrawBezier(Pen pen, float x1, float y1, float x2, float y2, float x3, float y3, 
    float x4, float y4)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| ペン | Pen | 曲線の色、幅、スタイルを決定する Pen |
| x1 | Single | 曲線の開始点の x 座標 |
| y1 | Single | 曲線の開始点の y 座標 |
| x2 | Single | 曲線の最初の制御点の x 座標 |
| y2 | Single | 曲線の最初の制御点の y 座標 |
| x3 | Single | 曲線の第二の制御点の x 座標 |
| y3 | Single | 曲線の第二の制御点の y 座標 |
| x4 | Single | 曲線の終点の x 座標です。 |
| y4 | Single | 曲線の終点の y 座標です。 |

### 参照

* class [Pen](../../pen/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


