---
title: "GraphicsPathIterator.NextMarker"
second_title: "Aspose.Drawing for .NET API 참조"
description: "GraphicsPathIterator 메서드. GraphicsPathIterator를 경로의 다음 마커로 이동하고 out 매개변수를 통해 시작 및 종료 인덱스를 반환합니다."
type: docs
weight: 80
url: /ko/net/aspose.drawing.drawing2d/graphicspathiterator/nextmarker/
---
## NextMarker(out int, out int) {#nextmarker_1}

`[`GraphicsPathIterator`](../)`를 경로의 다음 마커로 이동하고 [out] 매개변수를 통해 시작 및 종료 인덱스를 반환합니다.

```csharp
public int NextMarker(out int startIndex, out int endIndex)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| startIndex | Int32& | [out] 이 매개변수에 제공된 정수 참조는 서브패스를 시작하는 점의 인덱스를 받습니다. |
| endIndex | Int32& | [out] 이 매개변수에 제공된 정수 참조는 startIndex가 가리키는 서브패스의 끝 점 인덱스를 받습니다. |

### Return Value

이 마커와 다음 마커 사이의 점 개수.

### See Also

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextMarker(GraphicsPath) {#nextmarker}

이 [`GraphicsPathIterator`](../) 객체에는 연결된 [`GraphicsPath`](../../graphicspath/) 객체가 있습니다. 이 메서드는 연결된 [`GraphicsPath`](../../graphicspath/)를 경로의 다음 마커로 이동시키고 현재 마커와 다음 마커(또는 경로 끝) 사이에 포함된 모든 점을 매개변수로 전달된 두 번째 [`GraphicsPath`](../../graphicspath/) 객체에 복사합니다.

```csharp
public int NextMarker(GraphicsPath path)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| path | GraphicsPath | 포인트가 복사될 [`GraphicsPath`](../../graphicspath/) 객체. |

### Return Value

이 마커와 다음 마커 사이의 점 개수.

### See Also

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


