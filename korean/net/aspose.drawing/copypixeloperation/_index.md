---
title: "열거형 CopyPixelOperation"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.CopyPixelOperation 열거형. 복사 픽셀 작업에서 소스 색상이 대상 색상과 결합되어 최종 색상이 되는 방식을 결정합니다."
type: docs
weight: 90
url: /ko/net/aspose.drawing/copypixeloperation/
---
## CopyPixelOperation enumeration

복사 픽셀 작업에서 소스 색상이 대상 색상과 어떻게 결합되어 최종 색상을 생성하는지 결정합니다.

```csharp
public enum CopyPixelOperation
```

### 값

| Name | 값 | 설명 |
| --- | --- | --- |
| NoMirrorBitmap | `-2147483648` | 비트맵이 반사되지 않습니다. |
| Blackness | `66` | 대상 영역은 물리 팔레트의 인덱스 0에 연결된 색상을 사용하여 채워집니다. (기본 물리 팔레트에서는 이 색상이 검정색입니다.) |
| NotSourceErase | `1114278` | 소스와 대상 색상은 Boolean `OR` 연산자를 사용하여 결합된 다음, 결과 색상이 반전됩니다. |
| NotSourceCopy | `3342344` | 반전된 소스 영역이 대상에 복사됩니다. |
| SourceErase | `4457256` | 대상 영역의 반전된 색상은 Boolean `AND` 연산자를 사용하여 소스 영역의 색상과 결합됩니다. |
| DestinationInvert | `5570569` | 대상 영역이 반전되었습니다. |
| PatInvert | `5898313` | 대상 장치 컨텍스트에서 현재 선택된 브러시의 색상이 대상의 색상과 Boolean `XOR` 연산자를 사용하여 결합됩니다. |
| SourceInvert | `6684742` | 원본 및 대상 영역의 색상이 Boolean `XOR` 연산자를 사용하여 결합됩니다. |
| SourceAnd | `8913094` | 원본 및 대상 영역의 색상이 Boolean `AND` 연산자를 사용하여 결합됩니다. |
| MergePaint | `12255782` | 반전된 원본 영역의 색상이 Boolean `OR` 연산자를 사용하여 대상 영역의 색상과 병합됩니다. |
| MergeCopy | `12583114` | 원본 영역의 색상이 대상 장치 컨텍스트에서 선택된 브러시의 색상과 Boolean `AND` 연산자를 사용하여 병합됩니다. |
| SourceCopy | `13369376` | 원본 영역이 직접 대상 영역으로 복사됩니다. |
| SourcePaint | `15597702` | 원본 및 대상 영역의 색상이 Boolean `OR` 연산자를 사용하여 결합됩니다. |
| PatCopy | `15728673` | 대상 장치 컨텍스트에서 현재 선택된 브러시가 대상 비트맵으로 복사됩니다. |
| PatPaint | `16452105` | 대상 장치 컨텍스트에서 현재 선택된 브러시의 색상이 Boolean `OR` 연산자를 사용하여 반전된 원본 영역의 색상과 결합됩니다. 이 연산의 결과는 Boolean `OR` 연산자를 사용하여 대상 영역의 색상과 다시 결합됩니다. |
| Whiteness | `16711778` | 대상 영역은 물리적 팔레트에서 인덱스 1에 해당하는 색상을 사용하여 채워집니다. (기본 물리적 팔레트에서는 이 색상이 흰색입니다.) |
| CaptureBlt | `1073741824` | 귀하의 창 위에 겹쳐진 윈도우가 결과 이미지에 포함됩니다. 기본적으로 이미지는 귀하의 창만 포함합니다. 일반적으로 이 방법은 인쇄 장치 컨텍스트에 사용할 수 없다는 점에 유의하십시오. |

### See Also

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


