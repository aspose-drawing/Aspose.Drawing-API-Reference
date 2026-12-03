---
title: "Metafile"
second_title: "مرجع واجهة برمجة تطبيقات Aspose.Drawing for Java"
description: "يعرف ملف ميتا رسومي."
type: docs
weight: 30
url: /ar/java/com.aspose.drawing.imaging/metafile/
---
**Inheritance:**
java.lang.Object, [com.aspose.drawing.Image](../../com.aspose.drawing/image)
```
public final class Metafile extends Image
```

يحدد ملف ميتا رسومي. يحتوي ملف الميتا على سجلات تصف تسلسل عمليات الرسوم التي يمكن تسجيلها (إنشاؤها) وتشغيلها مرة أخرى (عرضها). هذه الفئة غير قابلة للوراثة.
## المنشئات

| المنشئ | الوصف |
| --- | --- |
| [Metafile(byte[] henhmetafile, boolean deleteEmf)](#Metafile-byte---boolean-) | ينشئ مثيلاً جديداً من الفئة [Metafile](../../com.aspose.drawing.imaging/metafile) باستخدام المقابض المحددة. |
| [Metafile(byte[] referenceHdc, int emfType)](#Metafile-byte---int-) | ينشئ مثيلاً جديداً من الفئة [Metafile](../../com.aspose.drawing.imaging/metafile) باستخدام المقابض المحددة لسياق الجهاز وعداد [EmfType](../../com.aspose.drawing.imaging/emftype) الذي يحدد تنسيق الـ [Metafile](../../com.aspose.drawing.imaging/metafile). |
| [Metafile(String filename)](#Metafile-java.lang.String-) | ينشئ مثيلاً جديداً من الفئة [Metafile](../../com.aspose.drawing.imaging/metafile) باستخدام اسم الملف المحدد. |
| [Metafile(String filename, byte[] referenceHdc)](#Metafile-java.lang.String-byte---) | ينشئ مثيلاً جديداً من الفئة [Metafile](../../com.aspose.drawing.imaging/metafile) باستخدام اسم الملف المحدد. |
| [Metafile(InputStream stream)](#Metafile-java.io.InputStream-) | ينشئ مثيلاً جديداً من الفئة [Metafile](../../com.aspose.drawing.imaging/metafile) باستخدام تدفق البيانات المحدد. |
| [Metafile(InputStream stream, byte[] referenceHdc)](#Metafile-java.io.InputStream-byte---) | ينشئ مثيلاً جديداً من الفئة [Metafile](../../com.aspose.drawing.imaging/metafile) باستخدام تدفق البيانات المحدد ومقابض ويندوز لسياق الجهاز. |
| [Metafile(System.IO.Stream stream, int type)](#Metafile-com.aspose.ms.System.IO.Stream-int-) | ينشئ مثيلاً جديداً من الفئة [Metafile](../../com.aspose.drawing.imaging/metafile) باستخدام تدفق البيانات المحدد ومقابض ويندوز لسياق الجهاز. |
| [Metafile(InputStream stream, byte[] referenceHdc, int type)](#Metafile-java.io.InputStream-byte---int-) | يُنشئ مثيلًا جديدًا من الفئة [Metafile](../../com.aspose.drawing.imaging/metafile) من تدفق البيانات المحدد، ومقبض Windows لسياق الجهاز، وتعداد [EmfType](../../com.aspose.drawing.imaging/emftype) يحدد تنسيق الـ [Metafile](../../com.aspose.drawing.imaging/metafile). |
| [Metafile(InputStream stream, byte[] referenceHdc, RectangleF frameRect, int frameUnit, int type)](#Metafile-java.io.InputStream-byte---com.aspose.drawing.RectangleF-int-int-) | يُنشئ مثيلًا جديدًا من الفئة [Metafile](../../com.aspose.drawing.imaging/metafile) من تدفق البيانات المحدد، ومقبض Windows لسياق الجهاز، وتعداد [EmfType](../../com.aspose.drawing.imaging/emftype) يحدد تنسيق الـ [Metafile](../../com.aspose.drawing.imaging/metafile). |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [getWidth()](#getWidth--) | يحصل على عرض هذا الـ [Metafile](../../com.aspose.drawing.imaging/metafile) بالبكسل. |
| [getHeight()](#getHeight--) | يحصل على ارتفاع هذا الـ [Metafile](../../com.aspose.drawing.imaging/metafile) بالبكسل. |
| [getRawFormat()](#getRawFormat--) | يحصل على تنسيق الملف لهذا الـ [Image](../../com.aspose.drawing/image). |
| [getPixelFormat()](#getPixelFormat--) | يحصل على تنسيق البكسل لهذا الـ [Image](../../com.aspose.drawing/image). |
| [getPalette()](#getPalette--) | يحصل أو يضبط لوحة الألوان المستخدمة لهذا الـ [Image](../../com.aspose.drawing/image). |
| [setPalette(ColorPalette value)](#setPalette-com.aspose.drawing.imaging.ColorPalette-) | يحصل أو يضبط لوحة الألوان المستخدمة لهذا الـ [Image](../../com.aspose.drawing/image). |
| [getFrameDimensionsList()](#getFrameDimensionsList--) | يحصل على مصفوفة من GUIDs تمثل أبعاد الإطارات داخل هذا الـ [Image](../../com.aspose.drawing/image). |
| [getPropertyIdList()](#getPropertyIdList--) | يحصل على معرفات عناصر الخاصية المخزنة في هذا الـ [Image](../../com.aspose.drawing/image). |
| [getPropertyItems()](#getPropertyItems--) | يحصل على جميع عناصر الخاصية (قطع من البيانات الوصفية) المخزنة في هذا الـ [Image](../../com.aspose.drawing/image). |
| [getMetafileHeader(InputStream stream)](#getMetafileHeader-java.io.InputStream-) | يرجع الـ [MetafileHeader](../../com.aspose.drawing.imaging/metafileheader) المرتبط بالـ [Metafile](../../com.aspose.drawing.imaging/metafile) المحدد. |
| [getMetafileHeader(String fileName)](#getMetafileHeader-java.lang.String-) | يرجع الـ [MetafileHeader](../../com.aspose.drawing.imaging/metafileheader) المرتبط بالـ [Metafile](../../com.aspose.drawing.imaging/metafile) المحدد. |
| [rotateFlip(int rotateFlipType)](#rotateFlip-int-) | تقوم هذه الطريقة بتدوير أو عكس أو تدوير وعكس الـ [Image](../../com.aspose.drawing/image). |
| [getHenhmetafile()](#getHenhmetafile--) | يرجع مقبض Windows إلى الـ [Metafile](../../com.aspose.drawing.imaging/metafile) المحسن. |
| [playRecord(int recordType, int flags, int dataSize, byte[] dataArray)](#playRecord-int-int-int-byte---) | يشغّل سجل ميتافايل فردي. |
| [getMetafileHeader()](#getMetafileHeader--) | يرجع الـ [MetafileHeader](../../com.aspose.drawing.imaging/metafileheader) المرتبط بهذا الـ [Metafile](../../com.aspose.drawing.imaging/metafile). |
| [getPropertyItem(int propid)](#getPropertyItem-int-) | يحصل على عنصر الخاصية المحدد من هذا الـ [Image](../../com.aspose.drawing/image). |
| [removePropertyItem(int propid)](#removePropertyItem-int-) | يزيل عنصر الخاصية المحدد من هذا الـ [Image](../../com.aspose.drawing/image). |
| [setPropertyItem(PropertyItem propitem)](#setPropertyItem-com.aspose.drawing.imaging.PropertyItem-) | يخزن عنصر خاصية (قطعة من البيانات الوصفية) في هذا الـ [Image](../../com.aspose.drawing/image). |
### Metafile(byte[] henhmetafile, boolean deleteEmf) {#Metafile-byte---boolean-}
```
public Metafile(byte[] henhmetafile, boolean deleteEmf)
```


ينشئ مثيلاً جديداً من الفئة [Metafile](../../com.aspose.drawing.imaging/metafile) باستخدام المقابض المحددة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| henhmetafile | byte[] | مقبض إلى ميتافايل محسن. |
| deleteEmf | boolean | true لحذف مقبض الميتافايل المحسن عندما يتم حذف الـ [Metafile](../../com.aspose.drawing.imaging/metafile)؛ وإلا false. |

### Metafile(byte[] referenceHdc, int emfType) {#Metafile-byte---int-}
```
public Metafile(byte[] referenceHdc, int emfType)
```


ينشئ مثيلاً جديداً من الفئة [Metafile](../../com.aspose.drawing.imaging/metafile) باستخدام المقابض المحددة لسياق الجهاز وعداد [EmfType](../../com.aspose.drawing.imaging/emftype) الذي يحدد تنسيق الـ [Metafile](../../com.aspose.drawing.imaging/metafile).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| referenceHdc | byte[] | المقبض إلى سياق الجهاز. |
| emfType | int | تعداد [EmfType](../../com.aspose.drawing.imaging/emftype) يحدد تنسيق الـ [Metafile](../../com.aspose.drawing.imaging/metafile). |

### Metafile(String filename) {#Metafile-java.lang.String-}
```
public Metafile(String filename)
```


ينشئ مثيلاً جديداً من الفئة [Metafile](../../com.aspose.drawing.imaging/metafile) باستخدام اسم الملف المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| filename | java.lang.String | سلسلة تمثل اسم الملف الذي يُنشأ منه الـ [Metafile](../../com.aspose.drawing.imaging/metafile) الجديد. |

### Metafile(String filename, byte[] referenceHdc) {#Metafile-java.lang.String-byte---}
```
public Metafile(String filename, byte[] referenceHdc)
```


ينشئ مثيلاً جديداً من الفئة [Metafile](../../com.aspose.drawing.imaging/metafile) باستخدام اسم الملف المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| filename | java.lang.String | سلسلة تمثل اسم الملف الذي يُنشأ منه الـ [Metafile](../../com.aspose.drawing.imaging/metafile) الجديد. |
| referenceHdc | byte[] | مقبض Windows إلى سياق الجهاز. |

### Metafile(InputStream stream) {#Metafile-java.io.InputStream-}
```
public Metafile(InputStream stream)
```


ينشئ مثيلاً جديداً من الفئة [Metafile](../../com.aspose.drawing.imaging/metafile) باستخدام تدفق البيانات المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| stream | java.io.InputStream | دفق الإدخال الذي يتم منه إنشاء ملف [Metafile](../../com.aspose.drawing.imaging/metafile) الجديد. |

### Metafile(InputStream stream, byte[] referenceHdc) {#Metafile-java.io.InputStream-byte---}
```
public Metafile(InputStream stream, byte[] referenceHdc)
```


يفعل تهيئة نسخة جديدة من فئة [Metafile](../../com.aspose.drawing.imaging/metafile) من دفق البيانات المحدد ومقبض Windows لسياق الجهاز. />.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| stream | java.io.InputStream | دفق إدخال يحتوي على البيانات لهذا [Metafile](../../com.aspose.drawing.imaging/metafile). |
| referenceHdc | byte[] | مقبض Windows لسياق الجهاز لكائن [Metafile](../../com.aspose.drawing.imaging/metafile). |

### Metafile(System.IO.Stream stream, int type) {#Metafile-com.aspose.ms.System.IO.Stream-int-}
```
public Metafile(System.IO.Stream stream, int type)
```


يفعل تهيئة نسخة جديدة من فئة [Metafile](../../com.aspose.drawing.imaging/metafile) من دفق البيانات المحدد ومقبض Windows لسياق الجهاز. />.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream | دفق إدخال يحتوي على البيانات لهذا [Metafile](../../com.aspose.drawing.imaging/metafile). |
| النوع | int | يجب أن يكون int 1. |

### Metafile(InputStream stream, byte[] referenceHdc, int type) {#Metafile-java.io.InputStream-byte---int-}
```
public Metafile(InputStream stream, byte[] referenceHdc, int type)
```


يُنشئ مثيلًا جديدًا من الفئة [Metafile](../../com.aspose.drawing.imaging/metafile) من تدفق البيانات المحدد، ومقبض Windows لسياق الجهاز، وتعداد [EmfType](../../com.aspose.drawing.imaging/emftype) يحدد تنسيق الـ [Metafile](../../com.aspose.drawing.imaging/metafile).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| stream | java.io.InputStream | دفق إدخال يحتوي على البيانات لهذا [Metafile](../../com.aspose.drawing.imaging/metafile). |
| referenceHdc | byte[] | مقبض Windows إلى سياق الجهاز. |
| type | int | تعداد [EmfType](../../com.aspose.drawing.imaging/emftype) يحدد تنسيق الـ [Metafile](../../com.aspose.drawing.imaging/metafile). |

### Metafile(InputStream stream, byte[] referenceHdc, RectangleF frameRect, int frameUnit, int type) {#Metafile-java.io.InputStream-byte---com.aspose.drawing.RectangleF-int-int-}
```
public Metafile(InputStream stream, byte[] referenceHdc, RectangleF frameRect, int frameUnit, int type)
```


يُنشئ مثيلًا جديدًا من الفئة [Metafile](../../com.aspose.drawing.imaging/metafile) من تدفق البيانات المحدد، ومقبض Windows لسياق الجهاز، وتعداد [EmfType](../../com.aspose.drawing.imaging/emftype) يحدد تنسيق الـ [Metafile](../../com.aspose.drawing.imaging/metafile).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| stream | java.io.InputStream | دفق إدخال يحتوي على البيانات لهذا [Metafile](../../com.aspose.drawing.imaging/metafile). |
| referenceHdc | byte[] | مقبض Windows إلى سياق الجهاز. |
| frameRect | [RectangleF](../../com.aspose.drawing/rectanglef) | [Rectangle](../../com.aspose.drawing/rectangle) الذي يمثل المستطيل الذي يحد ملف [Metafile](../../com.aspose.drawing.imaging/metafile) الجديد. |
| frameUnit | int | [MetafileFrameUnit](../../com.aspose.drawing.imaging/metafileframeunit) الذي يحدد وحدة القياس لـ frameRect. |
| type | int | تعداد [EmfType](../../com.aspose.drawing.imaging/emftype) يحدد تنسيق الـ [Metafile](../../com.aspose.drawing.imaging/metafile). |

### getWidth() {#getWidth--}
```
public int getWidth()
```


يحصل على عرض هذا الـ [Metafile](../../com.aspose.drawing.imaging/metafile) بالبكسل.

**Returns:**
int
### getHeight() {#getHeight--}
```
public int getHeight()
```


يحصل على ارتفاع هذا الـ [Metafile](../../com.aspose.drawing.imaging/metafile) بالبكسل.

**Returns:**
int - الارتفاع، بوحدات البكسل، لهذا [Metafile](../../com.aspose.drawing.imaging/metafile).
### getRawFormat() {#getRawFormat--}
```
public ImageFormat getRawFormat()
```


يحصل على تنسيق الملف لهذا الـ [Image](../../com.aspose.drawing/image).

**Returns:**
[ImageFormat](../../com.aspose.drawing.imaging/imageformat) - The [ImageFormat](../../com.aspose.drawing.imaging/imageformat) that represents the file format of this [Image](../../com.aspose.drawing/image).
### getPixelFormat() {#getPixelFormat--}
```
public int getPixelFormat()
```


يحصل على تنسيق البكسل لهذا الـ [Image](../../com.aspose.drawing/image).

**Returns:**
int - `PixelFormat`([Image.getPixelFormat](../../com.aspose.drawing/image\\#getPixelFormat)) الذي يمثل تنسيق البكسل لهذا [Image](../../com.aspose.drawing/image).
### getPalette() {#getPalette--}
```
public ColorPalette getPalette()
```


يحصل أو يضبط لوحة الألوان المستخدمة لهذا الـ [Image](../../com.aspose.drawing/image).

**Returns:**
[ColorPalette](../../com.aspose.drawing.imaging/colorpalette) - A [ColorPalette](../../com.aspose.drawing.imaging/colorpalette) that represents the color palette used for this [Image](../../com.aspose.drawing/image).
### setPalette(ColorPalette value) {#setPalette-com.aspose.drawing.imaging.ColorPalette-}
```
public void setPalette(ColorPalette value)
```


يحصل أو يضبط لوحة الألوان المستخدمة لهذا الـ [Image](../../com.aspose.drawing/image).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | [ColorPalette](../../com.aspose.drawing.imaging/colorpalette) |  |

### getFrameDimensionsList() {#getFrameDimensionsList--}
```
public UUID[] getFrameDimensionsList()
```


يحصل على مصفوفة من GUIDs تمثل أبعاد الإطارات داخل هذا الـ [Image](../../com.aspose.drawing/image).

**Returns:**
java.util.UUID[] - مصفوفة من GUIDs التي تحدد أبعاد الإطارات داخل هذا [Image](../../com.aspose.drawing/image) من الأكثر أهمية إلى الأقل أهمية.
### getPropertyIdList() {#getPropertyIdList--}
```
public int[] getPropertyIdList()
```


يحصل على معرفات عناصر الخاصية المخزنة في هذا الـ [Image](../../com.aspose.drawing/image).

**Returns:**
int[] - مصفوفة من معرفات الخصائص، واحدة لكل عنصر خاصية مخزن في هذه الصورة.
### getPropertyItems() {#getPropertyItems--}
```
public PropertyItem[] getPropertyItems()
```


يحصل على جميع عناصر الخاصية (قطع من البيانات الوصفية) المخزنة في هذا الـ [Image](../../com.aspose.drawing/image).

**Returns:**
com.aspose.drawing.imaging.PropertyItem[] - مصفوفة من كائنات [PropertyItem](../../com.aspose.drawing.imaging/propertyitem)، واحدة لكل عنصر خاصية مخزن في الصورة.
### getMetafileHeader(InputStream stream) {#getMetafileHeader-java.io.InputStream-}
```
public static MetafileHeader getMetafileHeader(InputStream stream)
```


يرجع الـ [MetafileHeader](../../com.aspose.drawing.imaging/metafileheader) المرتبط بالـ [Metafile](../../com.aspose.drawing.imaging/metafile) المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| stream | java.io.InputStream | دفق إدخال يحتوي على [Metafile](../../com.aspose.drawing.imaging/metafile) الذي يتم استرجاع رأسه. |

**Returns:**
[MetafileHeader](../../com.aspose.drawing.imaging/metafileheader) - The [MetafileHeader](../../com.aspose.drawing.imaging/metafileheader) associated with the specified [Metafile](../../com.aspose.drawing.imaging/metafile).
### getMetafileHeader(String fileName) {#getMetafileHeader-java.lang.String-}
```
public static MetafileHeader getMetafileHeader(String fileName)
```


يرجع الـ [MetafileHeader](../../com.aspose.drawing.imaging/metafileheader) المرتبط بالـ [Metafile](../../com.aspose.drawing.imaging/metafile) المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| fileName | java.lang.String | سلسلة نصية تحتوي على اسم [Metafile](../../com.aspose.drawing.imaging/metafile) الذي يتم استرجاع رأسه. |

**Returns:**
[MetafileHeader](../../com.aspose.drawing.imaging/metafileheader) - The [MetafileHeader](../../com.aspose.drawing.imaging/metafileheader) associated with the specified [Metafile](../../com.aspose.drawing.imaging/metafile).
### rotateFlip(int rotateFlipType) {#rotateFlip-int-}
```
public void rotateFlip(int rotateFlipType)
```


تقوم هذه الطريقة بتدوير أو عكس أو تدوير وعكس الـ [Image](../../com.aspose.drawing/image).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rotateFlipType | int | عضو [RotateFlipType](../../com.aspose.drawing/rotatefliptype) الذي يحدد نوع الدوران والقلب لتطبيقه على الصورة. |

### getHenhmetafile() {#getHenhmetafile--}
```
public System.IntPtr getHenhmetafile()
```


يرجع مقبض Windows إلى الـ [Metafile](../../com.aspose.drawing.imaging/metafile) المحسن.

**Returns:**
com.aspose.ms.System.IntPtr - مقبض Windows لهذا [Metafile](../../com.aspose.drawing.imaging/metafile) المحسن.
### playRecord(int recordType, int flags, int dataSize, byte[] dataArray) {#playRecord-int-int-int-byte---}
```
public void playRecord(int recordType, int flags, int dataSize, byte[] dataArray)
```


يشغّل سجل ميتافايل فردي.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| recordType | int | عنصر من [EmfPlusRecordType](../../com.aspose.drawing.imaging/emfplusrecordtype) الذي يحدد نوع سجل ملف الميتا الذي يتم تشغيله. |
| flags | int | مجموعة من العلامات التي تحدد سمات السجل. |
| dataSize | int | عدد البايتات في بيانات السجل. |
| مصفوفة البيانات | byte[] | مصفوفة من البايتات التي تحتوي على بيانات السجل. |

### getMetafileHeader() {#getMetafileHeader--}
```
public MetafileHeader getMetafileHeader()
```


يرجع الـ [MetafileHeader](../../com.aspose.drawing.imaging/metafileheader) المرتبط بهذا الـ [Metafile](../../com.aspose.drawing.imaging/metafile).

**Returns:**
[MetafileHeader](../../com.aspose.drawing.imaging/metafileheader) - The [MetafileHeader](../../com.aspose.drawing.imaging/metafileheader) associated with this [Metafile](../../com.aspose.drawing.imaging/metafile).
### getPropertyItem(int propid) {#getPropertyItem-int-}
```
public PropertyItem getPropertyItem(int propid)
```


يحصل على عنصر الخاصية المحدد من هذا الـ [Image](../../com.aspose.drawing/image).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| معرف الخاصية | int | معرف عنصر الخاصية المراد الحصول عليه. |

**Returns:**
[PropertyItem](../../com.aspose.drawing.imaging/propertyitem) - The [PropertyItem](../../com.aspose.drawing.imaging/propertyitem) this method gets.
### removePropertyItem(int propid) {#removePropertyItem-int-}
```
public void removePropertyItem(int propid)
```


يزيل عنصر الخاصية المحدد من هذا الـ [Image](../../com.aspose.drawing/image).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| معرف الخاصية | int | معرف عنصر الخاصية المراد إزالته. |

### setPropertyItem(PropertyItem propitem) {#setPropertyItem-com.aspose.drawing.imaging.PropertyItem-}
```
public void setPropertyItem(PropertyItem propitem)
```


يخزن عنصر خاصية (قطعة من البيانات الوصفية) في هذا الـ [Image](../../com.aspose.drawing/image).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| propitem | [PropertyItem](../../com.aspose.drawing.imaging/propertyitem) | الـ [PropertyItem](../../com.aspose.drawing.imaging/propertyitem) لتخزينه. |

