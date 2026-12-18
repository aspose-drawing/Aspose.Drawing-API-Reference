---
title: "GraphicsPathIterator.CopyData"
second_title: "Aspose.Drawing for .NET API 참조"
description: "GraphicsPathIterator 메서드. 연결된 GraphicsPath의 GraphicsPath.PathPoints 속성 및 GraphicsPath.PathTypes 속성 배열을 지정된 두 배열에 복사합니다."
type: docs
weight: 40
url: /ko/net/aspose.drawing.drawing2d/graphicspathiterator/copydata/
---
## GraphicsPathIterator.CopyData method

연결된 [`GraphicsPath`](../../graphicspath/)의 GraphicsPath.PathPoints 속성 및 GraphicsPath.PathTypes 속성 배열을 지정된 두 배열에 복사합니다.

```csharp
public int CopyData(ref PointF[] points, ref byte[] types, int startIndex, int endIndex)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| points | PointF[]& | 반환 시, 경로의 포인트를 나타내는 System.Drawing.PointF 구조체 배열을 포함합니다. |
| 유형 | Byte[]& | 반환 시, 경로의 포인트 유형을 나타내는 바이트 배열을 포함합니다. |
| startIndex | Int32 | 배열의 시작 인덱스를 지정합니다. |
| endIndex | Int32 | 배열의 끝 인덱스를 지정합니다. |

### Return Value

복사된 포인트 수.

### See Also

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


