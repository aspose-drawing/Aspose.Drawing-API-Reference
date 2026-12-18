---
title: "클래스 ImageAttributes"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.Imaging.ImageAttributes class. 비트맵 및 메타파일 색상이 렌더링 중에 어떻게 조작되는지에 대한 정보를 포함합니다"
type: docs
weight: 710
url: /ko/net/aspose.drawing.imaging/imageattributes/
---
## ImageAttributes class

렌더링 중 비트맵 및 메타파일 색상이 어떻게 조작되는지에 대한 정보를 포함합니다.

```csharp
public sealed class ImageAttributes : IDisposable
```

## Constructors

| Name | 설명 |
| --- | --- |
| [ImageAttributes](imageattributes/)() | `ImageAttributes` 클래스의 새 인스턴스를 초기화합니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| [ClearBrushRemapTable](../../aspose.drawing.imaging/imageattributes/clearbrushremaptable/)() | 이 ImageAttributes 객체의 브러시 색상 재매핑 테이블을 지웁니다. |
| [ClearColorKey](../../aspose.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey)() | 기본 카테고리에 대한 색상 키(투명도 범위)를 지웁니다. |
| [ClearColorKey](../../aspose.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey_1)(ColorAdjustType) | 지정된 카테고리에 대한 색상 키(투명도 범위)를 지웁니다. |
| [ClearColorMatrix](../../aspose.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix)() | 기본 카테고리에 대한 색상 보정 매트릭스를 지웁니다. |
| [ClearColorMatrix](../../aspose.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix_1)(ColorAdjustType) | 지정된 카테고리에 대한 색상 보정 매트릭스를 지웁니다. |
| [ClearGamma](../../aspose.drawing.imaging/imageattributes/cleargamma/#cleargamma)() | 기본 카테고리에 대한 감마 보정을 비활성화합니다. |
| [ClearGamma](../../aspose.drawing.imaging/imageattributes/cleargamma/#cleargamma_1)(ColorAdjustType) | 지정된 카테고리에 대한 감마 보정을 비활성화합니다. |
| [ClearNoOp](../../aspose.drawing.imaging/imageattributes/clearnoop/#clearnoop)() | 기본 카테고리에 대한 NoOp 설정을 지웁니다. |
| [ClearNoOp](../../aspose.drawing.imaging/imageattributes/clearnoop/#clearnoop_1)(ColorAdjustType) | 지정된 카테고리에 대한 NoOp 설정을 지웁니다. |
| [ClearOutputChannel](../../aspose.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel)() | 기본 카테고리에 대한 CMYK(시안-마젠타-옐로우-블랙) 출력 채널 설정을 지웁니다. |
| [ClearOutputChannel](../../aspose.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel_1)(ColorAdjustType) | 지정된 카테고리에 대한 (시안-마젠타-옐로우-블랙) 출력 채널 설정을 지웁니다. |
| [ClearOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile)() | 기본 카테고리에 대한 출력 채널 색상 프로파일 설정을 지웁니다. |
| [ClearOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile_1)(ColorAdjustType) | 지정된 카테고리에 대한 출력 채널 색상 프로파일 설정을 지웁니다. |
| [ClearRemapTable](../../aspose.drawing.imaging/imageattributes/clearremaptable/#clearremaptable)() | 기본 카테고리에 대한 색상 재매핑 테이블을 지웁니다. |
| [ClearRemapTable](../../aspose.drawing.imaging/imageattributes/clearremaptable/#clearremaptable_1)(ColorAdjustType) | 지정된 카테고리에 대한 색상 재매핑 테이블을 지웁니다. |
| [ClearThreshold](../../aspose.drawing.imaging/imageattributes/clearthreshold/#clearthreshold)() | 기본 카테고리에 대한 임계값을 지웁니다. |
| [ClearThreshold](../../aspose.drawing.imaging/imageattributes/clearthreshold/#clearthreshold_1)(ColorAdjustType) | 지정된 카테고리에 대한 임계값을 지웁니다. |
| [Clone](../../aspose.drawing.imaging/imageattributes/clone/)() | 이 ImageAttributes 객체의 정확한 복사본을 생성합니다. |
| [Dispose](../../aspose.drawing.imaging/imageattributes/dispose/)() | 이 ImageAttributes 객체가 사용한 모든 리소스를 해제합니다. |
| [GetAdjustedPalette](../../aspose.drawing.imaging/imageattributes/getadjustedpalette/)(ColorPalette, ColorAdjustType) | 지정된 카테고리의 조정 설정에 따라 팔레트의 색상을 조정합니다. |
| [SetBrushRemapTable](../../aspose.drawing.imaging/imageattributes/setbrushremaptable/)(ColorMap[]) | 브러시 카테고리에 대한 색상 재매핑 테이블을 설정합니다. |
| [SetColorKey](../../aspose.drawing.imaging/imageattributes/setcolorkey/#setcolorkey)(Color, Color) | 기본 카테고리에 대한 색상 키를 설정합니다. |
| [SetColorKey](../../aspose.drawing.imaging/imageattributes/setcolorkey/#setcolorkey_1)(Color, Color, ColorAdjustType) | 지정된 카테고리에 대한 색상 키(투명도 범위)를 설정합니다. |
| [SetColorMatrices](../../aspose.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices)(ColorMatrix, ColorMatrix) | 기본 카테고리에 대한 색상 조정 행렬 및 그레이스케일 조정 행렬을 설정합니다. |
| [SetColorMatrices](../../aspose.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_1)(ColorMatrix, ColorMatrix, ColorMatrixFlag) | 기본 카테고리에 대한 색상 조정 행렬 및 그레이스케일 조정 행렬을 설정합니다. |
| [SetColorMatrices](../../aspose.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_2)(ColorMatrix, ColorMatrix, ColorMatrixFlag, ColorAdjustType) | 지정된 카테고리에 대한 색상 조정 행렬 및 그레이스케일 조정 행렬을 설정합니다. |
| [SetColorMatrix](../../aspose.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix)(ColorMatrix) | 기본 카테고리에 대한 색상 조정 행렬을 설정합니다. |
| [SetColorMatrix](../../aspose.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_1)(ColorMatrix, ColorMatrixFlag) | 기본 카테고리에 대한 색상 조정 행렬을 설정합니다. |
| [SetColorMatrix](../../aspose.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_2)(ColorMatrix, ColorMatrixFlag, ColorAdjustType) | 지정된 카테고리에 대한 색상 조정 행렬을 설정합니다. |
| [SetGamma](../../aspose.drawing.imaging/imageattributes/setgamma/#setgamma)(float) | 기본 카테고리에 대한 감마 값을 설정합니다. |
| [SetGamma](../../aspose.drawing.imaging/imageattributes/setgamma/#setgamma_1)(float, ColorAdjustType) | 지정된 카테고리에 대한 감마 값을 설정합니다. |
| [SetNoOp](../../aspose.drawing.imaging/imageattributes/setnoop/#setnoop)() | 기본 카테고리에 대한 색상 조정을 끕니다. [`ClearNoOp`](./clearnoop/) 메서드를 호출하면 [`SetNoOp`](./setnoop/) 메서드를 호출하기 전에 적용되어 있던 색상 조정 설정을 복원할 수 있습니다. |
| [SetNoOp](../../aspose.drawing.imaging/imageattributes/setnoop/#setnoop_1)(ColorAdjustType) | 지정된 카테고리에 대한 색상 조정을 끕니다. [`ClearNoOp`](./clearnoop/) 메서드를 호출하면 [`SetNoOp`](./setnoop/) 메서드를 호출하기 전에 적용되어 있던 색상 조정 설정을 복원할 수 있습니다. |
| [SetOutputChannel](../../aspose.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel)(ColorChannelFlag) | 기본 카테고리에 대한 CMYK(시안-마젠타-옐로-블랙) 출력 채널을 설정합니다. |
| [SetOutputChannel](../../aspose.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel_1)(ColorChannelFlag, ColorAdjustType) | 지정된 카테고리에 대한 CMYK(시안-마젠타-옐로-블랙) 출력 채널을 설정합니다. |
| [SetOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile)(string) | 기본 카테고리에 대한 출력 채널 색상 프로파일 파일을 설정합니다. |
| [SetOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile_1)(string, ColorAdjustType) | 지정된 카테고리에 대한 출력 채널 색상 프로파일 파일을 설정합니다. |
| [SetRemapTable](../../aspose.drawing.imaging/imageattributes/setremaptable/#setremaptable)(ColorMap[]) | 기본 카테고리에 대한 색상 재매핑 테이블을 설정합니다. |
| [SetRemapTable](../../aspose.drawing.imaging/imageattributes/setremaptable/#setremaptable_1)(ColorMap[], ColorAdjustType) | 지정된 카테고리에 대한 색상 재매핑 테이블을 설정합니다. |
| [SetThreshold](../../aspose.drawing.imaging/imageattributes/setthreshold/#setthreshold)(float) | 기본 카테고리의 임계값(투명도 범위)을 설정합니다. |
| [SetThreshold](../../aspose.drawing.imaging/imageattributes/setthreshold/#setthreshold_1)(float, ColorAdjustType) | 지정된 카테고리의 임계값(투명도 범위)을 설정합니다. |
| [SetWrapMode](../../aspose.drawing.imaging/imageattributes/setwrapmode/#setwrapmode)(WrapMode) | 텍스처를 도형 전체 또는 도형 경계에 타일링하는 방식을 결정하는 랩 모드를 설정합니다. 텍스처가 도형보다 작을 경우, 텍스처가 도형을 채우도록 타일링됩니다. |
| [SetWrapMode](../../aspose.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_1)(WrapMode, Color) | 텍스처를 도형 전체 또는 도형 경계에 타일링하는 방식을 결정하는 랩 모드와 색상을 설정합니다. 텍스처가 도형보다 작을 경우, 텍스처가 도형을 채우도록 타일링됩니다. |
| [SetWrapMode](../../aspose.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_2)(WrapMode, Color, bool) | 텍스처를 도형 전체 또는 도형 경계에 타일링하는 방식을 결정하는 랩 모드와 색상을 설정합니다. 텍스처가 도형보다 작을 경우, 텍스처가 도형을 채우도록 타일링됩니다. |

### See Also

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


