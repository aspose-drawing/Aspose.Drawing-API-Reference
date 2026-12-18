---
title: "열거형 TextRenderingHint"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.Text.TextRenderingHint 열거형. 텍스트 렌더링 품질을 지정합니다."
type: docs
weight: 1200
url: /ko/net/aspose.drawing.text/textrenderinghint/
---
## TextRenderingHint enumeration

텍스트 렌더링 품질을 지정합니다.

```csharp
public enum TextRenderingHint
```

### 값

| Name | 값 | 설명 |
| --- | --- | --- |
| SystemDefault | `0` | 각 문자는 시스템 기본 렌더링 힌트를 사용하여 해당 글리프 비트맵으로 그려집니다. 텍스트는 사용자가 시스템에 선택한 폰트 부드럽게 처리 설정에 따라 그려집니다. |
| SingleBitPerPixelGridFit | `1` | 각 문자는 글리프 비트맵으로 그려집니다. 힌팅을 사용하여 줄기와 곡선에서 문자 모양을 개선합니다. |
| SingleBitPerPixel | `2` | 각 문자는 해당 글리프 비트맵을 사용하여 그려집니다. 힌팅이 사용되지 않습니다. |
| AntiAliasGridFit | `3` | 각 문자는 힌팅이 적용된 안티앨리어싱 글리프 비트맵을 사용하여 그려집니다. 안티앨리어싱으로 인해 품질이 훨씬 향상되지만, 성능 비용이 더 높습니다. |
| AntiAlias | `4` | 각 문자는 힌팅 없이 안티앨리어싱 글리프 비트맵을 사용하여 그려집니다. 안티앨리어싱으로 인해 품질이 향상됩니다. 힌팅이 꺼져 있기 때문에 줄기 너비 차이가 눈에 띌 수 있습니다. |
| ClearTypeGridFit | `5` | 각 문자는 힌팅이 적용된 글리프 ClearType 비트맵을 사용하여 그려집니다. 최고 품질 설정입니다. ClearType 글꼴 기능을 활용하기 위해 사용됩니다. |

### See Also

* namespace [Aspose.Drawing.Text](../../aspose.drawing.text/)
* assembly [Aspose.Drawing.Common](../../)


