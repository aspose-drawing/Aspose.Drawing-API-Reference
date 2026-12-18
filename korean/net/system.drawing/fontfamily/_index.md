---
title: "FontFamily 클래스"
second_title: "Aspose.Drawing for .NET API 참조"
description: "System.Drawing.FontFamily 클래스. 유사한 기본 디자인과 스타일별 약간의 변형을 가진 글꼴 패밀리 그룹을 정의합니다. 이 클래스는 상속할 수 없습니다."
type: docs
weight: 500
url: /ko/net/system.drawing/fontfamily/
---
## FontFamily class

유사한 기본 디자인과 스타일의 일부 변형을 가진 글꼴 그룹을 정의합니다. 이 클래스는 상속할 수 없습니다.

```csharp
public sealed class FontFamily : IDisposable
```

## Constructors

| Name | 설명 |
| --- | --- |
| [FontFamily](fontfamily/#constructor)(string) | 지정된 이름으로 `FontFamily` 클래스의 새 인스턴스를 초기화합니다. |
| [FontFamily](fontfamily/#constructor_1)(string, FontCollection) | `FontFamily` 클래스의 새 인스턴스를 초기화합니다. |

## Properties

| Name | 설명 |
| --- | --- |
| static [GenericMonospace](../../system.drawing/fontfamily/genericmonospace/) { get; } | 일반적인 고정폭 FontFamily를 가져옵니다. |
| static [GenericSansSerif](../../system.drawing/fontfamily/genericsansserif/) { get; } | 일반적인 산세리프 FontFamily 객체를 가져옵니다. |
| static [GenericSerif](../../system.drawing/fontfamily/genericserif/) { get; } | 일반적인 세리프 FontFamily를 가져옵니다. |
| [Name](../../system.drawing/fontfamily/name/) { get; } | 이 FontFamily의 이름을 가져옵니다. |
| static [Families](../../system.drawing/fontfamily/families/) { get; } | 현재 그래픽 컨텍스트와 연결된 모든 FontFamily 객체를 포함하는 배열을 가져옵니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| [Dispose](../../system.drawing/fontfamily/dispose/)() | 이 FontFamily가 사용한 모든 리소스를 해제합니다. |
| override [Equals](../../system.drawing/fontfamily/equals/)(object) | 지정된 객체가 FontFamily이며 이 FontFamily와 동일한지 여부를 나타냅니다. |
| [GetCellAscent](../../system.drawing/fontfamily/getcellascent/)(FontStyle) | 지정된 스타일의 FontFamily에 대한 셀 상승값을 디자인 단위로 반환합니다. |
| [GetCellDescent](../../system.drawing/fontfamily/getcelldescent/)(FontStyle) | 지정된 스타일의 FontFamily에 대한 셀 하강값을 디자인 단위로 반환합니다. |
| [GetEmHeight](../../system.drawing/fontfamily/getemheight/)(FontStyle) | 지정된 스타일에 대한 EM 사각형의 높이를 글꼴 디자인 단위로 가져옵니다. |
| override [GetHashCode](../../system.drawing/fontfamily/gethashcode/)() | 이 FontFamily의 해시 코드를 가져옵니다. |
| [GetLineSpacing](../../system.drawing/fontfamily/getlinespacing/)(FontStyle) | 지정된 스타일의 FontFamily에 대한 줄 간격을 디자인 단위로 반환합니다. 줄 간격은 연속된 두 텍스트 줄의 기준선 사이의 수직 거리입니다. |
| [GetName](../../system.drawing/fontfamily/getname/)(int) | 지정된 언어로 이 FontFamily의 이름을 반환합니다. |
| [IsStyleAvailable](../../system.drawing/fontfamily/isstyleavailable/)(FontStyle) | 지정된 FontStyle 열거형이 사용 가능한지 여부를 나타냅니다. |

### See Also

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


