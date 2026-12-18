---
title: "Graphics.CopyFromScreen"
second_title: "Aspose.Drawing（.NET 用）API リファレンス"
description: "Graphics メソッド。画面から Graphics の描画サーフェスへ、ピクセルの矩形に対応するカラー データのビットブロック転送を実行します。"
type: docs
weight: 240
url: /ja/net/aspose.drawing/graphics/copyfromscreen/
---
## CopyFromScreen(Point, Point, Size) {#copyfromscreen}

画面から Graphics の描画面へ、ピクセルの矩形に対応するカラー データのビットブロック転送を実行します。

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| upperLeftSource | Point | ソース矩形の左上隅にある点。 |
| upperLeftDestination | Point | 宛先矩形の左上隅にある点。 |
| blockRegionSize | Size | 転送される領域のサイズ。 |

### 参照

* struct [Point](../../point/)
* struct [Size](../../size/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(int, int, int, int, Size, CopyPixelOperation) {#copyfromscreen_2}

画面から Graphics の描画面へ、ピクセルの矩形に対応するカラー データのビットブロック転送を実行します。

```csharp
public void CopyFromScreen(int sourceX, int sourceY, int destinationX, int destinationY, 
    Size blockRegionSize, CopyPixelOperation copyPixelOperation)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| sourceX | Int32 | ソース矩形の左上隅にある点の X 座標。 |
| sourceY | Int32 | ソース矩形の左上隅にある点の Y 座標。 |
| destinationX | Int32 | 宛先矩形の左上隅にある点の X 座標。 |
| destinationY | Int32 | 宛先矩形の左上隅にある点の Y 座標。 |
| blockRegionSize | Size | 転送される領域のサイズ。 |
| copyPixelOperation | CopyPixelOperation | [`CopyPixelOperation`](../../copypixeloperation/) のいずれかの値。 |

### 参照

* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(Point, Point, Size, CopyPixelOperation) {#copyfromscreen_1}

画面から Graphics の描画面へ、ピクセルの矩形に対応するカラー データのビットブロック転送を実行します。

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize, 
    CopyPixelOperation copyPixelOperation)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| upperLeftSource | Point | ソース矩形の左上隅にある点。 |
| upperLeftDestination | Point | 宛先矩形の左上隅にある点。 |
| blockRegionSize | Size | 転送される領域のサイズ.. |
| copyPixelOperation | CopyPixelOperation | [`CopyPixelOperation`](../../copypixeloperation/) の値の一つです。 |

### 参照

* struct [Point](../../point/)
* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


