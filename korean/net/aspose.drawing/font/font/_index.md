---
title: "Font.Font"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Font 생성자. 지정된 기존 Font 및 FontStyle 열거형을 사용하여 Font 클래스의 새 인스턴스를 초기화합니다."
type: docs
weight: 10
url: /ko/net/aspose.drawing/font/font/
---
## Font(Font, FontStyle) {#constructor}

지정된 기존 Font 및 FontStyle 열거형을 사용하여 [`Font`](../) 클래스의 새 인스턴스를 초기화합니다..

```csharp
public Font(Font prototype, FontStyle newStyle)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| prototype | Font | 새 Font을 생성할 기존 Font입니다. |
| newStyle | FontStyle | 새 Font에 적용할 FontStyle입니다. FontStyle 열거형의 여러 값을 OR 연산자로 결합할 수 있습니다. |

### See Also

* enum [FontStyle](../../fontstyle/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float) {#constructor_1}

[`Font`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Font(FontFamily family, float emSize)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| family | FontFamily | 새 Font의 FontFamily. |
| emSize | Single | 새 폰트의 em-size(포인트 단위)입니다. |

### See Also

* class [FontFamily](../../fontfamily/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle) {#constructor_2}

지정된 크기와 스타일을 사용하여 [`Font`](../) 클래스의 새 인스턴스를 초기화합니다..

```csharp
public Font(FontFamily family, float emSize, FontStyle style)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| family | FontFamily | 새 Font의 FontFamily. |
| emSize | Single | 새 폰트의 em-size(포인트 단위)입니다. |
| style | FontStyle | 새 폰트의 FontStyle입니다. |

### See Also

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle, GraphicsUnit) {#constructor_3}

지정된 크기, 스타일 및 단위를 사용하여 [`Font`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Font(FontFamily family, float emSize, FontStyle style, GraphicsUnit unit)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| family | FontFamily | 새 Font의 FontFamily. |
| emSize | Single | 새 폰트의 em-size이며, *unit* 매개변수에 지정된 단위로 표시됩니다. |
| style | FontStyle | 새 폰트의 FontStyle입니다. |
| unit | GraphicsUnit | 새 폰트의 GraphicsUnit입니다. |

### See Also

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle, GraphicsUnit, byte) {#constructor_4}

지정된 크기, 스타일, 단위 및 문자 집합을 사용하여 [`Font`](../) 클래스의 새 인스턴스를 초기화합니다..

```csharp
public Font(FontFamily family, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| family | FontFamily | 새 Font의 FontFamily. |
| emSize | Single | 새 폰트의 em-size이며, *unit* 매개변수에 지정된 단위로 표시됩니다. |
| style | FontStyle | 새 폰트의 FontStyle입니다. |
| unit | GraphicsUnit | 새 폰트의 GraphicsUnit입니다. |
| gdiCharSet | Byte | 새 폰트에 사용할 GDI 문자 집합. |

### See Also

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle, GraphicsUnit, byte, bool) {#constructor_5}

지정된 크기, 스타일, 단위 및 문자 집합을 사용하여 [`Font`](../) 클래스의 새 인스턴스를 초기화합니다..

```csharp
public Font(FontFamily family, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet, 
    bool gdiVerticalFont)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| family | FontFamily | 새 Font의 FontFamily. |
| emSize | Single | 새 폰트의 em-size이며, *unit* 매개변수에 지정된 단위로 표시됩니다. |
| style | FontStyle | 새 폰트의 FontStyle입니다. |
| unit | GraphicsUnit | 새 폰트의 GraphicsUnit입니다. |
| gdiCharSet | Byte | 새 폰트에 사용할 GDI 문자 집합. |
| gdiVerticalFont | Boolean | 새 폰트가 GDI 수직 폰트에서 파생되었는지 여부를 나타내는 Boolean 값. |

### See Also

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, GraphicsUnit) {#constructor_6}

지정된 크기와 단위를 사용하여 [`Font`](../) 클래스의 새 인스턴스를 초기화합니다. 스타일을 Regular로 설정합니다.

```csharp
public Font(FontFamily family, float emSize, GraphicsUnit unit)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| family | FontFamily | 새 Font의 FontFamily. |
| emSize | Single | 새 폰트의 em-size이며, *unit* 매개변수에 지정된 단위로 표시됩니다. |
| unit | GraphicsUnit | 새 폰트의 GraphicsUnit입니다. |

### See Also

* class [FontFamily](../../fontfamily/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float) {#constructor_7}

지정된 크기를 사용하여 [`Font`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Font(string familyName, float emSize)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| familyName | String | 새 Font에 대한 FontFamily의 문자열 표현. |
| emSize | Single | 새 폰트의 em-size(포인트 단위)입니다. |

### See Also

* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle) {#constructor_8}

지정된 크기와 스타일을 사용하여 [`Font`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Font(string familyName, float emSize, FontStyle style)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| familyName | String | 새 Font에 대한 FontFamily의 문자열 표현. |
| emSize | Single | 새 폰트의 em-size(포인트 단위)입니다. |
| style | FontStyle | 새 폰트의 FontStyle입니다. |

### See Also

* enum [FontStyle](../../fontstyle/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle, GraphicsUnit) {#constructor_9}

지정된 크기, 스타일 및 단위를 사용하여 [`Font`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Font(string familyName, float emSize, FontStyle style, GraphicsUnit unit)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| familyName | String | 새 Font에 대한 FontFamily의 문자열 표현. |
| emSize | Single | 새 폰트의 em-size이며, *unit* 매개변수에 지정된 단위로 표시됩니다. |
| style | FontStyle | 새 폰트의 FontStyle입니다. |
| unit | GraphicsUnit | 새 폰트의 GraphicsUnit입니다. |

### See Also

* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle, GraphicsUnit, byte) {#constructor_10}

지정된 크기, 스타일, 단위 및 문자 집합을 사용하여 [`Font`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Font(string familyName, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| familyName | String | 새 Font에 대한 FontFamily의 문자열 표현. |
| emSize | Single | 새 폰트의 em-size이며, *unit* 매개변수에 지정된 단위로 표시됩니다. |
| style | FontStyle | 새 폰트의 FontStyle입니다. |
| unit | GraphicsUnit | 새 폰트의 GraphicsUnit입니다. |
| gdiCharSet | Byte | 이 폰트에 사용할 GDI 문자 집합을 지정하는 Byte. |

### See Also

* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle, GraphicsUnit, byte, bool) {#constructor_11}

지정된 크기, 스타일, 단위 및 문자 집합을 사용하여 [`Font`](../) 클래스의 새 인스턴스를 초기화합니다.

```csharp
public Font(string familyName, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet, 
    bool gdiVerticalFont)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| familyName | String | 새 Font에 대한 FontFamily의 문자열 표현. |
| emSize | Single | 새 폰트의 em-size이며, *unit* 매개변수에 지정된 단위로 표시됩니다. |
| style | FontStyle | 새 폰트의 FontStyle입니다. |
| unit | GraphicsUnit | 새 폰트의 GraphicsUnit입니다. |
| gdiCharSet | Byte | 이 폰트에 사용할 GDI 문자 집합을 지정하는 Byte. |
| gdiVerticalFont | Boolean | 새 Font가 GDI 수직 폰트에서 파생되었는지 여부를 나타내는 Boolean 값. |

### See Also

* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, GraphicsUnit) {#constructor_12}

지정된 크기와 단위를 사용하여 [`Font`](../) 클래스의 새 인스턴스를 초기화합니다. 스타일은 Regular로 설정됩니다.

```csharp
public Font(string familyName, float emSize, GraphicsUnit unit)
```

| Parameter | Type | 설명 |
| --- | --- | --- |
| familyName | String | 새 Font에 대한 FontFamily의 문자열 표현. |
| emSize | Single | 새 폰트의 em-size이며, *unit* 매개변수에 지정된 단위로 표시됩니다. |
| unit | GraphicsUnit | 새 폰트의 GraphicsUnit입니다. |

### See Also

* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)


