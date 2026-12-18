---
title: "Graphics.DrawPie"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Graphics メソッド。RectangleF 構造体で指定された楕円と 2 本の放射線で定義されるパイ形状を描画します。"
type: docs
weight: 400
url: /ja/net/aspose.drawing/graphics/drawpie/
---
## DrawPie(Pen, RectangleF, float, float) {#drawpie}

RectangleF 構造体で指定された楕円と2本の放射線で定義された円弧形状を描画します。

```csharp
public void DrawPie(Pen pen, RectangleF rect, float startAngle, float sweepAngle)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| ペン | Pen | パイ形状の色、幅、スタイルを決定する Pen。 |
| rect | RectangleF | パイ形状の元になる楕円を定義する外接矩形を表す RectangleF 構造体。 |
| startAngle | Single | x 軸からパイ形状の第一側まで、時計回りに測定した角度（度）です。 |
| sweepAngle | Single | startAngle パラメーターからパイ形状の第二側まで、時計回りに測定した角度（度）です。 |

### 参照

* class [Pen](../../pen/)
* struct [RectangleF](../../rectanglef/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## DrawPie(Pen, float, float, float, float, float, float) {#drawpie_1}

座標ペア、幅、高さ、および2本の放射線で指定された楕円で定義された円弧形状を描画します。

```csharp
public void DrawPie(Pen pen, float x, float y, float width, float height, float startAngle, 
    float sweepAngle)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| ペン | Pen | パイ形状の色、幅、スタイルを決定する Pen。 |
| x | Single | 楕円を定義するバウンディング矩形の左上隅の x 座標（パイ形状の元になる楕円）。 |
| y | Single | 楕円を定義するバウンディング矩形の左上隅の y 座標（パイ形状の元になる楕円）。 |
| 幅 | Single | 楕円を定義するバウンディング矩形の幅（パイ形状の元になる楕円）。 |
| 高さ | Single | 楕円を定義するバウンディング矩形の高さ（パイ形状の元になる楕円）。 |
| startAngle | Single | x 軸からパイ形状の第一側まで、時計回りに測定した角度（度）です。 |
| sweepAngle | Single | startAngle パラメーターからパイ形状の第二側まで、時計回りに測定した角度（度）です。 |

### 参照

* class [Pen](../../pen/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


