---
title: "System.Drawing.Imaging"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Imaging 네임스페이스는 고급 GDI 이미지 기능을 제공합니다. 기본 그래픽 기능은 Drawing 네임스페이스에서 제공됩니다."
type: docs
weight: 40
url: /ko/net/system.drawing.imaging/
---
Imaging 네임스페이스는 고급 GDI+ 이미지 기능을 제공합니다. 기본 그래픽 기능은 Drawing 네임스페이스에서 제공됩니다.

## 클래스

| 클래스 | 설명 |
| --- | --- |
| [BitmapData](./bitmapdata/) | 비트맵 이미지의 속성을 지정합니다. BitmapData 클래스는 Bitmap 클래스의 LockBits 및 UnlockBits 메서드에서 사용됩니다. 상속할 수 없습니다. |
| [ColorMap](./colormap/) | 색상 변환을 위한 맵을 정의합니다. ImageAttributes 클래스의 여러 메서드는 ColorMap 구조체 배열인 색상 재매핑 테이블을 사용하여 이미지 색상을 조정합니다. 상속할 수 없습니다. |
| [ColorMatrix](./colormatrix/) | RGBA 공간의 좌표를 포함하는 5 x 5 행렬을 정의합니다. ImageAttributes 클래스의 여러 메서드는 색상 행렬을 사용하여 이미지 색상을 조정합니다. 이 클래스는 상속할 수 없습니다. |
| [ColorPalette](./colorpalette/) | 색상 팔레트를 구성하는 색상 배열을 정의합니다. 색상은 32비트 ARGB 색상입니다. 상속할 수 없습니다. |
| [Encoder](./encoder/) | Encoder 객체는 이미지 인코더 매개변수의 카테고리를 식별하는 전역 고유 식별자(GUID)를 캡슐화합니다. |
| [EncoderParameter](./encoderparameter/) | 이미지 인코더에 값 또는 값 배열을 전달하는 데 사용됩니다. |
| [EncoderParameters](./encoderparameters/) | EncoderParameter 객체 배열을 캡슐화합니다. |
| [FrameDimension](./framedimension/) | 이미지의 프레임 차원을 가져오는 속성을 제공합니다. 상속할 수 없습니다. |
| [ImageAttributes](./imageattributes/) | 렌더링 중 비트맵 및 메타파일 색상이 어떻게 조작되는지에 대한 정보를 포함합니다. |
| [ImageCodecInfo](./imagecodecinfo/) | ImageCodecInfo 클래스는 설치된 이미지 인코더 및 디코더(코덱이라고 함)에 대한 모든 관련 정보를 검색하기 위한 필요한 저장 멤버와 메서드를 제공합니다. 상속할 수 없습니다. |
| [ImageFormat](./imageformat/) | 이미지의 파일 형식을 지정합니다. 상속할 수 없습니다. |
| [Metafile](./metafile/) | 그래픽 메타파일을 정의합니다. 메타파일은 기록(구성) 및 재생(표시)될 수 있는 그래픽 작업 순서를 설명하는 레코드를 포함합니다. 이 클래스는 상속할 수 없습니다. |
| [MetafileHeader](./metafileheader/) | 연관된 Metafile의 속성을 포함합니다. 상속할 수 없습니다. |
| [MetaHeader](./metaheader/) | Windows 형식(WMF) 메타파일에 대한 정보를 포함합니다. |
| [PlayRecordCallback](./playrecordcallback/) | 이 대리자는 사용되지 않습니다. 메타파일 레코드를 열거하는 예제는 [`EnumerateMetafile`](../system.drawing/graphics/enumeratemetafile/)를 참조하십시오. |
| [PropertyItem](./propertyitem/) | 이미지 파일에 포함될 메타데이터 속성을 캡슐화합니다. 상속할 수 없습니다. |
| [WmfPlaceableFileHeader](./wmfplaceablefileheader/) | 배치 가능한 메타파일을 정의합니다. 상속할 수 없습니다. |
## 열거형

| 열거형 | 설명 |
| --- | --- |
| [ColorAdjustType](./coloradjusttype/) | 어떤 GDI+ 객체가 색상 조정 정보를 사용하는지 지정합니다. |
| [ColorChannelFlag](./colorchannelflag/) | CMYK(시안, 마젠타, 옐로, 블랙) 색상 공간의 개별 채널을 지정합니다. 이 열거형은 [`SetOutputChannel`](../system.drawing.imaging/imageattributes/setoutputchannel/) 메서드에서 사용됩니다. |
| [ColorMatrixFlag](./colormatrixflag/) | ImageAttributes의 색상 및 그레이스케일 조정 설정에 의해 영향을 받는 이미지 및 색상의 유형을 지정합니다. |
| [EmfPlusRecordType](./emfplusrecordtype/) | 메타파일과 함께 사용하여 그래픽 명령을 읽고 쓸 수 있는 메서드를 지정합니다. |
| [EmfType](./emftype/) | Enhanced Metafile (EMF) 파일에 배치되는 레코드의 특성을 지정합니다. 이 열거형은 Metafile 클래스의 여러 생성자에서 사용됩니다. |
| [EncoderValue](./encodervalue/) | JPEG 또는 TIFF 이미지 인코더에 전달되는 매개변수 값을 지정하는 데 사용됩니다. EncoderParameters) 또는 EncoderParameters) 메서드를 사용할 때. |
| [ImageFlags](./imageflags/) | `[`Image`](../system.drawing/image/)` 객체에 포함된 픽셀 데이터의 속성을 지정합니다. Flags 속성은 이 열거형의 멤버를 반환합니다. 이 열거형은 멤버 값들을 비트 단위로 결합할 수 있게 하는 FlagsAttribute 특성을 가지고 있습니다. |
| [ImageLockMode](./imagelockmode/) | `[`LockBits`](../system.drawing/bitmap/lockbits/)` 메서드의 flags 매개변수에 전달되는 플래그를 지정합니다. `[`LockBits`](../system.drawing/bitmap/lockbits/)` 메서드는 이미지의 일부를 잠궈 픽셀 데이터를 읽거나 쓸 수 있게 합니다. |
| [MetafileFrameUnit](./metafileframeunit/) | 메타파일의 크기와 위치를 지정하는 데 사용되는 사각형의 측정 단위를 지정합니다. 이는 Metafile 객체를 생성할 때 지정됩니다. |
| [MetafileType](./metafiletype/) | 메타파일의 유형을 지정합니다. |
| [PixelFormat](./pixelformat/) | 이미지의 각 픽셀에 대한 색상 데이터 형식을 지정합니다. |


