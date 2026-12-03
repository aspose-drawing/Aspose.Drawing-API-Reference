---
title: "Icon"
second_title: "مرجع واجهة برمجة تطبيقات Aspose.Drawing for Java"
description: "يمثل أيقونة Windows وهي صورة نقطية صغيرة تُستخدم لتمثيل كائن."
type: docs
weight: 29
url: /ar/java/com.aspose.drawing/icon/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.ICloneable, com.aspose.ms.System.IDisposable
```
public final class Icon implements System.ICloneable, System.IDisposable
```

يمثل أيقونة Windows، وهي صورة نقطية صغيرة تُستخدم لتمثيل كائن. يمكن اعتبار الأيقونات كصور نقطية شفافة، على الرغم من أن حجمها يحدده النظام.
## المنشئات

| المنشئ | الوصف |
| --- | --- |
| [Icon(String fileName)](#Icon-java.lang.String-) | يُنشئ مثيلاً جديداً من الفئة [Icon](../../com.aspose.drawing/icon) من اسم الملف المحدد. |
| [Icon(InputStream stream)](#Icon-java.io.InputStream-) | يُنشئ مثيلاً جديداً من الفئة [Icon](../../com.aspose.drawing/icon) من تدفق البيانات المحدد. |
| [Icon(String fileName, Size size)](#Icon-java.lang.String-com.aspose.drawing.Size-) | يُنشئ مثيلاً جديداً من الفئة [Icon](../../com.aspose.drawing/icon) بالحجم المحدد من الملف المحدد. |
| [Icon(Icon original, Size size)](#Icon-com.aspose.drawing.Icon-com.aspose.drawing.Size-) | يُنشئ مثيلاً جديداً من الفئة [Icon](../../com.aspose.drawing/icon) ويحاول العثور على نسخة من الأيقونة تتطابق مع الحجم المطلوب. |
| [Icon(Object type, String resource)](#Icon-java.lang.Object-java.lang.String-) | يُنشئ مثيلاً جديداً من الفئة [Icon](../../com.aspose.drawing/icon) من مورد في التجميع المحدد. |
| [Icon(InputStream stream, Size size)](#Icon-java.io.InputStream-com.aspose.drawing.Size-) | يُنشئ مثيلاً جديداً من الفئة [Icon](../../com.aspose.drawing/icon) بالحجم المحدد من التدفق المحدد. |
| [Icon(String fileName, int width, int height)](#Icon-java.lang.String-int-int-) | يُنشئ مثيلاً جديداً من الفئة [Icon](../../com.aspose.drawing/icon) بالعرض والارتفاع المحددين من الملف المحدد. |
| [Icon(Icon original, int width, int height)](#Icon-com.aspose.drawing.Icon-int-int-) | يُنشئ مثيلاً جديداً من الفئة [Icon](../../com.aspose.drawing/icon) ويحاول العثور على نسخة من الأيقونة تتطابق مع الحجم المطلوب.. |
| [Icon(InputStream stream, int width, int height)](#Icon-java.io.InputStream-int-int-) | يُنشئ مثيلاً جديداً من الفئة [Icon](../../com.aspose.drawing/icon) من تدفق البيانات المحدد وبالعرض والارتفاع المحددين. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [getHandle()](#getHandle--) | يحصل على المقابض لهذا [Icon](../../com.aspose.drawing/icon). |
| [getHeight()](#getHeight--) | يحصل على ارتفاع هذا [Icon](../../com.aspose.drawing/icon). |
| [getSize()](#getSize--) | يحصل على حجم هذا [Icon](../../com.aspose.drawing/icon). |
| [getWidth()](#getWidth--) | يحصل على عرض هذا [Icon](../../com.aspose.drawing/icon). |
| [extractAssociatedIcon(String filePath)](#extractAssociatedIcon-java.lang.String-) | يرجع تمثيل أيقونة لصورة موجودة في الملف المحدد. |
| [fromHandle(byte[] handle)](#fromHandle-byte---) | ينشئ [Icon](../../com.aspose.drawing/icon) من نوع GDI+ من مقبض Windows المحدد للأيقونة (HICON). |
| [deepClone()](#deepClone--) | ينسخ الـ [Icon](../../com.aspose.drawing/icon)، مكونًا صورة مكررة. |
| [dispose()](#dispose--) | ينفّذ مهامًا معرفة من قبل التطبيق مرتبطة بتحرير أو إطلاق أو إعادة ضبط الموارد غير المُدارة. |
| [save(OutputStream outputStream)](#save-java.io.OutputStream-) | يحفظ هذا [Icon](../../com.aspose.drawing/icon) إلى java.io.InputStream المحدد للإخراج. |
| [toBitmap()](#toBitmap--) | يحوّل هذا [Icon](../../com.aspose.drawing/icon) إلى [Bitmap](../../com.aspose.drawing/bitmap) من نوع GDI+. |
| [toString()](#toString--) | يحصل على سلسلة قابلة للقراءة تصف الـ [Icon](../../com.aspose.drawing/icon). |
### Icon(String fileName) {#Icon-java.lang.String-}
```
public Icon(String fileName)
```


يُنشئ مثيلاً جديداً من الفئة [Icon](../../com.aspose.drawing/icon) من اسم الملف المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| fileName | java.lang.String | الملف الذي سيتم تحميل الـ [Icon](../../com.aspose.drawing/icon) منه. |

### Icon(InputStream stream) {#Icon-java.io.InputStream-}
```
public Icon(InputStream stream)
```


يُنشئ مثيلاً جديداً من الفئة [Icon](../../com.aspose.drawing/icon) من تدفق البيانات المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| stream | java.io.InputStream | دفق البيانات الذي سيتم تحميل الـ [Icon](../../com.aspose.drawing/icon) منه. |

### Icon(String fileName, Size size) {#Icon-java.lang.String-com.aspose.drawing.Size-}
```
public Icon(String fileName, Size size)
```


يُنشئ مثيلاً جديداً من الفئة [Icon](../../com.aspose.drawing/icon) بالحجم المحدد من الملف المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| fileName | java.lang.String | اسم ومسار الملف الذي يحتوي على بيانات الأيقونة. |
| size | [Size](../../com.aspose.drawing/size) | الحجم المطلوب للأيقونة. |

### Icon(Icon original, Size size) {#Icon-com.aspose.drawing.Icon-com.aspose.drawing.Size-}
```
public Icon(Icon original, Size size)
```


يُنشئ مثيلاً جديداً من الفئة [Icon](../../com.aspose.drawing/icon) ويحاول العثور على نسخة من الأيقونة تتطابق مع الحجم المطلوب.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| original | [Icon](../../com.aspose.drawing/icon) | الـ [Icon](../../com.aspose.drawing/icon) الذي سيتم تحميل الأيقونة ذات الحجم الجديد منه. |
| size | [Size](../../com.aspose.drawing/size) | هيكل `Size`([.getSize](../../null/\#getSize)) يحدد الارتفاع والعرض للـ [Icon](../../com.aspose.drawing/icon) الجديد. |

### Icon(Object type, String resource) {#Icon-java.lang.Object-java.lang.String-}
```
public Icon(Object type, String resource)
```


يُنشئ مثيلاً جديداً من الفئة [Icon](../../com.aspose.drawing/icon) من مورد في التجميع المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| النوع | java.lang.Object | نوع يحدد التجميع الذي يُبحث فيه عن المورد. |
| مورد | java.lang.String | اسم المورد للتحميل. |

### Icon(InputStream stream, Size size) {#Icon-java.io.InputStream-com.aspose.drawing.Size-}
```
public Icon(InputStream stream, Size size)
```


يُنشئ مثيلاً جديداً من الفئة [Icon](../../com.aspose.drawing/icon) بالحجم المحدد من التدفق المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| تدفق | java.io.InputStream | الدفق الذي يحتوي على بيانات الأيقونة. |
| size | [Size](../../com.aspose.drawing/size) | الحجم المطلوب للأيقونة. |

### Icon(String fileName, int width, int height) {#Icon-java.lang.String-int-int-}
```
public Icon(String fileName, int width, int height)
```


يُنشئ مثيلاً جديداً من الفئة [Icon](../../com.aspose.drawing/icon) بالعرض والارتفاع المحددين من الملف المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| fileName | java.lang.String | اسم ومسار الملف الذي يحتوي على بيانات الـ [Icon](../../com.aspose.drawing/icon). |
| width | int | العرض المطلوب للـ [Icon](../../com.aspose.drawing/icon). |
| height | int | الارتفاع المطلوب للـ [Icon](../../com.aspose.drawing/icon). |

### Icon(Icon original, int width, int height) {#Icon-com.aspose.drawing.Icon-int-int-}
```
public Icon(Icon original, int width, int height)
```


يُنشئ مثيلاً جديداً من الفئة [Icon](../../com.aspose.drawing/icon) ويحاول العثور على نسخة من الأيقونة تتطابق مع الحجم المطلوب..

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| original | [Icon](../../com.aspose.drawing/icon) | الأيقونة التي سيتم تحميل الحجم المختلف منها. |
| العرض | int | عرض الأيقونة الجديدة. |
| الارتفاع | int | ارتفاع الأيقونة الجديدة. |

### Icon(InputStream stream, int width, int height) {#Icon-java.io.InputStream-int-int-}
```
public Icon(InputStream stream, int width, int height)
```


يُنشئ مثيلاً جديداً من الفئة [Icon](../../com.aspose.drawing/icon) من تدفق البيانات المحدد وبالعرض والارتفاع المحددين.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| تدفق | java.io.InputStream | دفق البيانات الذي سيتم تحميل الأيقونة منه. |
| العرض | int | العرض، بوحدات البكسل، للأيقونة. |
| الارتفاع | int | الارتفاع، بوحدات البكسل، للأيقونة. |

### getHandle() {#getHandle--}
```
public System.IntPtr getHandle()
```


يحصل على المقبض لهذا [Icon](../../com.aspose.drawing/icon). هذا ليس نسخة من المقبض؛ لا تقم بتحريره.

القيمة: مقبض Windows للأيقونة.

**Returns:**
com.aspose.ms.System.IntPtr
### getHeight() {#getHeight--}
```
public int getHeight()
```


يحصل على ارتفاع هذا [Icon](../../com.aspose.drawing/icon).

القيمة: ارتفاع هذا [Icon](../../com.aspose.drawing/icon).

**Returns:**
int
### getSize() {#getSize--}
```
public Size getSize()
```


يحصل على حجم هذا [Icon](../../com.aspose.drawing/icon).

القيمة: بنية `Size`([.getSize](../../null/\#getSize)) التي تحدد العرض والارتفاع لهذا [Icon](../../com.aspose.drawing/icon).

**Returns:**
[Size](../../com.aspose.drawing/size)
### getWidth() {#getWidth--}
```
public int getWidth()
```


يحصل على عرض هذا [Icon](../../com.aspose.drawing/icon).

القيمة: عرض هذا [Icon](../../com.aspose.drawing/icon).

**Returns:**
int
### extractAssociatedIcon(String filePath) {#extractAssociatedIcon-java.lang.String-}
```
public static Icon extractAssociatedIcon(String filePath)
```


يرجع تمثيل أيقونة لصورة موجودة في الملف المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| filePath | java.lang.String | المسار إلى الملف الذي يحتوي على صورة. |

**Returns:**
[Icon](../../com.aspose.drawing/icon) - The [Icon](../../com.aspose.drawing/icon) representation of the image that is contained in the specified file.
### fromHandle(byte[] handle) {#fromHandle-byte---}
```
public static Icon fromHandle(byte[] handle)
```


ينشئ [Icon](../../com.aspose.drawing/icon) من نوع GDI+ من مقبض Windows المحدد للأيقونة (HICON).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| handle | byte[] | مقبض Windows إلى أيقونة. |

**Returns:**
[Icon](../../com.aspose.drawing/icon) - The [Icon](../../com.aspose.drawing/icon) this method creates.
### deepClone() {#deepClone--}
```
public Object deepClone()
```


ينسخ الـ [Icon](../../com.aspose.drawing/icon)، مكونًا صورة مكررة.

**Returns:**
java.lang.Object - كائن يمكن تحويله إلى [Icon](../../com.aspose.drawing/icon).
### dispose() {#dispose--}
```
public void dispose()
```


ينفّذ مهامًا معرفة من قبل التطبيق مرتبطة بتحرير أو إطلاق أو إعادة ضبط الموارد غير المُدارة.

### save(OutputStream outputStream) {#save-java.io.OutputStream-}
```
public void save(OutputStream outputStream)
```


يحفظ هذا [Icon](../../com.aspose.drawing/icon) إلى java.io.InputStream المحدد للإخراج.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| outputStream | java.io.OutputStream | java.io.InputStream للحفظ إليه. |

### toBitmap() {#toBitmap--}
```
public Bitmap toBitmap()
```


يحوّل هذا [Icon](../../com.aspose.drawing/icon) إلى [Bitmap](../../com.aspose.drawing/bitmap) من نوع GDI+.

**Returns:**
[Bitmap](../../com.aspose.drawing/bitmap) - A [Bitmap](../../com.aspose.drawing/bitmap) that represents the converted [Icon](../../com.aspose.drawing/icon).
### toString() {#toString--}
```
public String toString()
```


يحصل على سلسلة قابلة للقراءة تصف الـ [Icon](../../com.aspose.drawing/icon).

**Returns:**
java.lang.String - سلسلة تصف [Icon](../../com.aspose.drawing/icon).
