---
title: "Graphics.CopyFromScreen"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Graphics 메서드. 화면에서 Graphics의 그리기 표면으로 픽셀 사각형에 해당하는 색상 데이터를 비트블록 전송합니다."
type: docs
weight: 240
url: /ko/net/aspose.drawing/graphics/copyfromscreen/
---
## CopyFromScreen(Point, Point, Size) {#copyfromscreen}

화면에서 Graphics의 그리기 표면으로 픽셀 사각형에 해당하는 색상 데이터를 비트 블록 전송합니다.

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| upperLeftSource | Point | 소스 사각형의 왼쪽 위 모서리에 있는 점. |
| upperLeftDestination | Point | 대상 사각형의 왼쪽 위 모서리에 있는 점. |
| blockRegionSize | Size | 전송될 영역의 크기. |

### See Also

* struct [Point](../../point/)
* struct [Size](../../size/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(int, int, int, int, Size, CopyPixelOperation) {#copyfromscreen_2}

화면에서 Graphics의 그리기 표면으로 픽셀 사각형에 해당하는 색상 데이터를 비트 블록 전송합니다.

```csharp
public void CopyFromScreen(int sourceX, int sourceY, int destinationX, int destinationY, 
    Size blockRegionSize, CopyPixelOperation copyPixelOperation)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| sourceX | Int32 | 소스 사각형의 왼쪽 위 모서리 점의 x 좌표. |
| sourceY | Int32 | 소스 사각형의 왼쪽 위 모서리 점의 y 좌표. |
| destinationX | Int32 | 대상 사각형의 왼쪽 위 모서리 점의 x 좌표. |
| destinationY | Int32 | 대상 사각형의 왼쪽 위 모서리 점의 y 좌표. |
| blockRegionSize | Size | 전송될 영역의 크기. |
| copyPixelOperation | CopyPixelOperation | 다음 중 하나인 [`CopyPixelOperation`](../../copypixeloperation/) 값. |

### See Also

* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(Point, Point, Size, CopyPixelOperation) {#copyfromscreen_1}

화면에서 Graphics의 그리기 표면으로 픽셀 사각형에 해당하는 색상 데이터를 비트 블록 전송합니다.

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize, 
    CopyPixelOperation copyPixelOperation)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| upperLeftSource | Point | 소스 사각형의 왼쪽 위 모서리에 있는 점. |
| upperLeftDestination | Point | 대상 사각형의 왼쪽 위 모서리에 있는 점. |
| blockRegionSize | Size | 전송될 영역의 크기.. |
| copyPixelOperation | CopyPixelOperation | [`CopyPixelOperation`](../../copypixeloperation/) 값 중 하나. |

### See Also

* struct [Point](../../point/)
* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


