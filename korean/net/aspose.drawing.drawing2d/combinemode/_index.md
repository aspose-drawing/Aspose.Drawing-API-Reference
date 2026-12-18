---
title: "열거형 CombineMode"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.Drawing2D.CombineMode 열거형. 서로 다른 클리핑 영역을 결합하는 방법을 지정합니다"
type: docs
weight: 130
url: /ko/net/aspose.drawing.drawing2d/combinemode/
---
## CombineMode enumeration

다양한 클리핑 영역을 결합하는 방법을 지정합니다.

```csharp
public enum CombineMode
```

### 값

| Name | 값 | 설명 |
| --- | --- | --- |
| Replace | `0` | 하나의 클리핑 영역이 다른 영역으로 교체됩니다. |
| Intersect | `1` | 두 클리핑 영역을 교차점으로 결합합니다. |
| Union | `2` | 두 클리핑 영역을 합집합으로 결합합니다. |
| Xor | `3` | 두 클리핑 영역을 하나 또는 다른 영역에만 포함된 영역으로 결합하지만, 두 영역 모두에 포함된 영역은 제외합니다. |
| Exclude | `4` | 기존 영역에서 새 영역을 제거한 결과로 기존 영역이 교체된다는 것을 지정합니다. 다시 말해, 새 영역이 기존 영역에서 제외됩니다. |
| Complement | `5` | 새 영역에서 기존 영역을 제거한 결과로 기존 영역이 교체된다는 것을 지정합니다. 다시 말해, 기존 영역이 새 영역에서 제외됩니다. |

### See Also

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


