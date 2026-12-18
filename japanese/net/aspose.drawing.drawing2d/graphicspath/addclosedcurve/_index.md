---
title: "GraphicsPath.AddClosedCurve"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "GraphicsPath メソッド。このパスに閉じた曲線を追加します。配列内の各点を通過するため、カーディナルスプライン曲線が使用されます"
type: docs
weight: 100
url: /ja/net/aspose.drawing.drawing2d/graphicspath/addclosedcurve/
---
## AddClosedCurve(PointF[]) {#addclosedcurve}

このパスに閉じた曲線を追加します。曲線が配列内の各ポイントを通過するため、カーディナルスプライン曲線が使用されます。

```csharp
public void AddClosedCurve(PointF[] points)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| points | PointF[] | 曲線を定義するポイントを表す PointF 構造体の配列です。 |

### 参照

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddClosedCurve(PointF[], float) {#addclosedcurve_1}

このパスに閉じた曲線を追加します。曲線が配列内の各ポイントを通過するため、カーディナルスプライン曲線が使用されます。

```csharp
public void AddClosedCurve(PointF[] points, float tension)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| points | PointF[] | 曲線を定義するポイントを表す PointF 構造体の配列です。 |
| tension | Single | 0 から 1 の範囲の値で、点間の曲線の曲がり具合を指定します。0 は最小の曲線（最も鋭い角）で、1 は最も滑らかな曲線です |

### 参照

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


