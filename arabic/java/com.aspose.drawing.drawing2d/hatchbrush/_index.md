---
title: "HatchBrush"
second_title: "مرجع واجهة برمجة تطبيقات Aspose.Drawing for Java"
description: "يحدد فرشاة مستطيلة ذات نمط تظليل ولون أمامي ولون خلفي."
type: docs
weight: 26
url: /ar/java/com.aspose.drawing.drawing2d/hatchbrush/
---
**Inheritance:**
java.lang.Object, [com.aspose.drawing.Brush](../../com.aspose.drawing/brush)
```
public final class HatchBrush extends Brush
```

يحدد فرشاة مستطيلة ذات نمط تظليل، ولون أمامي، ولون خلفي. لا يمكن توريث هذه الفئة.
## المنشئات

| المنشئ | الوصف |
| --- | --- |
| [HatchBrush(int hatchstyle, Color foreColor)](#HatchBrush-int-com.aspose.drawing.Color-) | ينشئ نسخة جديدة من الفئة [HatchBrush](../../com.aspose.drawing.drawing2d/hatchbrush) باستخدام تعداد `HatchStyle`([.getHatchStyle](../../null/\#getHatchStyle)) المحدد ولون أمامي. |
| [HatchBrush(int hatchstyle, Color foreColor, Color backColor)](#HatchBrush-int-com.aspose.drawing.Color-com.aspose.drawing.Color-) | ينشئ نسخة جديدة من الفئة [HatchBrush](../../com.aspose.drawing.drawing2d/hatchbrush) باستخدام تعداد `HatchStyle`([.getHatchStyle](../../null/\#getHatchStyle)) المحدد، ولون أمامي، ولون خلفي. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [getHatchStyle()](#getHatchStyle--) | يحصل على نمط التظليل لهذا الكائن [HatchBrush](../../com.aspose.drawing.drawing2d/hatchbrush). |
| [getForegroundColor()](#getForegroundColor--) | يحصل على لون خطوط التظليل التي ترسمها هذه الكائن [HatchBrush](../../com.aspose.drawing.drawing2d/hatchbrush). |
| [getBackgroundColor()](#getBackgroundColor--) | يحصل على لون الفراغات بين خطوط التظليل التي ترسمها هذه الكائن [HatchBrush](../../com.aspose.drawing.drawing2d/hatchbrush). |
| [deepClone()](#deepClone--) | ينشئ نسخة مطابقة تمامًا من هذا الكائن [HatchBrush](../../com.aspose.drawing.drawing2d/hatchbrush). |
### HatchBrush(int hatchstyle, Color foreColor) {#HatchBrush-int-com.aspose.drawing.Color-}
```
public HatchBrush(int hatchstyle, Color foreColor)
```


ينشئ نسخة جديدة من الفئة [HatchBrush](../../com.aspose.drawing.drawing2d/hatchbrush) باستخدام تعداد `HatchStyle`([.getHatchStyle](../../null/\#getHatchStyle)) المحدد ولون أمامي.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| hatchstyle | int | إحدى قيم `HatchStyle`([.getHatchStyle](../../null/\#getHatchStyle)) التي تمثل النمط المرسوم بواسطة هذا الكائن [HatchBrush](../../com.aspose.drawing.drawing2d/hatchbrush). |
| foreColor | [Color](../../com.aspose.drawing/color) | الهيكل [Color](../../com.aspose.drawing/color) الذي يمثل لون الخطوط التي ترسمها هذه الكائن [HatchBrush](../../com.aspose.drawing.drawing2d/hatchbrush). |

### HatchBrush(int hatchstyle, Color foreColor, Color backColor) {#HatchBrush-int-com.aspose.drawing.Color-com.aspose.drawing.Color-}
```
public HatchBrush(int hatchstyle, Color foreColor, Color backColor)
```


ينشئ نسخة جديدة من الفئة [HatchBrush](../../com.aspose.drawing.drawing2d/hatchbrush) باستخدام تعداد `HatchStyle`([.getHatchStyle](../../null/\#getHatchStyle)) المحدد، ولون أمامي، ولون خلفي.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| hatchstyle | int | إحدى قيم `HatchStyle`([.getHatchStyle](../../null/\#getHatchStyle)) التي تمثل النمط المرسوم بواسطة هذا الكائن [HatchBrush](../../com.aspose.drawing.drawing2d/hatchbrush). |
| foreColor | [Color](../../com.aspose.drawing/color) | الهيكل [Color](../../com.aspose.drawing/color) الذي يمثل لون الخطوط التي ترسمها هذه الكائن [HatchBrush](../../com.aspose.drawing.drawing2d/hatchbrush). |
| backColor | [Color](../../com.aspose.drawing/color) | الهيكل [Color](../../com.aspose.drawing/color) الذي يمثل لون الفراغات بين الخطوط التي ترسمها هذه الكائن [HatchBrush](../../com.aspose.drawing.drawing2d/hatchbrush). |

### getHatchStyle() {#getHatchStyle--}
```
public int getHatchStyle()
```


يحصل على نمط التظليل لهذا الكائن [HatchBrush](../../com.aspose.drawing.drawing2d/hatchbrush).

**Returns:**
int - نمط التظليل لهذا الكائن [HatchBrush](../../com.aspose.drawing.drawing2d/hatchbrush).
### getForegroundColor() {#getForegroundColor--}
```
public Color getForegroundColor()
```


يحصل على لون خطوط التظليل التي ترسمها هذه الكائن [HatchBrush](../../com.aspose.drawing.drawing2d/hatchbrush).

**Returns:**
[Color](../../com.aspose.drawing/color) - the color of hatch lines drawn by this [HatchBrush](../../com.aspose.drawing.drawing2d/hatchbrush) object.
### getBackgroundColor() {#getBackgroundColor--}
```
public Color getBackgroundColor()
```


يحصل على لون الفراغات بين خطوط التظليل التي ترسمها هذه الكائن [HatchBrush](../../com.aspose.drawing.drawing2d/hatchbrush).

**Returns:**
[Color](../../com.aspose.drawing/color) - the color of spaces between the hatch lines drawn by this [HatchBrush](../../com.aspose.drawing.drawing2d/hatchbrush) object.
### deepClone() {#deepClone--}
```
public Object deepClone()
```


ينشئ نسخة مطابقة تمامًا من هذا الكائن [HatchBrush](../../com.aspose.drawing.drawing2d/hatchbrush).

**Returns:**
java.lang.Object - الكائن [HatchBrush](../../com.aspose.drawing.drawing2d/hatchbrush) الذي تنشئه هذه الطريقة، محولًا إلى كائن.
