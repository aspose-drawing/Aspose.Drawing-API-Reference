---
title: "클래스 Image"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.Image 클래스. Bitmap 및 Metafile 파생 클래스에 기능을 제공하는 추상 기본 클래스입니다."
type: docs
weight: 550
url: /ko/net/aspose.drawing/image/
---
## Image class

Bitmap 및 Metafile 파생 클래스에 기능을 제공하는 추상 기본 클래스입니다.

```csharp
public abstract class Image : IDisposable
```

## Constructors

| Name | 설명 |
| --- | --- |
| [Image](image/)() | 새 `Image` 클래스 인스턴스를 초기화합니다. |

## Properties

| Name | 설명 |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | 이 Image에 대한 비트 연산 조합을 나타내는 정수를 가져옵니다 [`ImageFlags`](../../aspose.drawing.imaging/imageflags/). |
| abstract [FrameDimensionsList](../../aspose.drawing/image/framedimensionslist/) { get; } | 이 Image 내 프레임의 차원을 나타내는 GUID 배열을 가져옵니다. |
| abstract [Height](../../aspose.drawing/image/height/) { get; } | 이 Image의 높이(픽셀)를 가져옵니다. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | 이 Image의 수평 해상도(인치당 픽셀)를 가져옵니다. |
| abstract [Palette](../../aspose.drawing/image/palette/) { get; set; } | 이 Image에 사용되는 색상 팔레트를 가져오거나 설정합니다. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | 이 이미지의 너비와 높이를 가져옵니다. |
| abstract [PixelFormat](../../aspose.drawing/image/pixelformat/) { get; } | 이 Image의 픽셀 형식을 가져옵니다. |
| abstract [PropertyIdList](../../aspose.drawing/image/propertyidlist/) { get; } | 이 Image에 저장된 속성 항목의 ID를 가져옵니다. |
| abstract [PropertyItems](../../aspose.drawing/image/propertyitems/) { get; } | 이 Image에 저장된 모든 속성 항목(메타데이터 조각)을 가져옵니다. |
| abstract [RawFormat](../../aspose.drawing/image/rawformat/) { get; } | 이 Image의 파일 형식을 가져옵니다. |
| [Size](../../aspose.drawing/image/size/) { get; } | 이 이미지의 너비와 높이(픽셀)를 가져옵니다. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | 이미지에 대한 추가 데이터를 제공하는 객체를 가져오거나 설정합니다. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | 이 Image의 수직 해상도(인치당 픽셀)를 가져옵니다. |
| abstract [Width](../../aspose.drawing/image/width/) { get; } | 이 Image의 너비(픽셀)를 가져옵니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| static [FromFile](../../aspose.drawing/image/fromfile/)(string) | 지정된 파일에서 Image를 생성합니다. |
| static [FromStream](../../aspose.drawing/image/fromstream/#fromstream)(Stream) | 지정된 데이터 스트림에서 Image를 생성합니다. |
| static [FromStream](../../aspose.drawing/image/fromstream/#fromstream_1)(Stream, bool) | 지정된 데이터 스트림에서 Image를 생성하며, 필요에 따라 해당 스트림에 포함된 색상 관리 정보를 사용할 수 있습니다. |
| [Clone](../../aspose.drawing/image/clone/)() | 이 Image의 정확한 복사본을 생성합니다. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | 이 Image가 사용한 모든 리소스를 해제합니다. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | 지정된 단위로 이미지의 경계를 가져옵니다. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | 지정된 차원의 프레임 수를 반환합니다. |
| abstract [GetPropertyItem](../../aspose.drawing/image/getpropertyitem/)(int) | 이 Image에서 지정된 속성 항목을 가져옵니다. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | 이 Image에 대한 썸네일을 반환합니다. |
| abstract [RemovePropertyItem](../../aspose.drawing/image/removepropertyitem/)(int) | 이 Image에서 지정된 속성 항목을 제거합니다. |
| abstract [RotateFlip](../../aspose.drawing/image/rotateflip/)(RotateFlipType) | 이 메서드는 Image를 회전하거나 뒤집거나 회전 및 뒤집기를 수행합니다. |
| [Save](../../aspose.drawing/image/save/#save_2)(string) | 이 Image를 지정된 파일이나 스트림에 저장합니다. |
| [Save](../../aspose.drawing/image/save/#save_1)(Stream, ImageFormat) | 이 이미지를 지정된 형식으로 지정된 스트림에 저장합니다. |
| [Save](../../aspose.drawing/image/save/#save_4)(string, ImageFormat) | 이 Image를 지정된 형식으로 지정된 파일에 저장합니다. |
| [Save](../../aspose.drawing/image/save/#save)(Stream, ImageCodecInfo, EncoderParameters) | 이 이미지를 지정된 인코더와 이미지 인코더 매개변수를 사용하여 지정된 스트림에 저장합니다. |
| [Save](../../aspose.drawing/image/save/#save_3)(string, ImageCodecInfo, EncoderParameters) | 이 Image를 지정된 인코더와 이미지 인코더 매개변수를 사용하여 지정된 파일에 저장합니다. |
| [SaveAdd](../../aspose.drawing/image/saveadd/#saveadd_1)(EncoderParameters) | 이전 호출에서 Image.Save(...) 메서드 중 하나를 사용해 지정한 파일이나 스트림에 프레임을 추가합니다. 이 메서드를 사용하여 다중 프레임 이미지에서 선택한 프레임을 다른 다중 프레임 이미지에 저장합니다. |
| [SaveAdd](../../aspose.drawing/image/saveadd/#saveadd)(Image, EncoderParameters) | 이전 호출에서 Image.Save(...) 메서드 중 하나를 사용해 지정한 파일이나 스트림에 프레임을 추가합니다. |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | 차원과 인덱스로 지정된 프레임을 선택합니다. |
| abstract [SetPropertyItem](../../aspose.drawing/image/setpropertyitem/)(PropertyItem) | 이 Image에 속성 항목(메타데이터 조각)을 저장합니다. |
| static [FromHbitmap](../../aspose.drawing/image/fromhbitmap/)(IntPtr) | GDI 비트맵 핸들에서 Bitmap을 생성합니다. |
| static [GetPixelFormatSize](../../aspose.drawing/image/getpixelformatsize/)(PixelFormat) | 지정된 픽셀 형식의 비트당 색상 깊이(비트 수)를 반환합니다. |
| static [IsAlphaPixelFormat](../../aspose.drawing/image/isalphapixelformat/)(PixelFormat) | 이 Image의 픽셀 형식에 알파 정보가 포함되어 있는지 여부를 나타내는 값을 반환합니다. |

## 기타 멤버

| Name | 설명 |
| --- | --- |
| delegate [GetThumbnailImageAbort](../../aspose.drawing/image.getthumbnailimageabort) | [`GetThumbnailImage`](./getthumbnailimage/) 메서드가 실행을 조기에 취소해야 하는 시점을 결정하기 위한 콜백 메서드를 제공합니다. |

### See Also

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


