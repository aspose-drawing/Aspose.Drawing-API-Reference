---
title: "Matrix.Matrix"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Matrix 생성자. Matrix 클래스를 항등 행렬로 새로운 인스턴스를 초기화합니다."
type: docs
weight: 10
url: /ko/net/aspose.drawing.drawing2d/matrix/matrix/
---
## Matrix() {#constructor}

Matrix 클래스의 새 인스턴스를 단위 행렬로 초기화합니다.

```csharp
public Matrix()
```

### See Also

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(float, float, float, float, float, float) {#constructor_3}

지정된 요소로 Matrix 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Matrix(float m11, float m12, float m21, float m22, float dx, float dy)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| m11 | Single | 새 Matrix의 첫 번째 행 및 첫 번째 열에 있는 값입니다. |
| m12 | Single | 새 Matrix의 첫 번째 행 및 두 번째 열에 있는 값입니다. |
| m21 | Single | 새 Matrix의 두 번째 행 및 첫 번째 열에 있는 값입니다. |
| m22 | Single | 새 Matrix의 두 번째 행 및 두 번째 열에 있는 값입니다. |
| dx | Single | 새 Matrix의 세 번째 행 및 첫 번째 열에 있는 값입니다. |
| dy | Single | 새 Matrix의 세 번째 행 및 두 번째 열에 있는 값입니다. |

### See Also

* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(Rectangle, Point[]) {#constructor_1}

지정된 사각형 및 점 배열에 의해 정의된 기하학적 변환을 위해 [`Matrix`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Matrix(Rectangle rect, Point[] plgpts)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| rect | Rectangle | 변환될 사각형을 나타내는 Rectangle 구조체입니다. |
| plgpts | Point[] | 사각형의 왼쪽 위, 오른쪽 위 및 왼쪽 아래 모서리가 변환될 평행사변형의 점을 나타내는 세 개의 Point 구조체 배열입니다. 평행사변형의 오른쪽 아래 모서리는 첫 세 모서리로부터 암시됩니다. |

### See Also

* struct [Rectangle](../../../aspose.drawing/rectangle/)
* struct [Point](../../../aspose.drawing/point/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Matrix(RectangleF, PointF[]) {#constructor_2}

지정된 사각형 및 점 배열에 의해 정의된 기하학적 변환을 위해 [`Matrix`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Matrix(RectangleF rect, PointF[] plgpts)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| rect | RectangleF | 변환될 사각형을 나타내는 RectangleF 구조체입니다. |
| plgpts | PointF[] | 사각형의 왼쪽 위, 오른쪽 위 및 왼쪽 아래 모서리가 변환될 평행사변형의 점을 나타내는 세 개의 PointF 구조체 배열입니다. 평행사변형의 오른쪽 아래 모서리는 첫 세 모서리로부터 암시됩니다. |

### See Also

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* struct [PointF](../../../aspose.drawing/pointf/)
* class [Matrix](../)
* namespace [Aspose.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing.Common](../../../)


