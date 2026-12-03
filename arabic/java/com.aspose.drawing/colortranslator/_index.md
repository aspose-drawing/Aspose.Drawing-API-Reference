---
title: "ColorTranslator"
second_title: "مرجع واجهة برمجة تطبيقات Aspose.Drawing for Java"
description: "يحوّل الألوان إلى ومن هياكل GDI."
type: docs
weight: 16
url: /ar/java/com.aspose.drawing/colortranslator/
---
**Inheritance:**
java.lang.Object
```
public final class ColorTranslator
```

يحوّل الألوان إلى ومن هياكل GDI+ [Color](../../com.aspose.drawing/color). لا يمكن وراثة هذه الفئة.
## المنشئات

| المنشئ | الوصف |
| --- | --- |
| [ColorTranslator()](#ColorTranslator--) |  |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [fromHtml(String htmlColor)](#fromHtml-java.lang.String-) | يحوّل تمثيل لون HTML إلى هيكل GDI+ [Color](../../com.aspose.drawing/color). |
| [toHtml(Color c)](#toHtml-com.aspose.drawing.Color-) | يحوّل الهيكل [Color](../../com.aspose.drawing/color) المحدد إلى تمثيل لون سلسلة HTML. |
| [fromWin32(int win32Color)](#fromWin32-int-) | يحوّل قيمة لون Windows إلى هيكل GDI+ [Color](../../com.aspose.drawing/color). |
| [fromOle(int oleColor)](#fromOle-int-) | يحوّل قيمة لون OLE إلى هيكل GDI+ [Color](../../com.aspose.drawing/color). |
| [toWin32(Color c)](#toWin32-com.aspose.drawing.Color-) | يحوّل هيكل [Color](../../com.aspose.drawing/color) إلى تمثيل اللون في Win32. |
| [toOle(Color c)](#toOle-com.aspose.drawing.Color-) | يحوّل هيكل [Color](../../com.aspose.drawing/color) إلى تمثيل اللون في OLE. |
### ColorTranslator() {#ColorTranslator--}
```
public ColorTranslator()
```


### fromHtml(String htmlColor) {#fromHtml-java.lang.String-}
```
public static Color fromHtml(String htmlColor)
```


يحوّل تمثيل لون HTML إلى هيكل GDI+ [Color](../../com.aspose.drawing/color).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| htmlColor | java.lang.String | تمثيل السلسلة للون Html المراد تحويله. |

**Returns:**
[Color](../../com.aspose.drawing/color) - The [Color](../../com.aspose.drawing/color) structure that represents the translated HTML color or `Empty` if htmlColor is null.
### toHtml(Color c) {#toHtml-com.aspose.drawing.Color-}
```
public static String toHtml(Color c)
```


يحوّل الهيكل [Color](../../com.aspose.drawing/color) المحدد إلى تمثيل لون سلسلة HTML.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| c | [Color](../../com.aspose.drawing/color) | هيكل [Color](../../com.aspose.drawing/color) المراد تحويله. |

**Returns:**
java.lang.String - السلسلة التي تمثل لون HTML.
### fromWin32(int win32Color) {#fromWin32-int-}
```
public static Color fromWin32(int win32Color)
```


يحوّل قيمة لون Windows إلى هيكل GDI+ [Color](../../com.aspose.drawing/color).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| win32Color | int | لون Windows المراد تحويله. |

**Returns:**
[Color](../../com.aspose.drawing/color) - The [Color](../../com.aspose.drawing/color) structure that represents the translated Windows color.
### fromOle(int oleColor) {#fromOle-int-}
```
public static Color fromOle(int oleColor)
```


يحوّل قيمة لون OLE إلى هيكل GDI+ [Color](../../com.aspose.drawing/color).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| oleColor | int | لون OLE المراد تحويله. |

**Returns:**
[Color](../../com.aspose.drawing/color) - The [Color](../../com.aspose.drawing/color) structure that represents the translated OLE color.
### toWin32(Color c) {#toWin32-com.aspose.drawing.Color-}
```
public static int toWin32(Color c)
```


يحوّل هيكل [Color](../../com.aspose.drawing/color) إلى تمثيل اللون في Win32.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| c | [Color](../../com.aspose.drawing/color) | هيكل [Color](../../com.aspose.drawing/color) للتحويل. |

**Returns:**
int - القيمة التي تمثل تنسيق لون Win32.
### toOle(Color c) {#toOle-com.aspose.drawing.Color-}
```
public static int toOle(Color c)
```


يحوّل هيكل [Color](../../com.aspose.drawing/color) إلى تمثيل اللون في OLE.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| c | [Color](../../com.aspose.drawing/color) | هيكل [Color](../../com.aspose.drawing/color) للتحويل. |

**Returns:**
int - القيمة التي تمثل تنسيق OLE للون.
