---
title: "열거형 InterpolationMode"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.Drawing2D.InterpolationMode 열거형. InterpolationMode 열거형은 이미지가 확대되거나 회전될 때 사용되는 알고리즘을 지정합니다."
type: docs
weight: 280
url: /ko/net/aspose.drawing.drawing2d/interpolationmode/
---
## InterpolationMode enumeration

InterpolationMode 열거형은 이미지가 확대되거나 회전될 때 사용되는 알고리즘을 지정합니다.

```csharp
public enum InterpolationMode
```

### 값

| Name | 값 | 설명 |
| --- | --- | --- |
| Invalid | `-1` | QualityMode 열거형의 Invalid 요소와 동일합니다. |
| Default | `0` | 기본 모드를 지정합니다. |
| Low | `1` | 낮은 품질 보간을 지정합니다. |
| High | `2` | 높은 품질 보간을 지정합니다. |
| Bilinear | `3` | 양선형 보간을 지정합니다. 사전 필터링이 수행되지 않습니다. 이 모드는 이미지 크기를 원본 크기의 50% 이하로 축소할 때 적합하지 않습니다. |
| Bicubic | `4` | 삼차 보간을 지정합니다. 사전 필터링이 수행되지 않습니다. 이 모드는 이미지 크기를 원본 크기의 25% 이하로 축소할 때 적합하지 않습니다. |
| NearestNeighbor | `5` | 최근접 이웃 보간을 지정합니다. |
| HighQualityBilinear | `6` | 고품질 양선형 보간을 지정합니다. 고품질 축소를 보장하기 위해 사전 필터링이 수행됩니다. |
| HighQualityBicubic | `7` | 고품질 삼차 보간을 지정합니다. 고품질 축소를 보장하기 위해 사전 필터링이 수행됩니다. 이 모드는 가장 높은 품질의 변환된 이미지를 생성합니다. |

### See Also

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


