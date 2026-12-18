---
title: "Class GraphicsPathIterator"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.Drawing2D.GraphicsPathIterator 클래스. GraphicsPath의 하위 경로를 순회하고 각 하위 경로에 포함된 도형 유형을 테스트하는 기능을 제공합니다. 이 클래스는 상속할 수 없습니다."
type: docs
weight: 240
url: /ko/net/aspose.drawing.drawing2d/graphicspathiterator/
---
## GraphicsPathIterator class

GraphicsPath의 서브패스를 반복하고 각 서브패스에 포함된 도형 유형을 테스트할 수 있는 기능을 제공합니다. 이 클래스는 상속될 수 없습니다.

```csharp
public sealed class GraphicsPathIterator : IDisposable
```

## Constructors

| Name | 설명 |
| --- | --- |
| [GraphicsPathIterator](graphicspathiterator/)(GraphicsPath) | `GraphicsPathIterator` 클래스의 새 인스턴스를 초기화합니다. |

## Properties

| Name | 설명 |
| --- | --- |
| [Count](../../aspose.drawing.drawing2d/graphicspathiterator/count/) { get; } | 경로에 있는 점의 수를 가져옵니다. |
| [SubpathCount](../../aspose.drawing.drawing2d/graphicspathiterator/subpathcount/) { get; } | 경로에 있는 하위 경로의 수를 가져옵니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| [CopyData](../../aspose.drawing.drawing2d/graphicspathiterator/copydata/)(ref PointF[], ref byte[], int, int) | 연관된 [`GraphicsPath`](../graphicspath/)의 GraphicsPath.PathPoints 속성과 GraphicsPath.PathTypes 속성 배열을 지정된 두 배열에 복사합니다. |
| [Dispose](../../aspose.drawing.drawing2d/graphicspathiterator/dispose/)() | 비관리 리소스를 해제, 릴리스 또는 재설정과 관련된 애플리케이션 정의 작업을 수행합니다. |
| [Enumerate](../../aspose.drawing.drawing2d/graphicspathiterator/enumerate/)(ref PointF[], ref byte[]) | 연관된 [`GraphicsPath`](../graphicspath/)의 GraphicsPath.PathPoints 속성과 GraphicsPath.PathTypes 속성 배열을 지정된 두 배열에 복사합니다. |
| [HasCurve](../../aspose.drawing.drawing2d/graphicspathiterator/hascurve/)() | `GraphicsPathIterator`와 연관된 경로에 곡선이 포함되어 있는지 나타냅니다. |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker)(GraphicsPath) | `GraphicsPathIterator` 객체에는 연관된 [`GraphicsPath`](../graphicspath/) 객체가 있습니다. 이 메서드는 연관된 [`GraphicsPath`](../graphicspath/)를 경로의 다음 마커로 이동시키고 현재 마커와 다음 마커(또는 경로 끝) 사이에 포함된 모든 점을 매개변수로 전달된 두 번째 [`GraphicsPath`](../graphicspath/) 객체에 복사합니다. |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker_1)(out int, out int) | `GraphicsPathIterator`를 경로의 다음 마커로 이동시키고 [out] 매개변수를 통해 시작 및 종료 인덱스를 반환합니다. |
| [NextPathType](../../aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/)(out byte, out int, out int) | 같은 유형을 가진 다음 데이터 포인트 그룹의 시작 인덱스와 종료 인덱스를 가져옵니다. |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath)(GraphicsPath, out bool) | 이 `GraphicsPathIterator`와 연관된 경로에서 다음 도형(하위 경로)을 가져옵니다. |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath_1)(out int, out int, out bool) | `GraphicsPathIterator`를 경로의 다음 하위 경로로 이동합니다. 다음 하위 경로의 시작 인덱스와 종료 인덱스는 [out] 매개변수에 포함됩니다. |
| [Rewind](../../aspose.drawing.drawing2d/graphicspathiterator/rewind/)() | 이 `GraphicsPathIterator`를 연관된 경로의 시작으로 되감습니다. |

### See Also

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


