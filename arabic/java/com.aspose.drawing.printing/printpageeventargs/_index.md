---
title: "PrintPageEventArgs"
second_title: "مرجع واجهة برمجة تطبيقات Aspose.Drawing for Java"
description: "يوفر البيانات لحدث EPrintDocument.PrintPage."
type: docs
weight: 13
url: /ar/java/com.aspose.drawing.printing/printpageeventargs/
---
**Inheritance:**
java.lang.Object
```
public class PrintPageEventArgs
```

يوفر بيانات لحدث `E:PrintDocument.PrintPage`.
## المنشئات

| المنشئ | الوصف |
| --- | --- |
| [PrintPageEventArgs()](#PrintPageEventArgs--) |  |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [getGraphics()](#getGraphics--) | يحصل على `Graphics`([.getGraphics](../../null/\#getGraphics)) المستخدمة لرسم الصفحة. |
| [hasMorePages()](#hasMorePages--) | يحصل على قيمة تشير إلى ما إذا كان يجب طباعة صفحة إضافية. |
| [setMorePages(boolean value)](#setMorePages-boolean-) | يضبط قيمة تشير إلى ما إذا كان يجب طباعة صفحة إضافية. |
| [getPageSettings()](#getPageSettings--) | يحصل على إعدادات الصفحة للصفحة الحالية. |
### PrintPageEventArgs() {#PrintPageEventArgs--}
```
public PrintPageEventArgs()
```


### getGraphics() {#getGraphics--}
```
public final Graphics getGraphics()
```


يحصل على `Graphics`([.getGraphics](../../null/\#getGraphics)) المستخدمة لرسم الصفحة.

**Returns:**
[Graphics](../../com.aspose.drawing/graphics) - The `Graphics`([.getGraphics](../../null/\#getGraphics)) used to paint the page.
### hasMorePages() {#hasMorePages--}
```
public final boolean hasMorePages()
```


يحصل على قيمة تشير إلى ما إذا كان يجب طباعة صفحة إضافية.

**Returns:**
منطقية - `true` إذا كان يجب طباعة صفحة إضافية؛ وإلا `false`. القيمة الافتراضية هي `false`.
### setMorePages(boolean value) {#setMorePages-boolean-}
```
public final void setMorePages(boolean value)
```


يضبط قيمة تشير إلى ما إذا كان يجب طباعة صفحة إضافية.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | boolean | قيمة تشير إلى ما إذا كان يجب طباعة صفحة إضافية. |

### getPageSettings() {#getPageSettings--}
```
public final PageSettings getPageSettings()
```


يحصل على إعدادات الصفحة للصفحة الحالية.

**Returns:**
[PageSettings](../../com.aspose.drawing.printing/pagesettings) - The page settings for the current page.
