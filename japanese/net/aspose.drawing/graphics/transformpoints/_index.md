---
title: "Graphics.TransformPoints"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Graphics メソッド。この Graphics の現在のワールド変換とページ変換を使用して、ポイントの配列をある座標空間から別の座標空間へ変換します。"
type: docs
weight: 720
url: /ja/net/aspose.drawing/graphics/transformpoints/
---
## TransformPoints(CoordinateSpace, CoordinateSpace, PointF[]) {#transformpoints}

この Graphics の現在のワールド変換とページ変換を使用して、ポイントの配列をある座標空間から別の座標空間へ変換します。

```csharp
public void TransformPoints(CoordinateSpace destSpace, CoordinateSpace srcSpace, PointF[] pts)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| destSpace | CoordinateSpace | 宛先座標空間を指定する [`CoordinateSpace`](../../../aspose.drawing.drawing2d/coordinatespace/) 列挙型のメンバーです。 |
| srcSpace | CoordinateSpace | ソース座標空間を指定する [`CoordinateSpace`](../../../aspose.drawing.drawing2d/coordinatespace/) 列挙型のメンバーです。 |
| pts | PointF[] | 変換対象のポイントを表す PointF 構造体の配列。 |

### 参照

* enum [CoordinateSpace](../../../aspose.drawing.drawing2d/coordinatespace/)
* struct [PointF](../../pointf/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## TransformPoints(CoordinateSpace, CoordinateSpace, Point[]) {#transformpoints_1}

この Graphics の現在のワールド変換とページ変換を使用して、ポイントの配列をある座標空間から別の座標空間へ変換します。

```csharp
public void TransformPoints(CoordinateSpace destSpace, CoordinateSpace srcSpace, Point[] pts)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| destSpace | CoordinateSpace | 宛先座標空間を指定する [`CoordinateSpace`](../../../aspose.drawing.drawing2d/coordinatespace/) 列挙型のメンバーです。 |
| srcSpace | CoordinateSpace | ソース座標空間を指定する [`CoordinateSpace`](../../../aspose.drawing.drawing2d/coordinatespace/) 列挙型のメンバーです。 |
| pts | Point[] | 変換対象のポイントを表す Point 構造体の配列。 |

### 参照

* enum [CoordinateSpace](../../../aspose.drawing.drawing2d/coordinatespace/)
* struct [Point](../../point/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


