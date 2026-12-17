---
title: "枚举 StringFormatFlags"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.StringFormatFlags 枚举。指定文本字符串的显示和布局信息。"
type: docs
weight: 1100
url: /zh/net/aspose.drawing/stringformatflags/
---
## StringFormatFlags enumeration

指定文本字符串的显示和布局信息。

```csharp
[Flags]
public enum StringFormatFlags
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| DirectionRightToLeft | `1` | 文本从右向左显示。 |
| DirectionVertical | `2` | 文本垂直对齐。 |
| FitBlackBox | `4` | 字符的部分可以超出字符串的布局矩形。默认情况下，字符会重新定位以避免任何超出。 |
| DisplayFormatControl | `20` | 控制字符（例如从左到右标记）在输出中以代表性字形显示。 |
| NoFontFallback | `400` | 对请求字体不支持的字符不进行备用字体回退。任何缺失的字符将使用字体的缺失字形显示，通常是一个空方框。 |
| MeasureTrailingSpaces | `800` | 包括每行末尾的尾随空格。默认情况下，MeasureString 方法返回的边界矩形不包括每行末尾的空格。设置此标志可在测量时包含该空格。 |
| NoWrap | `1000` | 在矩形内格式化时，行间文本换行被禁用。当传入点而非矩形，或指定的矩形行长度为零时，会隐含此标志。 |
| LineLimit | `2000` | 仅在格式化矩形中布局完整的行。默认情况下，布局会持续到文本结束，或直到由于裁剪而没有更多行可见，以先到者为准。请注意，默认设置允许最后一行被格式化矩形部分遮挡，因为该矩形的高度可能不是行高的整数倍。为确保只显示完整的行，请指定此值，并确保提供的格式化矩形高度至少等于一行的高度。 |
| NoClip | `4000` | 允许显示字形的超出部分以及未换行的文本超出格式化矩形的情况。默认情况下，所有超出格式化矩形的文本和字形部分都会被裁剪。 |

### 另请参阅

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


