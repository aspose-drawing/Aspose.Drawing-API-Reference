---
title: "GraphicsPath.AddCurve"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "GraphicsPath メソッド。現在の図形にスプライン曲線を追加します。カーディナルスプライン曲線が使用されます。これは、曲線が配列内の各ポイントを通過するためです。"
type: docs
weight: 110
url: /ja/net/aspose.drawing.drawing2d/graphicspath/addcurve/
---
## AddCurve(Point[]) {#addcurve_3}

現在の図形にスプライン曲線を追加します。カーディナルスプライン曲線が使用されます。これは、曲線が配列内の各点を通過するためです。

```csharp
public void AddCurve(Point[] points)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| points | Point[] | 曲線を定義するポイントを表す Point 構造体の配列です。 |

### 参照

* struct [Point](../../../aspose.drawing/point/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[]) {#addcurve}

現在の図形にスプライン曲線を追加します。カーディナルスプライン曲線が使用されます。これは、曲線が配列内の各点を通過するためです。

```csharp
public void AddCurve(PointF[] points)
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

## AddCurve(PointF[], float) {#addcurve_2}

現在の図形にスプライン曲線を追加します。

```csharp
public void AddCurve(PointF[] points, float tension)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| points | PointF[] | 曲線を定義するポイントを表す PointF 構造体の配列です。 |
| tension | Single | 制御ポイント間で曲線が曲がる量を指定する値です。1 より大きい値は予測できない結果をもたらします。 |

### 参照

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], int, int, float) {#addcurve_1}

現在の図形にスプライン曲線を追加します。

```csharp
public void AddCurve(PointF[] points, int offset, int numberOfSegments, float tension)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| points | PointF[] | 曲線を定義するポイントを表す PointF 構造体の配列です。 |
| offset | Int32 | *points* 配列内で曲線の最初のポイントとして使用される要素のインデックスです。 |
| numberOfSegments | Int32 | 曲線を描画するために使用されるセグメント数です。セグメントは 2 つのポイントを結ぶ線と考えることができます。 |
| tension | Single | 制御ポイント間で曲線が曲がる量を指定する値です。1 より大きい値は予測できない結果をもたらします。 |

### 参照

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


