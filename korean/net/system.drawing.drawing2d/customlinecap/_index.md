---
title: "클래스 CustomLineCap"
second_title: "Aspose.Drawing for .NET API 참조"
description: "System.Drawing.Drawing2D.CustomLineCap 클래스. 사용자 정의 라인 캡을 캡슐화합니다"
type: docs
weight: 200
url: /ko/net/system.drawing.drawing2d/customlinecap/
---
## CustomLineCap class

사용자 정의 라인 캡을 캡슐화합니다.

```csharp
public class CustomLineCap : ICloneable, IDisposable
```

## Constructors

| Name | 설명 |
| --- | --- |
| [CustomLineCap](customlinecap/#constructor)(GraphicsPath, GraphicsPath) | `CustomLineCap` 클래스의 새 인스턴스를 지정된 외곽선과 채우기로 초기화합니다. |
| [CustomLineCap](customlinecap/#constructor_1)(GraphicsPath, GraphicsPath, LineCap) | 지정된 기존 LineCap 열거형을 사용하여 `CustomLineCap` 클래스의 새 인스턴스를 지정된 외곽선과 채우기로 초기화합니다. |
| [CustomLineCap](customlinecap/#constructor_2)(GraphicsPath, GraphicsPath, LineCap, float) | 지정된 기존 LineCap 열거형을 사용하여 `CustomLineCap` 클래스의 새 인스턴스를 지정된 외곽선, 채우기 및 삽입값으로 초기화합니다. |

## Properties

| Name | 설명 |
| --- | --- |
| [BaseCap](../../system.drawing.drawing2d/customlinecap/basecap/) { get; set; } | 이 CustomLineCap이 기반으로 하는 LineCap 열거형을 가져오거나 설정합니다. |
| [BaseInset](../../system.drawing.drawing2d/customlinecap/baseinset/) { get; set; } | 캡과 선 사이의 거리를 가져오거나 설정합니다. |
| [StrokeJoin](../../system.drawing.drawing2d/customlinecap/strokejoin/) { get; set; } | 이 CustomLineCap 객체를 구성하는 선이 연결되는 방식을 결정하는 LineJoin 열거형을 가져오거나 설정합니다. |
| [WidthScale](../../system.drawing.drawing2d/customlinecap/widthscale/) { get; set; } | Pen 객체의 너비에 대해 이 CustomLineCap 클래스 객체를 스케일링할 양을 가져오거나 설정합니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| [Clone](../../system.drawing.drawing2d/customlinecap/clone/)() | 이 CustomLineCap의 정확한 복사본을 생성합니다. |
| [Dispose](../../system.drawing.drawing2d/customlinecap/dispose/)() | 이 CustomLineCap 객체가 사용한 모든 리소스를 해제합니다. |
| [GetStrokeCaps](../../system.drawing.drawing2d/customlinecap/getstrokecaps/)(out LineCap, out LineCap) | 이 사용자 정의 캡을 구성하는 선의 시작 및 끝에 사용되는 캡을 가져옵니다. |
| [SetStrokeCaps](../../system.drawing.drawing2d/customlinecap/setstrokecaps/)(LineCap, LineCap) | 이 사용자 정의 캡을 구성하는 선의 시작 및 끝에 사용되는 캡을 설정합니다. |

### See Also

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


