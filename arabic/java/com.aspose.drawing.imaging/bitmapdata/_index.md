---
title: "BitmapData"
second_title: "مرجع واجهة برمجة تطبيقات Aspose.Drawing for Java"
description: "يحدد سمات صورة bitmap."
type: docs
weight: 10
url: /ar/java/com.aspose.drawing.imaging/bitmapdata/
---
**Inheritance:**
java.lang.Object
```
public final class BitmapData
```

يحدد خصائص صورة bitmap. تُستخدم الفئة [BitmapData](../../com.aspose.drawing.imaging/bitmapdata) بواسطة طريقتي `E:Bitmap.LockBits` و `M:Bitmap.UnlockBits(BitmapData)` في فئة [Bitmap](../../com.aspose.drawing/bitmap). غير قابلة للوراثة.
## المنشئات

| المنشئ | الوصف |
| --- | --- |
| [BitmapData()](#BitmapData--) |  |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [getWidth()](#getWidth--) | يحصل على عرض البكسل لكائن [Bitmap](../../com.aspose.drawing/bitmap) object. |
| [setWidth(int value)](#setWidth-int-) | يضبط عرض البكسل لكائن [Bitmap](../../com.aspose.drawing/bitmap) object. |
| [getHeight()](#getHeight--) | يحصل على ارتفاع البكسل لكائن [Bitmap](../../com.aspose.drawing/bitmap) object. |
| [setHeight(int value)](#setHeight-int-) | يضبط ارتفاع البكسل لكائن [Bitmap](../../com.aspose.drawing/bitmap) object. |
| [getStride()](#getStride--) | يحصل على عرض الخطوة (المعروف أيضًا باسم عرض الفحص) لكائن [Bitmap](../../com.aspose.drawing/bitmap) object. |
| [setStride(int value)](#setStride-int-) | يضبط عرض الخطوة (المعروف أيضًا باسم عرض الفحص) لكائن [Bitmap](../../com.aspose.drawing/bitmap) object. |
| [getPixelFormat()](#getPixelFormat--) | يحصل على تنسيق معلومات البكسل في كائن [Bitmap](../../com.aspose.drawing/bitmap) الذي أعاد هذا الكائن [BitmapData](../../com.aspose.drawing.imaging/bitmapdata) object. |
| [setPixelFormat(int value)](#setPixelFormat-int-) | يضبط تنسيق معلومات البكسل في كائن [Bitmap](../../com.aspose.drawing/bitmap) الذي أعاد هذا الكائن [BitmapData](../../com.aspose.drawing.imaging/bitmapdata) object. |
| [getScan0()](#getScan0--) | يحصل على عنوان أول بيانات بكسل في الـ bitmap. |
| [setScan0(int[] value)](#setScan0-int---) | يضبط عنوان أول بيانات بكسل في الـ bitmap. |
### BitmapData() {#BitmapData--}
```
public BitmapData()
```


### getWidth() {#getWidth--}
```
public int getWidth()
```


يحصل على عرض البكسل لكائن [Bitmap](../../com.aspose.drawing/bitmap) object. يمكن اعتبار ذلك أيضًا عدد البكسلات في سطر فحص واحد.

**Returns:**
int - عرض البكسل لكائن [Bitmap](../../com.aspose.drawing/bitmap) object.
### setWidth(int value) {#setWidth-int-}
```
public void setWidth(int value)
```


يضبط عرض البكسل لكائن [Bitmap](../../com.aspose.drawing/bitmap) object. يمكن اعتبار ذلك أيضًا عدد البكسلات في سطر فحص واحد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | int | عرض البكسل لكائن [Bitmap](../../com.aspose.drawing/bitmap) object. |

### getHeight() {#getHeight--}
```
public int getHeight()
```


يحصل على ارتفاع البكسل لكائن [Bitmap](../../com.aspose.drawing/bitmap) object. يُشار إليه أحيانًا أيضًا كعدد سطور الفحص.

**Returns:**
int - ارتفاع البكسل لكائن [Bitmap](../../com.aspose.drawing/bitmap) object.
### setHeight(int value) {#setHeight-int-}
```
public void setHeight(int value)
```


يضبط ارتفاع البكسل لكائن [Bitmap](../../com.aspose.drawing/bitmap) object. يُشار إليه أحيانًا أيضًا كعدد سطور الفحص.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | int | ارتفاع البكسل لكائن [Bitmap](../../com.aspose.drawing/bitmap) object. |

### getStride() {#getStride--}
```
public int getStride()
```


يحصل على عرض الخطوة (المعروف أيضًا باسم عرض الفحص) لكائن [Bitmap](../../com.aspose.drawing/bitmap) object.

**Returns:**
int - عرض الخطوة، بالبايت، لكائن [Bitmap](../../com.aspose.drawing/bitmap) object.
### setStride(int value) {#setStride-int-}
```
public void setStride(int value)
```


يضبط عرض الخطوة (المعروف أيضًا باسم عرض الفحص) لكائن [Bitmap](../../com.aspose.drawing/bitmap) object.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | int | عرض الخطوة (المعروف أيضًا باسم عرض المسح) لكائن [Bitmap](../../com.aspose.drawing/bitmap). |

### getPixelFormat() {#getPixelFormat--}
```
public int getPixelFormat()
```


يحصل على تنسيق معلومات البكسل في كائن [Bitmap](../../com.aspose.drawing/bitmap) الذي أعاد هذا الكائن [BitmapData](../../com.aspose.drawing.imaging/bitmapdata) object.

**Returns:**
int - `PixelFormat`([.getPixelFormat](../../null/\#getPixelFormat)/[.setPixelFormat(int)](../../null/\#setPixelFormat-int-)) الذي يحدد تنسيق معلومات البكسل في كائن [Bitmap](../../com.aspose.drawing/bitmap) المرتبط.
### setPixelFormat(int value) {#setPixelFormat-int-}
```
public void setPixelFormat(int value)
```


يضبط تنسيق معلومات البكسل في كائن [Bitmap](../../com.aspose.drawing/bitmap) الذي أعاد هذا الكائن [BitmapData](../../com.aspose.drawing.imaging/bitmapdata) object.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | int | تنسيق معلومات البكسل في كائن [Bitmap](../../com.aspose.drawing/bitmap) الذي أعاد هذا الكائن [BitmapData](../../com.aspose.drawing.imaging/bitmapdata). |

### getScan0() {#getScan0--}
```
public int[] getScan0()
```


يحصل على عنوان بيانات البكسل الأولى في الصورة النقطية. يمكن اعتبار ذلك أيضًا كخط المسح الأول في الصورة النقطية.

**Returns:**
int[] - عنوان بيانات البكسل الأولى في الصورة النقطية.
### setScan0(int[] value) {#setScan0-int---}
```
public void setScan0(int[] value)
```


يضبط عنوان بيانات البكسل الأولى في الصورة النقطية. يمكن اعتبار ذلك أيضًا كخط المسح الأول في الصورة النقطية.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | int[] | عنوان بيانات البكسل الأولى في الصورة النقطية. |

