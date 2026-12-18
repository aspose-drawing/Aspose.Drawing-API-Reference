---
title: "클래스 Icon"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.Icon 클래스. 객체를 나타내는 데 사용되는 작은 비트맵 이미지인 Windows 아이콘을 나타냅니다. 아이콘은 투명 비트맵으로 생각할 수 있지만 크기는 시스템에 의해 결정됩니다"
type: docs
weight: 540
url: /ko/net/aspose.drawing/icon/
---
## Icon class

Windows 아이콘을 나타내며, 이는 객체를 나타내는 데 사용되는 작은 비트맵 이미지입니다. 아이콘은 투명 비트맵으로 생각할 수 있지만, 크기는 시스템에 의해 결정됩니다.

```csharp
public sealed class Icon : ICloneable, IDisposable, ISerializable
```

## Constructors

| Name | 설명 |
| --- | --- |
| [Icon](icon/#constructor_2)(Stream) | 지정된 데이터 스트림에서 `Icon` 클래스의 새 인스턴스를 초기화합니다. |
| [Icon](icon/#constructor_5)(string) | 지정된 파일 이름에서 `Icon` 클래스의 새 인스턴스를 초기화합니다. |
| [Icon](icon/#constructor)(Icon, Size) | `Icon` 클래스의 새 인스턴스를 초기화하고 요청된 크기에 맞는 아이콘 버전을 찾으려고 시도합니다. |
| [Icon](icon/#constructor_3)(Stream, Size) | 지정된 스트림에서 지정된 크기의 `Icon` 클래스 새 인스턴스를 초기화합니다. |
| [Icon](icon/#constructor_6)(string, Size) | 지정된 파일에서 지정된 크기의 `Icon` 클래스 새 인스턴스를 초기화합니다. |
| [Icon](icon/#constructor_8)(Type, string) | 지정된 어셈블리의 리소스에서 `Icon` 클래스의 새 인스턴스를 초기화합니다. |
| [Icon](icon/#constructor_1)(Icon, int, int) | `Icon` 클래스의 새 인스턴스를 초기화하고 요청된 크기에 맞는 아이콘 버전을 찾으려고 시도합니다.. |
| [Icon](icon/#constructor_4)(Stream, int, int) | 지정된 데이터 스트림에서 지정된 너비와 높이로 `Icon` 클래스의 새 인스턴스를 초기화합니다. |
| [Icon](icon/#constructor_7)(string, int, int) | 지정된 파일에서 지정된 너비와 높이로 `Icon` 클래스의 새 인스턴스를 초기화합니다. |

## Properties

| Name | 설명 |
| --- | --- |
| [Handle](../../aspose.drawing/icon/handle/) { get; } | 이 Icon의 핸들을 가져옵니다. 이는 핸들의 복사본이 아니므로 해제하지 마십시오. |
| [Height](../../aspose.drawing/icon/height/) { get; } | 이 Icon의 높이를 가져옵니다. |
| [Size](../../aspose.drawing/icon/size/) { get; } | 이 Icon의 크기를 가져옵니다. |
| [Width](../../aspose.drawing/icon/width/) { get; } | 이 Icon의 너비를 가져옵니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| static [ExtractAssociatedIcon](../../aspose.drawing/icon/extractassociatedicon/)(string) | 지정된 파일에 포함된 이미지의 아이콘 표현을 반환합니다. |
| static [FromHandle](../../aspose.drawing/icon/fromhandle/)(IntPtr) | 지정된 Windows 아이콘 핸들(HICON)에서 GDI+ Icon을 생성합니다. |
| [Clone](../../aspose.drawing/icon/clone/)() | Icon을 복제하여 중복 이미지를 생성합니다. |
| [Dispose](../../aspose.drawing/icon/dispose/)() | 비관리 리소스를 해제, 릴리스 또는 재설정과 관련된 애플리케이션 정의 작업을 수행합니다. |
| [Save](../../aspose.drawing/icon/save/)(Stream) | 이 Icon을 지정된 출력 스트림에 저장합니다. |
| [ToBitmap](../../aspose.drawing/icon/tobitmap/)() | 이 Icon을 GDI+ Bitmap으로 변환합니다. |
| override [ToString](../../aspose.drawing/icon/tostring/)() | Icon을 설명하는 사람이 읽을 수 있는 문자열을 가져옵니다. |

### See Also

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


