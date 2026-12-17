---
title: "Graphics.CopyFromScreen"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Graphics 方法。执行位块传输，将对应于像素矩形的颜色数据从屏幕传输到 Graphics 的绘图表面。"
type: docs
weight: 240
url: /zh/net/aspose.drawing/graphics/copyfromscreen/
---
## CopyFromScreen(Point, Point, Size) {#copyfromscreen}

执行颜色数据的位块传输，将对应于像素矩形的数据从屏幕传输到 Graphics 的绘图表面。

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| upperLeftSource | Point | 源矩形左上角的点。 |
| upperLeftDestination | Point | 目标矩形左上角的点。 |
| blockRegionSize | Size | 要传输区域的大小。 |

### 另请参阅

* struct [Point](../../point/)
* struct [Size](../../size/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(int, int, int, int, Size, CopyPixelOperation) {#copyfromscreen_2}

执行颜色数据的位块传输，将对应于像素矩形的数据从屏幕传输到 Graphics 的绘图表面。

```csharp
public void CopyFromScreen(int sourceX, int sourceY, int destinationX, int destinationY, 
    Size blockRegionSize, CopyPixelOperation copyPixelOperation)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sourceX | Int32 | 源矩形左上角点的 X 坐标。 |
| sourceY | Int32 | 源矩形左上角点的 Y 坐标。 |
| destinationX | Int32 | 目标矩形左上角点的 X 坐标。 |
| destinationY | Int32 | 目标矩形左上角点的 Y 坐标。 |
| blockRegionSize | Size | 要传输区域的大小。 |
| copyPixelOperation | CopyPixelOperation | [`CopyPixelOperation`](../../copypixeloperation/) 的一个值。 |

### 另请参阅

* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(Point, Point, Size, CopyPixelOperation) {#copyfromscreen_1}

执行颜色数据的位块传输，将对应于像素矩形的数据从屏幕传输到 Graphics 的绘图表面。

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize, 
    CopyPixelOperation copyPixelOperation)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| upperLeftSource | Point | 源矩形左上角的点。 |
| upperLeftDestination | Point | 目标矩形左上角的点。 |
| blockRegionSize | Size | 要传输区域的大小。 |
| copyPixelOperation | CopyPixelOperation | [`CopyPixelOperation`](../../copypixeloperation/) 的一个值。 |

### 另请参阅

* struct [Point](../../point/)
* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


