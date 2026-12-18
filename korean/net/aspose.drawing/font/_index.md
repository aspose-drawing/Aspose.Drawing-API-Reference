---
title: "Font 클래스"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.Font 클래스. 글꼴 종류, 크기 및 스타일 속성을 포함한 텍스트의 특정 형식을 정의합니다. 이 클래스는 상속할 수 없습니다"
type: docs
weight: 470
url: /ko/net/aspose.drawing/font/
---
## Font class

글꼴, 크기 및 스타일 속성을 포함한 텍스트의 특정 형식을 정의합니다. 이 클래스는 상속할 수 없습니다.

```csharp
public sealed class Font : IDisposable
```

## Constructors

| Name | 설명 |
| --- | --- |
| [Font](font/#constructor)(Font, FontStyle) | `Font` 클래스의 새 인스턴스를 초기화하고 지정된 기존 Font 및 FontStyle 열거형을 사용합니다.. |
| [Font](font/#constructor_1)(FontFamily, float) | `Font` 클래스의 새 인스턴스를 초기화합니다. |
| [Font](font/#constructor_7)(string, float) | 지정된 크기를 사용하여 `Font` 클래스의 새 인스턴스를 초기화합니다. |
| [Font](font/#constructor_2)(FontFamily, float, FontStyle) | 지정된 크기와 스타일을 사용하여 `Font` 클래스의 새 인스턴스를 초기화합니다.. |
| [Font](font/#constructor_6)(FontFamily, float, GraphicsUnit) | 지정된 크기와 단위를 사용하여 `Font` 클래스의 새 인스턴스를 초기화합니다. 스타일을 Regular로 설정합니다. |
| [Font](font/#constructor_8)(string, float, FontStyle) | 지정된 크기와 스타일을 사용하여 `Font` 클래스의 새 인스턴스를 초기화합니다. |
| [Font](font/#constructor_12)(string, float, GraphicsUnit) | 지정된 크기와 단위를 사용하여 `Font` 클래스의 새 인스턴스를 초기화합니다. 스타일이 Regular로 설정됩니다. |
| [Font](font/#constructor_3)(FontFamily, float, FontStyle, GraphicsUnit) | 지정된 크기, 스타일 및 단위를 사용하여 `Font` 클래스의 새 인스턴스를 초기화합니다. |
| [Font](font/#constructor_9)(string, float, FontStyle, GraphicsUnit) | 지정된 크기, 스타일 및 단위를 사용하여 `Font` 클래스의 새 인스턴스를 초기화합니다. |
| [Font](font/#constructor_4)(FontFamily, float, FontStyle, GraphicsUnit, byte) | 지정된 크기, 스타일, 단위 및 문자 집합을 사용하여 `Font` 클래스의 새 인스턴스를 초기화합니다.. |
| [Font](font/#constructor_10)(string, float, FontStyle, GraphicsUnit, byte) | 지정된 크기, 스타일, 단위 및 문자 집합을 사용하여 `Font` 클래스의 새 인스턴스를 초기화합니다. |
| [Font](font/#constructor_5)(FontFamily, float, FontStyle, GraphicsUnit, byte, bool) | 지정된 크기, 스타일, 단위 및 문자 집합을 사용하여 `Font` 클래스의 새 인스턴스를 초기화합니다.. |
| [Font](font/#constructor_11)(string, float, FontStyle, GraphicsUnit, byte, bool) | 지정된 크기, 스타일, 단위 및 문자 집합을 사용하여 `Font` 클래스의 새 인스턴스를 초기화합니다. |

## Properties

| Name | 설명 |
| --- | --- |
| [Bold](../../aspose.drawing/font/bold/) { get; } | 이 Font가 굵게 표시되는지 여부를 나타내는 값을 가져옵니다. |
| [FontFamily](../../aspose.drawing/font/fontfamily/) { get; } | 이 Font와 연결된 FontFamily를 가져옵니다. |
| [GdiCharSet](../../aspose.drawing/font/gdicharset/) { get; } | 이 Font가 사용하는 GDI 문자 집합을 지정하는 바이트 값을 가져옵니다. |
| [GdiVerticalFont](../../aspose.drawing/font/gdiverticalfont/) { get; } | 이 Font가 GDI 수직 글꼴에서 파생되었는지 여부를 나타내는 값을 가져옵니다.. |
| [Height](../../aspose.drawing/font/height/) { get; } | 이 글꼴의 줄 간격을 가져옵니다. |
| [IsSystemFont](../../aspose.drawing/font/issystemfont/) { get; } | 글꼴이 SystemFonts의 멤버인지 여부를 나타내는 값을 가져옵니다. |
| [Italic](../../aspose.drawing/font/italic/) { get; } | 이 Font가 이탤릭인지 여부를 나타내는 값을 가져옵니다. |
| [Name](../../aspose.drawing/font/name/) { get; } | 이 Font의 얼굴 이름을 가져옵니다. |
| [OriginalFontName](../../aspose.drawing/font/originalfontname/) { get; } | 원래 지정된 글꼴 이름을 가져옵니다. |
| [Size](../../aspose.drawing/font/size/) { get; } | Unit 속성에 지정된 단위로 측정된 이 Font의 em 크기를 가져옵니다. |
| [SizeInPoints](../../aspose.drawing/font/sizeinpoints/) { get; } | 이 Font의 em 크기(포인트)를 가져옵니다. |
| [Strikeout](../../aspose.drawing/font/strikeout/) { get; } | 이 Font가 글꼴에 가로선을 지정하는지 여부를 나타내는 값을 가져옵니다. |
| [Style](../../aspose.drawing/font/style/) { get; } | 이 Font에 대한 스타일 정보를 가져옵니다. |
| [SystemFontName](../../aspose.drawing/font/systemfontname/) { get; } | IsSystemFont 속성이 true를 반환하는 경우 시스템 글꼴의 이름을 가져옵니다. |
| [Underline](../../aspose.drawing/font/underline/) { get; } | 이 Font에 밑줄이 있는지 여부를 나타내는 값을 가져옵니다. |
| [Unit](../../aspose.drawing/font/unit/) { get; } | 이 Font의 측정 단위를 가져옵니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| [Clone](../../aspose.drawing/font/clone/)() | 이 Font의 정확한 복사본을 생성합니다. |
| [Dispose](../../aspose.drawing/font/dispose/)() | 이 Font이 사용한 모든 리소스를 해제합니다. |
| override [Equals](../../aspose.drawing/font/equals/)(object) | 지정된 객체가 Font이며 이 Font과 동일한 FontFamily, GdiVerticalFont, GdiCharSet, Style, Size 및 Unit 속성 값을 가지고 있는지 여부를 나타냅니다. |
| override [GetHashCode](../../aspose.drawing/font/gethashcode/)() | 이 Font에 대한 해시 코드를 가져옵니다. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight)() | 이 글꼴의 줄 간격을 픽셀 단위로 반환합니다. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight_2)(float) | 지정된 세로 해상도를 가진 장치에 그려질 때 이 Font의 높이를 픽셀 단위로 반환합니다. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight_1)(Graphics) | 지정된 Graphics의 현재 단위로 이 글꼴의 줄 간격을 반환합니다. |
| override [ToString](../../aspose.drawing/font/tostring/)() | 이 Font의 사람이 읽을 수 있는 문자열 표현을 반환합니다. |

### See Also

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


