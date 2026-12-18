---
title: "클래스 Metafile"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.Imaging.Metafile class. 그래픽 메타파일을 정의합니다. 메타파일은 기록, 구성 및 재생될 수 있는 그래픽 작업 순서를 설명하는 레코드를 포함합니다. 이 클래스는 상속할 수 없습니다"
type: docs
weight: 770
url: /ko/net/aspose.drawing.imaging/metafile/
---
## Metafile class

그래픽 메타파일을 정의합니다. 메타파일은 기록(구성) 및 재생(표시)될 수 있는 그래픽 작업 순서를 설명하는 레코드를 포함합니다. 이 클래스는 상속할 수 없습니다.

```csharp
public sealed class Metafile : Image
```

## Constructors

| Name | 설명 |
| --- | --- |
| [Metafile](metafile/#constructor_2)(Stream) | 지정된 데이터 스트림에서 `Metafile` 클래스의 새 인스턴스를 초기화합니다. |
| [Metafile](metafile/#constructor_6)(string) | 지정된 파일 이름에서 `Metafile` 클래스의 새 인스턴스를 초기화합니다. |
| [Metafile](metafile/#constructor_1)(IntPtr, bool) | 지정된 핸들에서 `Metafile` 클래스의 새 인스턴스를 초기화합니다. |
| [Metafile](metafile/#constructor)(IntPtr, EmfType) | 지정된 디바이스 컨텍스트 핸들과 메타파일 형식을 지정하는 EmfType 열거형을 사용하여 `Metafile` 클래스의 새 인스턴스를 초기화합니다. |
| [Metafile](metafile/#constructor_3)(Stream, IntPtr) | 지정된 데이터 스트림과 디바이스 컨텍스트에 대한 Windows 핸들을 사용하여 `Metafile` 클래스의 새 인스턴스를 초기화합니다. /&gt;. |
| [Metafile](metafile/#constructor_7)(string, IntPtr) | 지정된 파일 이름에서 `Metafile` 클래스의 새 인스턴스를 초기화합니다. |
| [Metafile](metafile/#constructor_4)(Stream, IntPtr, EmfType) | 지정된 데이터 스트림, 디바이스 컨텍스트에 대한 Windows 핸들, 그리고 메타파일 형식을 지정하는 EmfType 열거형을 사용하여 `Metafile` 클래스의 새 인스턴스를 초기화합니다. |
| [Metafile](metafile/#constructor_5)(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) | 지정된 데이터 스트림, 디바이스 컨텍스트에 대한 Windows 핸들, 그리고 메타파일 형식을 지정하는 EmfType 열거형을 사용하여 `Metafile` 클래스의 새 인스턴스를 초기화합니다. |

## Properties

| Name | 설명 |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | 이 Image에 대한 비트 연산 조합을 나타내는 정수를 [`ImageFlags`](../imageflags/)에서 가져옵니다. |
| override [FrameDimensionsList](../../aspose.drawing.imaging/metafile/framedimensionslist/) { get; } | 이 Image 내 프레임의 차원을 나타내는 GUID 배열을 가져옵니다. |
| override [Height](../../aspose.drawing.imaging/metafile/height/) { get; } | 이 Metafile의 높이(픽셀)를 가져옵니다. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | 이 Image의 수평 해상도(인치당 픽셀)를 가져옵니다. |
| override [Palette](../../aspose.drawing.imaging/metafile/palette/) { get; set; } | 이 Image에 사용되는 색상 팔레트를 가져오거나 설정합니다. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | 이 이미지의 너비와 높이를 가져옵니다. |
| override [PixelFormat](../../aspose.drawing.imaging/metafile/pixelformat/) { get; } | 이 Image의 픽셀 형식을 가져옵니다. |
| override [PropertyIdList](../../aspose.drawing.imaging/metafile/propertyidlist/) { get; } | 이 Image에 저장된 속성 항목의 ID를 가져옵니다. |
| override [PropertyItems](../../aspose.drawing.imaging/metafile/propertyitems/) { get; } | 이 Image에 저장된 모든 속성 항목(메타데이터 조각)을 가져옵니다. |
| override [RawFormat](../../aspose.drawing.imaging/metafile/rawformat/) { get; } | 이 Image의 파일 형식을 가져옵니다. |
| [Size](../../aspose.drawing/image/size/) { get; } | 이 이미지의 너비와 높이(픽셀)를 가져옵니다. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | 이미지에 대한 추가 데이터를 제공하는 객체를 가져오거나 설정합니다. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | 이 Image의 수직 해상도(인치당 픽셀)를 가져옵니다. |
| override [Width](../../aspose.drawing.imaging/metafile/width/) { get; } | 이 Metafile의 너비(픽셀)를 가져옵니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | 이 Image의 정확한 복사본을 생성합니다. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | 이 Image가 사용한 모든 리소스를 해제합니다. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | 지정된 단위로 이미지의 경계를 가져옵니다. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | 지정된 차원의 프레임 수를 반환합니다. |
| [GetHenhmetafile](../../aspose.drawing.imaging/metafile/gethenhmetafile/)() | 향상된 Metafile에 대한 Windows 핸들을 반환합니다. |
| [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/)() | 이 Metafile과 연결된 MetafileHeader를 반환합니다. |
| override [GetPropertyItem](../../aspose.drawing.imaging/metafile/getpropertyitem/)(int) | 이 Image에서 지정된 속성 항목을 가져옵니다. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | 이 Image에 대한 썸네일을 반환합니다. |
| [PlayRecord](../../aspose.drawing.imaging/metafile/playrecord/)(EmfPlusRecordType, int, int, byte[]) | 개별 메타파일 레코드를 재생합니다. |
| override [RemovePropertyItem](../../aspose.drawing.imaging/metafile/removepropertyitem/)(int) | 이 Image에서 지정된 속성 항목을 제거합니다. |
| override [RotateFlip](../../aspose.drawing.imaging/metafile/rotateflip/)(RotateFlipType) | 이 메서드는 Image를 회전하거나 뒤집거나 회전 및 뒤집기를 수행합니다. |
| [Save](../../aspose.drawing/image/save/)(string) | 이 Image를 지정된 파일이나 스트림에 저장합니다. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | 이 이미지를 지정된 형식으로 지정된 스트림에 저장합니다. |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | 이 Image를 지정된 형식으로 지정된 파일에 저장합니다. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | 이 이미지를 지정된 인코더와 이미지 인코더 매개변수를 사용하여 지정된 스트림에 저장합니다. |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | 이 Image를 지정된 인코더와 이미지 인코더 매개변수를 사용하여 지정된 파일에 저장합니다. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | 이전 호출에서 Image.Save(...) 메서드 중 하나를 사용해 지정한 파일이나 스트림에 프레임을 추가합니다. 이 메서드를 사용하여 다중 프레임 이미지에서 선택한 프레임을 다른 다중 프레임 이미지에 저장합니다. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | 이전 호출에서 Image.Save(...) 메서드 중 하나를 사용해 지정한 파일이나 스트림에 프레임을 추가합니다. |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | 차원과 인덱스로 지정된 프레임을 선택합니다. |
| override [SetPropertyItem](../../aspose.drawing.imaging/metafile/setpropertyitem/)(PropertyItem) | 이 Image에 속성 항목(메타데이터 조각)을 저장합니다. |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader)(Stream) | 지정된 Metafile과 연결된 MetafileHeader를 반환합니다. |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader_1)(string) | 지정된 Metafile과 연결된 MetafileHeader를 반환합니다. |

### See Also

* class [Image](../../aspose.drawing/image/)
* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


