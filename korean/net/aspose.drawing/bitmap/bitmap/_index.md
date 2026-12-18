---
title: "Bitmap.Bitmap"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Bitmap 생성자. 지정된 크기로 Bitmap 클래스의 새 인스턴스를 초기화합니다."
type: docs
weight: 10
url: /ko/net/aspose.drawing/bitmap/bitmap/
---
## Bitmap(int, int) {#constructor_3}

지정된 크기로 [`Bitmap`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Bitmap(int width, int height)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| 너비 | Int32 | 새 Bitmap의 너비(픽셀). |
| 높이 | Int32 | 새 Bitmap의 높이(픽셀). |

## 비고

현재 지원되는 유일한 내부 비트맵 형식은 `PixelFormat.Format32bppPArgb`와 동일합니다.

### See Also

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string) {#constructor_8}

지정된 파일에서 [`Bitmap`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Bitmap(string filename)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| filename | String | 비트맵 파일의 이름. |

### See Also

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string, bool) {#constructor_9}

지정된 파일에서 [`Bitmap`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Bitmap(string filename, bool useIcm)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| filename | String | 비트맵 파일의 이름. |
| useIcm | Boolean | 이 Bitmap에 색 보정을 사용하려면 true, 그렇지 않으면 false. |

### See Also

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream) {#constructor_6}

지정된 데이터 스트림에서 [`Bitmap`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Bitmap(Stream stream)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| stream | Stream | 이미지를 로드하는 데 사용되는 데이터 스트림. |

### See Also

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream, bool) {#constructor_7}

지정된 데이터 스트림에서 [`Bitmap`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Bitmap(Stream stream, bool useIcm)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| stream | Stream | 이미지를 로드하는 데 사용되는 데이터 스트림. |
| useIcm | Boolean | `true`이면 이 Bitmap에 색 보정을 사용하고, 그렇지 않으면 `false`. |

### See Also

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, PixelFormat) {#constructor_4}

지정된 크기와 형식으로 [`Bitmap`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Bitmap(int width, int height, PixelFormat format)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| 너비 | Int32 | 새 Bitmap의 너비(픽셀). |
| 높이 | Int32 | 새 Bitmap의 높이(픽셀). |
| 포맷 | PixelFormat | 새 Bitmap에 대한 PixelFormat 열거형. |

### See Also

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, int, PixelFormat, int[]) {#constructor_5}

지정된 크기와 픽셀 데이터로 [`Bitmap`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Bitmap(int width, int height, int stride, PixelFormat format, int[] data)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| 너비 | Int32 | 새 Bitmap의 너비(픽셀). |
| 높이 | Int32 | 새 Bitmap의 높이(픽셀). |
| stride | Int32 | 한 스캔 라인의 시작과 다음 라인 사이의 바이트 오프셋이며, 4의 배수여야 합니다. |
| 포맷 | PixelFormat | 새 Bitmap에 대한 PixelFormat 열거형. |
| data | Int32[] | 픽셀 데이터. |

### See Also

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image) {#constructor}

지정된 기존 이미지에서 [`Bitmap`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Bitmap(Image original)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| 원본 | Image | 새 Bitmap을 만들 이미지입니다. |

### See Also

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, Size) {#constructor_1}

지정된 기존 이미지에서 새 인스턴스를 초기화하고, 지정된 크기로 스케일링된 [`Bitmap`](../) 클래스를 생성합니다.

```csharp
public Bitmap(Image original, Size newSize)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| 원본 | Image | 새 Bitmap을 만들 이미지 |
| newSize | Size | 새 Bitmap의 크기를 나타내는 Size 구조체입니다. |

### See Also

* class [Image](../../image/)
* struct [Size](../../size/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, int, int) {#constructor_2}

지정된 기존 이미지에서 새 인스턴스를 초기화하고, 지정된 크기로 스케일링된 [`Bitmap`](../) 클래스를 생성합니다.

```csharp
public Bitmap(Image original, int width, int height)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| 원본 | Image | 새 Bitmap을 만들 이미지입니다. |
| 너비 | Int32 | 새 Bitmap의 너비(픽셀). |
| 높이 | Int32 | 새 Bitmap의 높이(픽셀). |

### See Also

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


