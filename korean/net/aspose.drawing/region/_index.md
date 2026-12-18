---
title: "클래스 Region"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.Region 클래스. 직사각형과 경로로 구성된 그래픽 도형의 내부를 설명합니다. 이 클래스는 상속할 수 없습니다."
type: docs
weight: 1020
url: /ko/net/aspose.drawing/region/
---
## Region class

사각형과 경로로 구성된 그래픽 도형의 내부를 설명합니다. 이 클래스는 상속될 수 없습니다.

```csharp
public sealed class Region : IDisposable
```

## Constructors

| Name | 설명 |
| --- | --- |
| [Region](region/#constructor)() | `Region` 클래스의 새 인스턴스를 초기화합니다. |
| [Region](region/#constructor_1)(GraphicsPath) | 지정된 GraphicsPath를 사용하여 `Region` 클래스의 새 인스턴스를 초기화합니다. |
| [Region](region/#constructor_3)(Rectangle) | 지정된 Rectangle 구조에서 `Region` 클래스의 새 인스턴스를 초기화합니다. |
| [Region](region/#constructor_4)(RectangleF) | 지정된 RectangleF 구조에서 `Region` 클래스의 새 인스턴스를 초기화합니다. |
| [Region](region/#constructor_2)(RegionData) | 지정된 데이터에서 `Region` 클래스의 새 인스턴스를 초기화합니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| [Clone](../../aspose.drawing/region/clone/)() | 이 Region의 정확한 복사본을 생성합니다. |
| [Complement](../../aspose.drawing/region/complement/#complement)(GraphicsPath) | 이 Region을 업데이트하여 지정된 GraphicsPath 중 이 Region과 교차하지 않는 부분을 포함하도록 합니다. |
| [Complement](../../aspose.drawing/region/complement/#complement_1)(Rectangle) | 이 Region을 업데이트하여 지정된 Rectangle 구조 중 이 Region과 교차하지 않는 부분을 포함하도록 합니다. |
| [Complement](../../aspose.drawing/region/complement/#complement_2)(RectangleF) | 이 Region을 업데이트하여 지정된 RectangleF 구조 중 이 Region과 교차하지 않는 부분을 포함하도록 합니다. |
| [Complement](../../aspose.drawing/region/complement/#complement_3)(Region) | 이 Region을 업데이트하여 지정된 Region 중 이 Region과 교차하지 않는 부분을 포함하도록 합니다. |
| [Dispose](../../aspose.drawing/region/dispose/)() | 이 Region이 사용한 모든 리소스를 해제합니다. |
| [Equals](../../aspose.drawing/region/equals/#equals)(Region, Graphics) | 지정된 그리기 표면에서 지정된 Region이 이 Region과 동일한지 테스트합니다. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude)(GraphicsPath) | 이 Region을 업데이트하여 지정된 GraphicsPath와 교차하지 않는 내부 부분만 포함하도록 합니다. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_1)(Rectangle) | 이 Region을 업데이트하여 지정된 Rectangle 구조와 교차하지 않는 내부 부분만 포함하도록 합니다. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_2)(RectangleF) | 이 Region을 업데이트하여 지정된 RectangleF 구조와 교차하지 않는 내부 부분만 포함하도록 합니다. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_3)(Region) | 이 Region을 업데이트하여 지정된 Region과 교차하지 않는 내부 부분만 포함하도록 합니다. |
| [GetBounds](../../aspose.drawing/region/getbounds/)(Graphics) | Graphics 객체의 그리기 표면에서 이 Region을 둘러싸는 사각형을 나타내는 RectangleF 구조를 가져옵니다. |
| [GetRegionData](../../aspose.drawing/region/getregiondata/)() | 이 Region을 설명하는 정보를 나타내는 RegionData를 반환합니다. |
| [GetRegionScans](../../aspose.drawing/region/getregionscans/)(Matrix) | 지정된 행렬 변환이 적용된 후 이 Region을 근사하는 RectangleF 구조 배열을 반환합니다. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect)(GraphicsPath) | 이 Region을 지정된 GraphicsPath와의 교차 영역으로 업데이트합니다. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_1)(Rectangle) | 이 Region을 지정된 Rectangle 구조와의 교차 영역으로 업데이트합니다. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_2)(RectangleF) | 이 Region을 지정된 RectangleF 구조와의 교차 영역으로 업데이트합니다. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_3)(Region) | 이 Region을 지정된 Region과의 교차 영역으로 업데이트합니다. |
| [IsEmpty](../../aspose.drawing/region/isempty/)(Graphics) | 지정된 그리기 표면에서 이 Region이 내부가 비어 있는지 테스트합니다. |
| [IsInfinite](../../aspose.drawing/region/isinfinite/)(Graphics) | 지정된 그리기 표면에서 이 Region이 내부가 무한한지 테스트합니다. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible)(Point) | 지정된 Point 구조가 이 Region에 포함되는지 테스트합니다. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_2)(PointF) | 지정된 PointF 구조가 이 Region에 포함되는지 테스트합니다. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_4)(Rectangle) | 지정된 Rectangle 구조의 일부가 이 Region에 포함되는지 테스트합니다. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_6)(RectangleF) | 지정된 RectangleF 구조의 일부가 이 Region에 포함되는지 테스트합니다. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_11)(float, float) | 지정된 점이 이 Region에 포함되는지 테스트합니다. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_1)(Point, Graphics) | 지정된 Graphics를 사용하여 그릴 때 지정된 Point 구조가 이 Region에 포함되는지 테스트합니다. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_3)(PointF, Graphics) | 지정된 Graphics를 사용하여 그릴 때 지정된 PointF 구조가 이 Region에 포함되는지 테스트합니다. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_5)(Rectangle, Graphics) | 지정된 Graphics를 사용하여 그릴 때 지정된 Rectangle 구조의 일부가 이 Region에 포함되는지 테스트합니다. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_7)(RectangleF, Graphics) | 지정된 Graphics를 사용하여 그릴 때 지정된 RectangleF 구조의 일부가 이 Region에 포함되는지 테스트합니다. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_12)(float, float, Graphics) | 지정된 Graphics를 사용하여 그릴 때 지정된 점이 이 Region에 포함되는지 테스트합니다. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_8)(int, int, Graphics) | 지정된 Graphics 객체를 사용하여 그릴 때 지정된 점이 이 Region 객체에 포함되는지 테스트합니다. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_13)(float, float, float, float) | 지정된 사각형의 일부가 이 Region에 포함되는지 테스트합니다. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_9)(int, int, int, int) | 지정된 사각형의 일부가 이 Region에 포함되는지 테스트합니다. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_14)(float, float, float, float, Graphics) | 지정된 Graphics를 사용하여 그릴 때 지정된 사각형의 일부가 이 Region에 포함되는지 테스트합니다. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_10)(int, int, int, int, Graphics) | 지정된 Graphics를 사용하여 그릴 때 지정된 사각형의 일부가 이 Region에 포함되는지 테스트합니다. |
| [MakeEmpty](../../aspose.drawing/region/makeempty/)() | 이 Region을 빈 내부로 초기화합니다. |
| [MakeInfinite](../../aspose.drawing/region/makeinfinite/)() | 이 Region 객체를 무한한 내부로 초기화합니다. |
| [Transform](../../aspose.drawing/region/transform/)(Matrix) | 지정된 매트릭스로 이 Region을 변환합니다. |
| [Translate](../../aspose.drawing/region/translate/#translate_1)(float, float) | 지정된 양만큼 이 Region의 좌표를 오프셋합니다. |
| [Translate](../../aspose.drawing/region/translate/#translate)(int, int) | 지정된 양만큼 이 Region의 좌표를 오프셋합니다. |
| [Union](../../aspose.drawing/region/union/#union)(GraphicsPath) | 이 Region을 자체와 지정된 GraphicsPath의 합집합으로 업데이트합니다. |
| [Union](../../aspose.drawing/region/union/#union_1)(Rectangle) | 이 Region을 자체와 지정된 Rectangle 구조의 합집합으로 업데이트합니다. |
| [Union](../../aspose.drawing/region/union/#union_2)(RectangleF) | 이 Region을 자체와 지정된 RectangleF 구조의 합집합으로 업데이트합니다. |
| [Union](../../aspose.drawing/region/union/#union_3)(Region) | 이 Region을 자체와 지정된 Region의 합집합으로 업데이트합니다. |
| [Xor](../../aspose.drawing/region/xor/#xor)(GraphicsPath) | 이 Region을 자체와 지정된 GraphicsPath의 교차를 제외한 합집합으로 업데이트합니다. |
| [Xor](../../aspose.drawing/region/xor/#xor_1)(Rectangle) | 이 Region을 자체와 지정된 Rectangle 구조의 교차를 제외한 합집합으로 업데이트합니다. |
| [Xor](../../aspose.drawing/region/xor/#xor_2)(RectangleF) | 이 Region을 자체와 지정된 RectangleF 구조의 교차를 제외한 합집합으로 업데이트합니다. |
| [Xor](../../aspose.drawing/region/xor/#xor_3)(Region) | 이 Region을 자체와 지정된 Region의 교차를 제외한 합집합으로 업데이트합니다. |

### See Also

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


