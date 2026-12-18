---
title: "Graphics.DrawArc"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Graphics メソッド。RectangleF 構造体で指定された楕円の一部を表す弧を描画します。"
type: docs
weight: 260
url: /ja/net/aspose.drawing/graphics/drawarc/
---
## DrawArc(Pen, RectangleF, float, float) {#drawarc}

RectangleF 構造体で指定された楕円の一部を表す弧を描画します。

```csharp
public void DrawArc(Pen pen, RectangleF rect, float startAngle, float sweepAngle)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| ペン | Pen | 弧の色、幅、スタイルを決定する Pen。 |
| rect | RectangleF | RectangleF 構造体は楕円の境界を定義します。 |
| startAngle | Single | 弧の開始点まで、x 軸から時計回りに測定した角度（度）。 |
| sweepAngle | Single | 開始角度パラメータから円弧の終了点まで、時計回りに測定された角度（度）です。 |

### 参照

* class [Pen](../../pen/)
* struct [RectangleF](../../rectanglef/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## DrawArc(Pen, float, float, float, float, float, float) {#drawarc_1}

座標のペア、幅、高さで指定された楕円の一部を表す弧を描画します。

```csharp
public void DrawArc(Pen pen, float x, float y, float width, float height, float startAngle, 
    float sweepAngle)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| ペン | Pen | 弧の色、幅、スタイルを決定する Pen。 |
| x | Single | 楕円を定義する矩形の左上隅の x 座標です。 |
| y | Single | 楕円を定義する矩形の左上隅の y 座標です。 |
| 幅 | Single | 楕円を定義する矩形の幅です。 |
| 高さ | Single | 楕円を定義する矩形の高さです。 |
| startAngle | Single | 弧の開始点まで、x 軸から時計回りに測定した角度（度）。 |
| sweepAngle | Single | 開始角度パラメータから円弧の終了点まで、時計回りに測定された角度（度）です。 |

### 参照

* class [Pen](../../pen/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


