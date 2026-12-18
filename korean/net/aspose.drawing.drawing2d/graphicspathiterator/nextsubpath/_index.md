---
title: "GraphicsPathIterator.NextSubpath"
second_title: "Aspose.Drawing for .NET API 참조"
description: "GraphicsPathIterator 메서드. GraphicsPathIterator를 경로의 다음 서브패스로 이동합니다. 다음 서브패스의 시작 인덱스와 끝 인덱스는 out 매개변수에 포함됩니다."
type: docs
weight: 100
url: /ko/net/aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/
---
## NextSubpath(out int, out int, out bool) {#nextsubpath_1}

[`GraphicsPathIterator`](../)를 경로의 다음 서브패스로 이동합니다. 다음 서브패스의 시작 인덱스와 끝 인덱스는 [out] 매개변수에 포함됩니다.

```csharp
public int NextSubpath(out int startIndex, out int endIndex, out bool isClosed)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| startIndex | Int32& | [out] 다음 서브패스의 시작 인덱스를 받습니다. |
| endIndex | Int32& | [out] 다음 서브패스의 끝 인덱스를 받습니다. |
| isClosed | Boolean& | [out] 서브패스가 닫혔는지 여부를 나타냅니다. |

### Return Value

검색된 도형(서브패스)의 데이터 포인트 수입니다. 더 이상 검색할 도형이 없으면 0이 반환됩니다.

### See Also

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextSubpath(GraphicsPath, out bool) {#nextsubpath}

이 [`GraphicsPathIterator`](../)와 연결된 경로에서 다음 도형(서브패스)을 가져옵니다.

```csharp
public int NextSubpath(GraphicsPath path, out bool isClosed)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| path | GraphicsPath | `[`GraphicsPath`](../../graphicspath/)`는 이 반복기에 대해 검색된 도형(서브패스)의 데이터 포인트와 일치하도록 데이터 포인트가 설정됩니다. |
| isClosed | Boolean& | [out] 현재 서브패스가 닫혔는지 여부를 나타냅니다. 도형이 닫혔으면 true이고, 그렇지 않으면 false입니다. |

### Return Value

검색된 도형(서브패스)의 데이터 포인트 수입니다. 더 이상 검색할 도형이 없으면 0이 반환됩니다.

### See Also

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


