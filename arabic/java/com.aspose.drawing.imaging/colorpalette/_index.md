---
title: "ColorPalette"
second_title: "مرجع واجهة برمجة تطبيقات Aspose.Drawing for Java"
description: "يعرف مصفوفة من الألوان التي تشكل لوحة ألوان."
type: docs
weight: 16
url: /ar/java/com.aspose.drawing.imaging/colorpalette/
---
**Inheritance:**
java.lang.Object
```
public final class ColorPalette
```

يحدد مصفوفة من الألوان التي تشكل لوحة ألوان. الألوان هي ألوان ARGB 32-بت. غير قابل للوراثة.
## المنشئات

| المنشئ | الوصف |
| --- | --- |
| [ColorPalette(int count)](#ColorPalette-int-) | يُنشئ مثيلًا جديدًا من الفئة `ColorPalette` وتكون IsCompactPalette خاطئة. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [getEntries()](#getEntries--) | يحصل على مصفوفة من هياكل `com.aspose.drawing.Color`. |
| [isCompactPalette()](#isCompactPalette--) | يحصل أو يعيّن قيمة تشير إلى ما إذا كانت لوحة الألوان المدمجة مستخدمة. |
| [getFlags()](#getFlags--) |  |
| [setFlags(int flags)](#setFlags-int-) |  |
| [setEntries(int i, Color color)](#setEntries-int-com.aspose.drawing.Color-) |  |
### ColorPalette(int count) {#ColorPalette-int-}
```
public ColorPalette(int count)
```


يُنشئ مثيلًا جديدًا من الفئة `ColorPalette` وتكون IsCompactPalette خاطئة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| count | int | إدخالات لوحة الألوان. |

### getEntries() {#getEntries--}
```
public Color[] getEntries()
```


يحصل على مصفوفة من هياكل `com.aspose.drawing.Color`.

**Returns:**
com.aspose.drawing.Color[] - الإدخالات. المصفوفة من بنية `com.aspose.drawing.Color` التي تشكل هذه `Aspose.Imaging.ColorPalette`.
### isCompactPalette() {#isCompactPalette--}
```
public boolean isCompactPalette()
```


يحصل أو يعيّن قيمة تشير إلى ما إذا كانت لوحة الألوان المدمجة مستخدمة.

**Returns:**
منطقي - `true` إذا تم استخدام لوحة ألوان مضغوطة؛ وإلا `false`.

تعني لوحة الألوان المضغوطة أن الصورة ستحتوي فقط على إدخالات لوحة الألوان المحددة إذا كان ذلك ممكنًا، أو بعبارة أخرى ستكون الصورة أكثر ضغطًا وتستهلك مساحة أقل؛ وإلا سيكون هناك 2^BitsPerPixel إدخالًا وستحجز الصورة مساحة أكبر لجميع إدخالات لوحة الألوان الممكنة. ضبط هذه القيمة إلى true وتغيير إدخالات لوحة الألوان قد يسبب عقوبة في الأداء لأن حركة البيانات قد تحدث، لذا استخدمها بحذر.
### getFlags() {#getFlags--}
```
public int getFlags()
```




**Returns:**
int
### setFlags(int flags) {#setFlags-int-}
```
public void setFlags(int flags)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| flags | int |  |

### setEntries(int i, Color color) {#setEntries-int-com.aspose.drawing.Color-}
```
public void setEntries(int i, Color color)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| i | int |  |
| color | [Color](../../com.aspose.drawing/color) |  |

