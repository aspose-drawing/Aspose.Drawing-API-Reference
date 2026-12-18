---
title: "FontFamily 클래스"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.FontFamily 클래스. 유사한 기본 디자인과 스타일의 일부 변형을 가진 글꼴군을 정의합니다. 이 클래스는 상속할 수 없습니다."
type: docs
weight: 480
url: /ko/net/aspose.drawing/fontfamily/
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
| static [GenericMonospace](../../aspose.drawing/fontfamily/genericmonospace/) { get; } | 일반적인 고정폭 FontFamily를 가져옵니다. |
| static [GenericSansSerif](../../aspose.drawing/fontfamily/genericsansserif/) { get; } | 일반적인 산세리프 FontFamily 객체를 가져옵니다. |
| static [GenericSerif](../../aspose.drawing/fontfamily/genericserif/) { get; } | 일반적인 세리프 FontFamily를 가져옵니다. |
| [Name](../../aspose.drawing/fontfamily/name/) { get; } | 이 FontFamily의 이름을 가져옵니다. |
| static [Families](../../aspose.drawing/fontfamily/families/) { get; } | 현재 그래픽 컨텍스트와 연결된 모든 FontFamily 객체를 포함하는 배열을 가져옵니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| [Dispose](../../aspose.drawing/fontfamily/dispose/)() | 이 FontFamily가 사용한 모든 리소스를 해제합니다. |
| override [Equals](../../aspose.drawing/fontfamily/equals/)(object) | 지정된 객체가 FontFamily이며 이 FontFamily와 동일한지 여부를 나타냅니다. |
| [GetCellAscent](../../aspose.drawing/fontfamily/getcellascent/)(FontStyle) | 지정된 스타일의 FontFamily에 대한 셀 상승값을 디자인 단위로 반환합니다. |
| [GetCellDescent](../../aspose.drawing/fontfamily/getcelldescent/)(FontStyle) | 지정된 스타일의 FontFamily에 대한 셀 하강값을 디자인 단위로 반환합니다. |
| [GetEmHeight](../../aspose.drawing/fontfamily/getemheight/)(FontStyle) | 지정된 스타일에 대한 EM 사각형의 높이를 글꼴 디자인 단위로 가져옵니다. |
| override [GetHashCode](../../aspose.drawing/fontfamily/gethashcode/)() | 이 FontFamily의 해시 코드를 가져옵니다. |
| [GetLineSpacing](../../aspose.drawing/fontfamily/getlinespacing/)(FontStyle) | 지정된 스타일의 FontFamily에 대한 줄 간격을 디자인 단위로 반환합니다. 줄 간격은 연속된 두 텍스트 줄의 기준선 사이의 수직 거리입니다. |
| [GetName](../../aspose.drawing/fontfamily/getname/)(int) | 지정된 언어로 이 FontFamily의 이름을 반환합니다. |
| [IsStyleAvailable](../../aspose.drawing/fontfamily/isstyleavailable/)(FontStyle) | 지정된 FontStyle 열거형이 사용 가능한지 여부를 나타냅니다. |

### See Also

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


