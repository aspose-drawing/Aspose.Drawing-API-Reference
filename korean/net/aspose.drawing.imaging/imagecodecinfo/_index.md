---
title: "클래스 ImageCodecInfo"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.Imaging.ImageCodecInfo class. ImageCodecInfo 클래스는 설치된 이미지 인코더 및 디코더(코덱이라고 함)에 대한 모든 관련 정보를 검색하기 위한 필요한 저장 멤버와 메서드를 제공합니다. 상속할 수 없습니다"
type: docs
weight: 720
url: /ko/net/aspose.drawing.imaging/imagecodecinfo/
---
## ImageCodecInfo class

ImageCodecInfo 클래스는 설치된 이미지 인코더 및 디코더(코덱이라고 함)에 대한 모든 관련 정보를 검색하기 위한 필요한 저장 멤버와 메서드를 제공합니다. 상속할 수 없습니다.

```csharp
public sealed class ImageCodecInfo
```

## Properties

| Name | 설명 |
| --- | --- |
| [Clsid](../../aspose.drawing.imaging/imagecodecinfo/clsid/) { get; set; } | 특정 코덱을 식별하는 GUID를 포함하는 Guid 구조체를 가져오거나 설정합니다. |
| [CodecName](../../aspose.drawing.imaging/imagecodecinfo/codecname/) { get; set; } | 코덱 이름을 포함하는 문자열을 가져오거나 설정합니다. |
| [FilenameExtension](../../aspose.drawing.imaging/imagecodecinfo/filenameextension/) { get; set; } | 코덱에서 사용되는 파일 이름 확장자를 포함하는 문자열을 가져오거나 설정합니다. 확장자는 세미콜론으로 구분됩니다. |
| [FormatDescription](../../aspose.drawing.imaging/imagecodecinfo/formatdescription/) { get; set; } | 코덱의 파일 형식을 설명하는 문자열을 가져오거나 설정합니다. |
| [FormatID](../../aspose.drawing.imaging/imagecodecinfo/formatid/) { get; set; } | 코덱 형식을 식별하는 GUID를 포함하는 Guid 구조체를 가져오거나 설정합니다. |
| [MimeType](../../aspose.drawing.imaging/imagecodecinfo/mimetype/) { get; set; } | 코덱의 다목적 인터넷 메일 확장(MIME) 유형을 포함하는 문자열을 가져오거나 설정합니다. |
| [SignatureMasks](../../aspose.drawing.imaging/imagecodecinfo/signaturemasks/) { get; set; } | 필터로 사용할 수 있는 2차원 바이트 배열을 가져오거나 설정합니다. |
| [SignaturePatterns](../../aspose.drawing.imaging/imagecodecinfo/signaturepatterns/) { get; set; } | 코덱의 서명을 나타내는 2차원 바이트 배열을 가져오거나 설정합니다. |
| [Version](../../aspose.drawing.imaging/imagecodecinfo/version/) { get; set; } | 코덱의 버전 번호를 가져오거나 설정합니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| static [GetImageDecoders](../../aspose.drawing.imaging/imagecodecinfo/getimagedecoders/)() | GDI+에 내장된 이미지 디코더에 대한 정보를 포함하는 ImageCodecInfo 객체 배열을 반환합니다. |
| static [GetImageEncoders](../../aspose.drawing.imaging/imagecodecinfo/getimageencoders/)() | GDI+에 내장된 이미지 인코더에 대한 정보를 포함하는 ImageCodecInfo 객체 배열을 반환합니다. |

### See Also

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


