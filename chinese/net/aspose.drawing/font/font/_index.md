---
title: "Font.Font"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Font 构造函数。初始化 Font 类的新实例，使用指定的现有 Font 和 FontStyle 枚举"
type: docs
weight: 10
url: /zh/net/aspose.drawing/font/font/
---
## Font(Font, FontStyle) {#constructor}

初始化 [`Font`](../) 类的新实例，使用指定的现有 Font 和 FontStyle 枚举。

```csharp
public Font(Font prototype, FontStyle newStyle)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| prototype | Font | 用于创建新 Font 的现有 Font。 |
| newStyle | FontStyle | 要应用于新 Font 的 FontStyle。可以使用 OR 运算符将 FontStyle 枚举的多个值组合在一起。 |

### 另请参阅

* enum [FontStyle](../../fontstyle/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float) {#constructor_1}

初始化 [`Font`](../) 类的新实例。

```csharp
public Font(FontFamily family, float emSize)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| family | FontFamily | 新 Font 的 FontFamily。 |
| emSize | Single | 新 font 的 em 大小（以点为单位）。 |

### 另请参阅

* class [FontFamily](../../fontfamily/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle) {#constructor_2}

初始化 [`Font`](../) 类的新实例，使用指定的大小和样式。

```csharp
public Font(FontFamily family, float emSize, FontStyle style)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| family | FontFamily | 新 Font 的 FontFamily。 |
| emSize | Single | 新 font 的 em 大小（以点为单位）。 |
| 样式 | FontStyle | 新 font 的 FontStyle。 |

### 另请参阅

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle, GraphicsUnit) {#constructor_3}

初始化 [`Font`](../) 类的新实例，使用指定的大小、样式和单位。

```csharp
public Font(FontFamily family, float emSize, FontStyle style, GraphicsUnit unit)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| family | FontFamily | 新 Font 的 FontFamily。 |
| emSize | Single | 新 font 的 em 大小，以 *unit* 参数指定的单位表示。 |
| 样式 | FontStyle | 新 font 的 FontStyle。 |
| unit | GraphicsUnit | 新 font 的 GraphicsUnit。 |

### 另请参阅

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle, GraphicsUnit, byte) {#constructor_4}

使用指定的大小、样式、单位和字符集初始化 [`Font`](../) 类的新实例..

```csharp
public Font(FontFamily family, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| family | FontFamily | 新 Font 的 FontFamily。 |
| emSize | Single | 新 font 的 em 大小，以 *unit* 参数指定的单位表示。 |
| 样式 | FontStyle | 新 font 的 FontStyle。 |
| unit | GraphicsUnit | 新 font 的 GraphicsUnit。 |
| gdiCharSet | Byte | 用于新字体的 GDI 字符集。 |

### 另请参阅

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle, GraphicsUnit, byte, bool) {#constructor_5}

使用指定的大小、样式、单位和字符集初始化 [`Font`](../) 类的新实例..

```csharp
public Font(FontFamily family, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet, 
    bool gdiVerticalFont)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| family | FontFamily | 新 Font 的 FontFamily。 |
| emSize | Single | 新 font 的 em 大小，以 *unit* 参数指定的单位表示。 |
| 样式 | FontStyle | 新 font 的 FontStyle。 |
| unit | GraphicsUnit | 新 font 的 GraphicsUnit。 |
| gdiCharSet | Byte | 用于新字体的 GDI 字符集。 |
| gdiVerticalFont | Boolean | 一个布尔值，指示新字体是否源自 GDI 垂直字体。 |

### 另请参阅

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, GraphicsUnit) {#constructor_6}

使用指定的大小和单位初始化 [`Font`](../) 类的新实例。将样式设置为 Regular。

```csharp
public Font(FontFamily family, float emSize, GraphicsUnit unit)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| family | FontFamily | 新 Font 的 FontFamily。 |
| emSize | Single | 新 font 的 em 大小，以 *unit* 参数指定的单位表示。 |
| unit | GraphicsUnit | 新 font 的 GraphicsUnit。 |

### 另请参阅

* class [FontFamily](../../fontfamily/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float) {#constructor_7}

使用指定的大小初始化 [`Font`](../) 类的新实例。

```csharp
public Font(string familyName, float emSize)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| familyName | 字符串 | 新 Font 的 FontFamily 的字符串表示形式。 |
| emSize | Single | 新 font 的 em 大小（以点为单位）。 |

### 另请参阅

* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle) {#constructor_8}

使用指定的大小和样式初始化 [`Font`](../) 类的新实例。

```csharp
public Font(string familyName, float emSize, FontStyle style)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| familyName | 字符串 | 新 Font 的 FontFamily 的字符串表示形式。 |
| emSize | Single | 新 font 的 em 大小（以点为单位）。 |
| 样式 | FontStyle | 新 font 的 FontStyle。 |

### 另请参阅

* enum [FontStyle](../../fontstyle/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle, GraphicsUnit) {#constructor_9}

初始化 [`Font`](../) 类的新实例，使用指定的大小、样式和单位。

```csharp
public Font(string familyName, float emSize, FontStyle style, GraphicsUnit unit)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| familyName | 字符串 | 新 Font 的 FontFamily 的字符串表示形式。 |
| emSize | Single | 新 font 的 em 大小，以 *unit* 参数指定的单位表示。 |
| 样式 | FontStyle | 新 font 的 FontStyle。 |
| unit | GraphicsUnit | 新 font 的 GraphicsUnit。 |

### 另请参阅

* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle, GraphicsUnit, byte) {#constructor_10}

使用指定的大小、样式、单位和字符集初始化 [`Font`](../) 类的新实例。

```csharp
public Font(string familyName, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| familyName | 字符串 | 新 Font 的 FontFamily 的字符串表示形式。 |
| emSize | Single | 新 font 的 em 大小，以 *unit* 参数指定的单位表示。 |
| 样式 | FontStyle | 新 font 的 FontStyle。 |
| unit | GraphicsUnit | 新 font 的 GraphicsUnit。 |
| gdiCharSet | Byte | 指定用于此字体的 GDI 字符集的 Byte。 |

### 另请参阅

* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle, GraphicsUnit, byte, bool) {#constructor_11}

使用指定的大小、样式、单位和字符集初始化 [`Font`](../) 类的新实例。

```csharp
public Font(string familyName, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet, 
    bool gdiVerticalFont)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| familyName | 字符串 | 新 Font 的 FontFamily 的字符串表示形式。 |
| emSize | Single | 新 font 的 em 大小，以 *unit* 参数指定的单位表示。 |
| 样式 | FontStyle | 新 font 的 FontStyle。 |
| unit | GraphicsUnit | 新 font 的 GraphicsUnit。 |
| gdiCharSet | Byte | 指定用于此字体的 GDI 字符集的 Byte。 |
| gdiVerticalFont | Boolean | 一个布尔值，指示新 Font 是否源自 GDI 垂直字体。 |

### 另请参阅

* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, GraphicsUnit) {#constructor_12}

使用指定的大小和单位初始化 [`Font`](../) 类的新实例。样式设置为 Regular。

```csharp
public Font(string familyName, float emSize, GraphicsUnit unit)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| familyName | 字符串 | 新 Font 的 FontFamily 的字符串表示形式。 |
| emSize | Single | 新 font 的 em 大小，以 *unit* 参数指定的单位表示。 |
| unit | GraphicsUnit | 新 font 的 GraphicsUnit。 |

### 另请参阅

* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)


