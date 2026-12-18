---
title: "열거형 ImageFlags"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.Imaging.ImageFlags 열거형. Image 객체에 포함된 픽셀 데이터의 속성을 지정합니다. Flags 속성은 이 열거형의 멤버를 반환합니다. 이 열거형은 멤버 값을 비트 단위로 조합할 수 있도록 하는 FlagsAttribute 특성을 가지고 있습니다."
type: docs
weight: 730
url: /ko/net/aspose.drawing.imaging/imageflags/
---
## ImageFlags enumeration

`[`Image`](../../aspose.drawing/image/)` 객체에 포함된 픽셀 데이터의 속성을 지정합니다. Flags 속성은 이 열거형의 멤버를 반환합니다. 이 열거형은 멤버 값을 비트 단위로 조합할 수 있도록 하는 FlagsAttribute 특성을 가지고 있습니다.

```csharp
[Flags]
public enum ImageFlags
```

### 값

| Name | 값 | 설명 |
| --- | --- | --- |
| None | `0` | 형식 정보가 없습니다. |
| Scalable | `1` | 픽셀 데이터는 확장 가능합니다. |
| HasAlpha | `2` | 픽셀 데이터에는 알파 정보가 포함됩니다. |
| HasTranslucent | `4` | 픽셀 데이터에 0(투명) 및 255(불투명) 이외의 알파 값이 있음을 지정합니다. |
| PartiallyScalable | `8` | 픽셀 데이터는 부분적으로 확장 가능하지만 몇 가지 제한이 있습니다. |
| ColorSpaceRgb | `10` | 픽셀 데이터는 RGB 색 공간을 사용합니다. |
| ColorSpaceCmyk | `20` | 픽셀 데이터는 CMYK 색 공간을 사용합니다. |
| ColorSpaceGray | `40` | 픽셀 데이터는 그레이스케일입니다. |
| ColorSpaceYcbcr | `80` | 이미지가 YCBCR 색 공간을 사용하여 저장됨을 지정합니다. |
| ColorSpaceYcck | `100` | 이미지가 YCCK 색 공간을 사용하여 저장됨을 지정합니다. |
| HasRealDpi | `1000` | 이미지에 인치당 점(dpi) 정보가 저장됨을 지정합니다. |
| HasRealPixelSize | `2000` | 픽셀 크기가 이미지에 저장된다는 것을 지정합니다. |
| ReadOnly | `10000` | 픽셀 데이터는 읽기 전용입니다. |
| Caching | `20000` | 픽셀 데이터를 더 빠른 액세스를 위해 캐시할 수 있습니다. |

### See Also

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


