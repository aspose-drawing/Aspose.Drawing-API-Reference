---
title: "Graphics.MeasureString"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Graphics 方法。测量使用指定 Font 绘制的指定字符串。"
type: docs
weight: 620
url: /zh/net/aspose.drawing/graphics/measurestring/
---
## MeasureString(string, Font) {#measurestring}

测量使用指定 Font 绘制时的指定字符串。

```csharp
public SizeF MeasureString(string text, Font font)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| text | 字符串 | 要测量的字符串。 |
| font | Font | 定义字符串文本格式的 Font。 |

### 返回值

此方法返回一个 SizeF 结构，表示由 PageUnit 属性指定的单位下，*text* 参数指定的字符串在使用 *font* 参数绘制时的大小。

### 另请参阅

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF) {#measurestring_2}

测量使用指定 Font 绘制时的指定字符串。

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| text | 字符串 | 要测量的字符串。 |
| font | Font | 定义字符串文本格式的 Font。 |
| layoutArea | SizeF | SizeF 结构指定文本的最大布局区域。 |

### 返回值

此方法返回一个 SizeF 结构，表示由 PageUnit 属性指定的单位下，*text* 参数指定的字符串在使用 *font* 参数绘制时的大小。

### 另请参阅

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int) {#measurestring_5}

测量使用指定 Font 绘制时的指定字符串。

```csharp
public SizeF MeasureString(string text, Font font, int width)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| text | 字符串 | 要测量的字符串。 |
| font | Font | 定义字符串文本格式的 Font。 |
| width | Int32 | 字符串的最大宽度（像素）。 |

### 返回值

此方法返回一个 SizeF 结构，表示由 PageUnit 属性指定的单位下，*text* 参数指定的字符串在使用 *font* 参数绘制时的大小。

### 另请参阅

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, PointF, StringFormat) {#measurestring_1}

测量使用指定 Font 绘制并使用指定 StringFormat 格式化时的指定字符串。

```csharp
public SizeF MeasureString(string text, Font font, PointF origin, StringFormat stringFormat)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| text | 字符串 | 要测量的字符串。 |
| font | Font | Font 定义字符串的文本格式。 |
| 原点 | PointF | PointF 结构表示字符串的左上角。 |
| stringFormat | StringFormat | 表示字符串的格式信息（如行间距）的 StringFormat。 |

### 返回值

此方法返回一个 SizeF 结构，表示由 *text* 参数指定的字符串的大小（单位由 PageUnit 属性指定），该字符串使用 *font* 参数和 *stringFormat* 参数绘制。

### 另请参阅

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* struct [PointF](../../pointf/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int, StringFormat) {#measurestring_6}

测量使用指定 Font 绘制并使用指定 StringFormat 格式化时的指定字符串。

```csharp
public SizeF MeasureString(string text, Font font, int width, StringFormat format)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| text | 字符串 | 要测量的字符串。 |
| font | Font | 定义字符串文本格式的 Font。 |
| width | Int32 | 字符串的最大宽度。 |
| 格式 | StringFormat | 表示字符串的格式信息（如行间距）的 StringFormat。 |

### 返回值

此方法返回一个 SizeF 结构，表示在 *text* 参数中指定的字符串的大小（单位由 PageUnit 属性指定），该字符串使用 *font* 参数和 *format* 参数绘制。

### 另请参阅

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat) {#measurestring_3}

测量使用指定 Font 绘制并使用指定 StringFormat 格式化时的指定字符串。

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| text | 字符串 | 要测量的字符串。 |
| font | Font | Font 定义字符串的文本格式。 |
| layoutArea | SizeF | SizeF 结构指定文本的最大布局区域。 |
| stringFormat | StringFormat | 表示字符串的格式信息（如行间距）的 StringFormat。 |

### 返回值

此方法返回一个 SizeF 结构，表示在 *text* 参数中指定的字符串的大小（单位由 PageUnit 属性指定），该字符串使用 *font* 参数和 *stringFormat* 参数绘制。

### 另请参阅

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat, out int, out int) {#measurestring_4}

测量使用指定 Font 绘制并使用指定 StringFormat 格式化时的指定字符串。

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat, 
    out int charactersFitted, out int linesFilled)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| text | 字符串 | 要测量的字符串。 |
| font | Font | Font 定义字符串的文本格式。 |
| layoutArea | SizeF | SizeF 结构指定文本的最大布局区域。 |
| stringFormat | StringFormat | 表示字符串的格式信息（如行间距）的 StringFormat。 |
| charactersFitted | Int32& | 字符串中的字符数。 |
| linesFilled | Int32& | 字符串中的文本行数。 |

### 返回值

此方法返回一个 SizeF 结构，表示在 *text* 参数中指定的字符串的大小（单位由 PageUnit 属性指定），该字符串使用 *font* 参数和 *stringFormat* 参数绘制。

### 另请参阅

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


