---
title: "GraphicsPathIterator.NextPathType"
second_title: "Aspose.Drawing for .NET API 참조"
description: "GraphicsPathIterator 메서드. 동일한 유형을 가진 다음 데이터 포인트 그룹의 시작 인덱스와 끝 인덱스를 가져옵니다."
type: docs
weight: 90
url: /ko/net/aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/
---
## GraphicsPathIterator.NextPathType method

같은 유형을 가진 다음 데이터 포인트 그룹의 시작 인덱스와 종료 인덱스를 가져옵니다.

```csharp
public int NextPathType(out byte pathType, out int startIndex, out int endIndex)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| pathType | Byte& | [out] 그룹 내 모든 포인트가 공유하는 포인트 유형을 받습니다. 가능한 유형은 PathPointType 열거형에서 가져올 수 있습니다. |
| startIndex | Int32& | [out] 포인트 그룹의 시작 인덱스를 받습니다. |
| endIndex | Int32& | [out] 포인트 그룹의 끝 인덱스를 받습니다. |

### Return Value

이 메서드는 그룹 내 데이터 포인트 수를 반환합니다. 경로에 더 이상 그룹이 없으면 이 메서드는 0을 반환합니다.

### See Also

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


