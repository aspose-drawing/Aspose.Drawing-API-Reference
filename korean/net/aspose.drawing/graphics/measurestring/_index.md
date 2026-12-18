---
title: "Graphics.MeasureString"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Graphics 메서드. 지정된 Font로 그려질 때 지정된 문자열을 측정합니다."
type: docs
weight: 620
url: /ko/net/aspose.drawing/graphics/measurestring/
---
## MeasureString(string, Font) {#measurestring}

지정된 Font로 그려질 때 지정된 문자열을 측정합니다.

```csharp
public SizeF MeasureString(string text, Font font)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| 텍스트 | String | 측정할 문자열. |
| 폰트 | Font | 문자열의 텍스트 형식을 정의하는 Font. |

### Return Value

이 메서드는 *font* 매개변수로 그려진 *text* 매개변수로 지정된 문자열의 크기를 PageUnit 속성에 지정된 단위로 나타내는 SizeF 구조체를 반환합니다.

### See Also

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF) {#measurestring_2}

지정된 Font로 그려질 때 지정된 문자열을 측정합니다.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| 텍스트 | String | 측정할 문자열. |
| 폰트 | Font | 문자열의 텍스트 형식을 정의하는 Font. |
| layoutArea | SizeF | 텍스트에 대한 최대 레이아웃 영역을 지정하는 SizeF 구조체. |

### Return Value

이 메서드는 *font* 매개변수로 그려진 *text* 매개변수로 지정된 문자열의 크기를 PageUnit 속성에 지정된 단위로 나타내는 SizeF 구조체를 반환합니다.

### See Also

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int) {#measurestring_5}

지정된 Font로 그려질 때 지정된 문자열을 측정합니다.

```csharp
public SizeF MeasureString(string text, Font font, int width)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| 텍스트 | String | 측정할 문자열. |
| 폰트 | Font | 문자열의 텍스트 형식을 정의하는 Font. |
| 너비 | Int32 | 문자열의 최대 너비(픽셀 단위). |

### Return Value

이 메서드는 *font* 매개변수로 그려진 *text* 매개변수로 지정된 문자열의 크기를 PageUnit 속성에 지정된 단위로 나타내는 SizeF 구조체를 반환합니다.

### See Also

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, PointF, StringFormat) {#measurestring_1}

지정된 Font와 지정된 StringFormat으로 서식이 적용된 경우 지정된 문자열을 측정합니다.

```csharp
public SizeF MeasureString(string text, Font font, PointF origin, StringFormat stringFormat)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| 텍스트 | String | 측정할 문자열. |
| 폰트 | Font | Font는 문자열의 텍스트 형식을 정의합니다. |
| origin | PointF | 문자열의 왼쪽 위 모서리를 나타내는 PointF 구조체. |
| stringFormat | StringFormat | 문자열에 대한 줄 간격과 같은 서식 정보를 나타내는 StringFormat. |

### Return Value

이 메서드는 *font* 매개변수와 *stringFormat* 매개변수로 그려진 *text* 매개변수로 지정된 문자열의 크기를 PageUnit 속성에 지정된 단위로 나타내는 SizeF 구조체를 반환합니다.

### See Also

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* struct [PointF](../../pointf/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int, StringFormat) {#measurestring_6}

지정된 Font와 지정된 StringFormat으로 서식이 적용된 경우 지정된 문자열을 측정합니다.

```csharp
public SizeF MeasureString(string text, Font font, int width, StringFormat format)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| 텍스트 | String | 측정할 문자열. |
| 폰트 | Font | 문자열의 텍스트 형식을 정의하는 Font. |
| 너비 | Int32 | 문자열의 최대 너비. |
| 포맷 | StringFormat | 문자열에 대한 줄 간격과 같은 서식 정보를 나타내는 StringFormat. |

### Return Value

이 메서드는 *font* 매개변수와 *format* 매개변수로 그려진 *text* 매개변수에 지정된 문자열의 크기를 PageUnit 속성에 지정된 단위로 나타내는 SizeF 구조체를 반환합니다.

### See Also

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat) {#measurestring_3}

지정된 Font와 지정된 StringFormat으로 서식이 적용된 경우 지정된 문자열을 측정합니다.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| 텍스트 | String | 측정할 문자열. |
| 폰트 | Font | Font는 문자열의 텍스트 형식을 정의합니다. |
| layoutArea | SizeF | 텍스트에 대한 최대 레이아웃 영역을 지정하는 SizeF 구조체. |
| stringFormat | StringFormat | 문자열에 대한 줄 간격과 같은 서식 정보를 나타내는 StringFormat. |

### Return Value

이 메서드는 *font* 매개변수와 *stringFormat* 매개변수로 그려진 *text* 매개변수에 지정된 문자열의 크기를 PageUnit 속성에 지정된 단위로 나타내는 SizeF 구조체를 반환합니다.

### See Also

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat, out int, out int) {#measurestring_4}

지정된 Font와 지정된 StringFormat으로 서식이 적용된 경우 지정된 문자열을 측정합니다.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat, 
    out int charactersFitted, out int linesFilled)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| 텍스트 | String | 측정할 문자열. |
| 폰트 | Font | Font는 문자열의 텍스트 형식을 정의합니다. |
| layoutArea | SizeF | 텍스트에 대한 최대 레이아웃 영역을 지정하는 SizeF 구조체. |
| stringFormat | StringFormat | 문자열에 대한 줄 간격과 같은 서식 정보를 나타내는 StringFormat. |
| charactersFitted | Int32& | 문자열에 포함된 문자 수. |
| linesFilled | Int32& | 문자열에 포함된 텍스트 라인 수. |

### Return Value

이 메서드는 *font* 매개변수와 *stringFormat* 매개변수로 그려진 *text* 매개변수에 지정된 문자열의 크기를 PageUnit 속성에 지정된 단위로 나타내는 SizeF 구조체를 반환합니다.

### See Also

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


