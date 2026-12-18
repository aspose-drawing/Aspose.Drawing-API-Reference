---
title: "클래스 Bitmap"
second_title: "Aspose.Drawing for .NET API 참조"
description: "System.Drawing.Bitmap 클래스. 그래픽 이미지의 픽셀 데이터와 해당 속성으로 구성된 비트맵을 캡슐화합니다. Bitmap은 픽셀 데이터로 정의된 이미지를 작업하는 데 사용되는 객체입니다."
type: docs
weight: 40
url: /ko/net/system.drawing/bitmap/
---
## Bitmap class

비트맵을 캡슐화하며, 이는 그래픽 이미지의 픽셀 데이터와 해당 속성으로 구성됩니다. `Bitmap`은 픽셀 데이터로 정의된 이미지를 작업하는 데 사용되는 객체입니다.

```csharp
public class Bitmap : Image
```

## Constructors

| Name | 설명 |
| --- | --- |
| [Bitmap](bitmap/#constructor_3)(Image) | 지정된 기존 이미지에서 `Bitmap` 클래스의 새 인스턴스를 초기화합니다. |
| [Bitmap](bitmap/#constructor_6)(Stream) | 지정된 데이터 스트림에서 `Bitmap` 클래스의 새 인스턴스를 초기화합니다. |
| [Bitmap](bitmap/#constructor_8)(string) | 지정된 파일에서 `Bitmap` 클래스의 새 인스턴스를 초기화합니다. |
| [Bitmap](bitmap/#constructor_5)(Image, Size) | 지정된 기존 이미지에서 지정된 크기로 스케일링하여 `Bitmap` 클래스의 새 인스턴스를 초기화합니다. |
| [Bitmap](bitmap/#constructor)(int, int) | 지정된 크기로 `Bitmap` 클래스의 새 인스턴스를 초기화합니다. |
| [Bitmap](bitmap/#constructor_7)(Stream, bool) | 지정된 데이터 스트림에서 `Bitmap` 클래스의 새 인스턴스를 초기화합니다. |
| [Bitmap](bitmap/#constructor_9)(string, bool) | 지정된 파일에서 `Bitmap` 클래스의 새 인스턴스를 초기화합니다. |
| [Bitmap](bitmap/#constructor_4)(Image, int, int) | 지정된 기존 이미지에서 지정된 크기로 스케일링하여 `Bitmap` 클래스의 새 인스턴스를 초기화합니다. |
| [Bitmap](bitmap/#constructor_2)(int, int, PixelFormat) | 지정된 크기와 형식으로 `Bitmap` 클래스의 새 인스턴스를 초기화합니다. |
| [Bitmap](bitmap/#constructor_1)(int, int, int, PixelFormat, int[]) | 지정된 크기와 픽셀 데이터로 `Bitmap` 클래스의 새 인스턴스를 초기화합니다. |

## Properties

| Name | 설명 |
| --- | --- |
| [Flags](../../system.drawing/image/flags/) { get; } | 이 Image에 대한 [`ImageFlags`](../../system.drawing.imaging/imageflags/)의 비트별 조합을 나타내는 정수를 가져옵니다. |
| override [FrameDimensionsList](../../system.drawing/bitmap/framedimensionslist/) { get; } | 이 Image 내 프레임의 차원을 나타내는 GUID 배열을 가져옵니다. |
| override [Height](../../system.drawing/bitmap/height/) { get; } | 이 Bitmap의 높이(픽셀)를 가져옵니다. |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | 이 Image의 수평 해상도(인치당 픽셀)를 가져옵니다. |
| override [Palette](../../system.drawing/bitmap/palette/) { get; set; } | 이 Image에 사용되는 색상 팔레트를 가져오거나 설정합니다. |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | 이 이미지의 너비와 높이를 가져옵니다. |
| override [PixelFormat](../../system.drawing/bitmap/pixelformat/) { get; } | 이 Image의 픽셀 형식을 가져옵니다. |
| override [PropertyIdList](../../system.drawing/bitmap/propertyidlist/) { get; } | 이 Image에 저장된 속성 항목의 ID를 가져옵니다. |
| override [PropertyItems](../../system.drawing/bitmap/propertyitems/) { get; } | 이 Image에 저장된 모든 속성 항목(메타데이터 조각)을 가져옵니다. |
| override [RawFormat](../../system.drawing/bitmap/rawformat/) { get; } | 이 Image의 파일 형식을 가져옵니다. |
| [Size](../../system.drawing/image/size/) { get; } | 이 이미지의 너비와 높이(픽셀)를 가져옵니다. |
| [Tag](../../system.drawing/image/tag/) { get; set; } | 이미지에 대한 추가 데이터를 제공하는 객체를 가져오거나 설정합니다. |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | 이 Image의 수직 해상도(인치당 픽셀)를 가져옵니다. |
| override [Width](../../system.drawing/bitmap/width/) { get; } | 이 Bitmap의 너비(픽셀)를 가져옵니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| [Clone](../../system.drawing/image/clone/)() | 이 Image의 정확한 복사본을 생성합니다. |
| [Clone](../../system.drawing/bitmap/clone/#clone)(Rectangle, PixelFormat) | Rectangle 구조체로 정의되고 지정된 PixelFormat 열거형을 가진 이 Bitmap의 섹션 복사본을 생성합니다. |
| [Clone](../../system.drawing/bitmap/clone/#clone_1)(RectangleF, PixelFormat) | 지정된 PixelFormat 열거형으로 정의된 이 Bitmap 섹션의 복사본을 생성합니다. |
| virtual [Dispose](../../system.drawing/image/dispose/)() | 이 Image가 사용한 모든 리소스를 해제합니다. |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | 지정된 단위로 이미지의 경계를 가져옵니다. |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | 지정된 차원의 프레임 수를 반환합니다. |
| [GetPixel](../../system.drawing/bitmap/getpixel/)(int, int) | 이 Bitmap에서 지정된 픽셀의 색상을 가져옵니다. |
| override [GetPropertyItem](../../system.drawing/bitmap/getpropertyitem/)(int) | 이 Image에서 지정된 속성 항목을 가져옵니다. |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | 이 Image에 대한 썸네일을 반환합니다. |
| [LockBits](../../system.drawing/bitmap/lockbits/)(Rectangle, ImageLockMode, PixelFormat) | Bitmap을 시스템 메모리에 잠급니다. |
| [MakeTransparent](../../system.drawing/bitmap/maketransparent/#maketransparent)() | 이 Bitmap에 대해 지정된 색을 투명하게 만듭니다. |
| [MakeTransparent](../../system.drawing/bitmap/maketransparent/#maketransparent_1)(Color) | 이 Bitmap에 대해 지정된 색을 투명하게 만듭니다. |
| [ReadArgb32Pixels](../../system.drawing/bitmap/readargb32pixels/)(int[]) | ARGB32 형식의 비트맵 픽셀을 주어진 배열로 읽어들입니다. |
| override [RemovePropertyItem](../../system.drawing/bitmap/removepropertyitem/)(int) | 이 Image에서 지정된 속성 항목을 제거합니다. |
| override [RotateFlip](../../system.drawing/bitmap/rotateflip/)(RotateFlipType) | 이 메서드는 Image를 회전하거나 뒤집거나 회전 및 뒤집기를 수행합니다. |
| [Save](../../system.drawing/image/save/)(string) | 이 Image를 지정된 파일이나 스트림에 저장합니다. |
| [Save](../../system.drawing/image/save/)(Stream, ImageFormat) | 이 이미지를 지정된 형식으로 지정된 스트림에 저장합니다. |
| [Save](../../system.drawing/image/save/)(string, ImageFormat) | 이 Image를 지정된 형식으로 지정된 파일에 저장합니다. |
| [Save](../../system.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | 이 이미지를 지정된 인코더와 이미지 인코더 매개변수를 사용하여 지정된 스트림에 저장합니다. |
| [Save](../../system.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | 이 Image를 지정된 인코더와 이미지 인코더 매개변수를 사용하여 지정된 파일에 저장합니다. |
| [SaveAdd](../../system.drawing/image/saveadd/)(EncoderParameters) | 이전 호출에서 Image.Save(...) 메서드 중 하나를 사용해 지정한 파일이나 스트림에 프레임을 추가합니다. 이 메서드를 사용하여 다중 프레임 이미지에서 선택한 프레임을 다른 다중 프레임 이미지에 저장합니다. |
| [SaveAdd](../../system.drawing/image/saveadd/)(Image, EncoderParameters) | 이전 호출에서 Image.Save(...) 메서드 중 하나를 사용해 지정한 파일이나 스트림에 프레임을 추가합니다. |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | 차원과 인덱스로 지정된 프레임을 선택합니다. |
| [SetPixel](../../system.drawing/bitmap/setpixel/)(int, int, Color) | 이 Bitmap에서 지정된 픽셀의 색을 설정합니다. |
| override [SetPropertyItem](../../system.drawing/bitmap/setpropertyitem/)(PropertyItem) | 이 Image에 속성 항목(메타데이터 조각)을 저장합니다. |
| [SetResolution](../../system.drawing/bitmap/setresolution/)(float, float) | 이 Bitmap의 해상도를 설정합니다. |
| [UnlockBits](../../system.drawing/bitmap/unlockbits/)(BitmapData) | 시스템 메모리에서 이 Bitmap의 잠금을 해제합니다. |
| [WriteArgb32Pixels](../../system.drawing/bitmap/writeargb32pixels/)(int[]) | 비트맵에 픽셀을 씁니다. |

### See Also

* class [Image](../image/)
* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


