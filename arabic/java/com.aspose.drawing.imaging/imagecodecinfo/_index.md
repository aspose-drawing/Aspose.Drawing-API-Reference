---
title: "ImageCodecInfo"
second_title: "مرجع واجهة برمجة تطبيقات Aspose.Drawing for Java"
description: "توفر الفئة الأعضاء التخزينية الضرورية والطرق لاسترجاع جميع المعلومات ذات الصلة حول مشفّرات ومفكّكات الصور المثبتة المسماة codecs."
type: docs
weight: 25
url: /ar/java/com.aspose.drawing.imaging/imagecodecinfo/
---
**Inheritance:**
java.lang.Object
```
public final class ImageCodecInfo
```

فئة [ImageCodecInfo](../../com.aspose.drawing.imaging/imagecodecinfo) توفر الأعضاء وطرق التخزين اللازمة لاسترجاع جميع المعلومات ذات الصلة حول مشفرات ومفككات الصور المثبتة (المعروفة باسم codecs). غير قابلة للوراثة.
## المنشئات

| المنشئ | الوصف |
| --- | --- |
| [ImageCodecInfo()](#ImageCodecInfo--) | ينشئ مثلاً جديداً من فئة [ImageCodecInfo](../../com.aspose.drawing.imaging/imagecodecinfo). |
| [ImageCodecInfo(UUID clsid, String codecName, String filenameExtension, String formatDescription, UUID formatID, String mimeType, int version)](#ImageCodecInfo-java.util.UUID-java.lang.String-java.lang.String-java.lang.String-java.util.UUID-java.lang.String-int-) |  |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [getClsid()](#getClsid--) | يحصل على بنية java.util.UUID تحتوي على GUID يحدد شفرة محددة. |
| [setClsid(UUID value)](#setClsid-java.util.UUID-) | يضبط بنية java.util.UUID تحتوي على GUID يحدد شفرة محددة. |
| [getFormatID()](#getFormatID--) | يحصل على بنية java.util.UUID تحتوي على GUID يحدد تنسيق الشفرة. |
| [setFormatID(UUID value)](#setFormatID-java.util.UUID-) | يضبط بنية java.util.UUID تحتوي على GUID يحدد تنسيق الشفرة. |
| [getCodecName()](#getCodecName--) | يحصل أو يضبط سلسلة تحتوي على اسم الشفرة. |
| [setCodecName(String value)](#setCodecName-java.lang.String-) | يحصل أو يضبط سلسلة تحتوي على اسم الشفرة. |
| [getFormatDescription()](#getFormatDescription--) | يحصل أو يضبط سلسلة تصف تنسيق ملف الشفرة. |
| [setFormatDescription(String value)](#setFormatDescription-java.lang.String-) | يحصل أو يضبط سلسلة تصف تنسيق ملف الشفرة. |
| [getFilenameExtension()](#getFilenameExtension--) | يحصل أو يضبط سلسلة تحتوي على امتداد(ات) اسم الملف المستخدمة في الشفرة. |
| [setFilenameExtension(String value)](#setFilenameExtension-java.lang.String-) | يحصل أو يضبط سلسلة تحتوي على امتداد(ات) اسم الملف المستخدمة في الشفرة. |
| [getMimeType()](#getMimeType--) | يحصل أو يضبط سلسلة تحتوي على نوع MIME (Multipurpose Internet Mail Extensions) للشفرة. |
| [setMimeType(String value)](#setMimeType-java.lang.String-) | يحصل أو يضبط سلسلة تحتوي على نوع MIME (Multipurpose Internet Mail Extensions) للشفرة. |
| [getVersion()](#getVersion--) | يحصل أو يضبط رقم إصدار الشفرة. |
| [setVersion(int value)](#setVersion-int-) | يحصل أو يضبط رقم إصدار الشفرة. |
| [getSignaturePatterns()](#getSignaturePatterns--) | يحصل أو يضبط مصفوفة ثنائية الأبعاد من البايتات تمثل توقيع الشفرة. |
| [setSignaturePatterns(byte[][] value)](#setSignaturePatterns-byte-----) | يحصل أو يضبط مصفوفة ثنائية الأبعاد من البايتات تمثل توقيع الشفرة. |
| [getSignatureMasks()](#getSignatureMasks--) | يحصل أو يضبط مصفوفة ثنائية الأبعاد من البايتات يمكن استخدامها كمرشح. |
| [setSignatureMasks(byte[][] value)](#setSignatureMasks-byte-----) | يحصل أو يضبط مصفوفة ثنائية الأبعاد من البايتات يمكن استخدامها كمرشح. |
| [getImageDecoders()](#getImageDecoders--) | يرجع مصفوفة من كائنات [ImageCodecInfo](../../com.aspose.drawing.imaging/imagecodecinfo) التي تحتوي على معلومات حول مفككات الصور المدمجة في GDI+. |
| [getImageEncoders()](#getImageEncoders--) | يرجع مصفوفة من كائنات [ImageCodecInfo](../../com.aspose.drawing.imaging/imagecodecinfo) التي تحتوي على معلومات حول مشفرات الصور المدمجة في GDI+. |
### ImageCodecInfo() {#ImageCodecInfo--}
```
public ImageCodecInfo()
```


ينشئ مثلاً جديداً من فئة [ImageCodecInfo](../../com.aspose.drawing.imaging/imagecodecinfo).

### ImageCodecInfo(UUID clsid, String codecName, String filenameExtension, String formatDescription, UUID formatID, String mimeType, int version) {#ImageCodecInfo-java.util.UUID-java.lang.String-java.lang.String-java.lang.String-java.util.UUID-java.lang.String-int-}
```
public ImageCodecInfo(UUID clsid, String codecName, String filenameExtension, String formatDescription, UUID formatID, String mimeType, int version)
```


**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| clsid | java.util.UUID |  |
| codecName | java.lang.String |  |
| filenameExtension | java.lang.String |  |
| formatDescription | java.lang.String |  |
| formatID | java.util.UUID |  |
| mimeType | java.lang.String |  |
| version | int |  |

### getClsid() {#getClsid--}
```
public UUID getClsid()
```


يحصل على بنية java.util.UUID تحتوي على GUID يحدد شفرة محددة.

**Returns:**
java.util.UUID - java.util.UUID
### setClsid(UUID value) {#setClsid-java.util.UUID-}
```
public void setClsid(UUID value)
```


يضبط بنية java.util.UUID تحتوي على GUID يحدد شفرة محددة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | java.util.UUID | java.util.UUID |

### getFormatID() {#getFormatID--}
```
public UUID getFormatID()
```


يحصل على بنية java.util.UUID تحتوي على GUID يحدد تنسيق الشفرة.

**Returns:**
java.util.UUID - java.util.UUID
### setFormatID(UUID value) {#setFormatID-java.util.UUID-}
```
public void setFormatID(UUID value)
```


يضبط بنية java.util.UUID تحتوي على GUID يحدد تنسيق الشفرة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | java.util.UUID | java.util.UUID |

### getCodecName() {#getCodecName--}
```
public String getCodecName()
```


يحصل أو يضبط سلسلة تحتوي على اسم الشفرة.

**Returns:**
java.lang.String
### setCodecName(String value) {#setCodecName-java.lang.String-}
```
public void setCodecName(String value)
```


يحصل أو يضبط سلسلة تحتوي على اسم الشفرة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | java.lang.String |  |

### getFormatDescription() {#getFormatDescription--}
```
public String getFormatDescription()
```


يحصل أو يضبط سلسلة تصف تنسيق ملف الشفرة.

**Returns:**
java.lang.String
### setFormatDescription(String value) {#setFormatDescription-java.lang.String-}
```
public void setFormatDescription(String value)
```


يحصل أو يضبط سلسلة تصف تنسيق ملف الشفرة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | java.lang.String |  |

### getFilenameExtension() {#getFilenameExtension--}
```
public String getFilenameExtension()
```


يحصل أو يعيّن السلسلة التي تحتوي على امتداد(ات) اسم الملف المستخدمة في الترميز. يتم فصل الامتدادات بفواصل منقوطة.

**Returns:**
java.lang.String
### setFilenameExtension(String value) {#setFilenameExtension-java.lang.String-}
```
public void setFilenameExtension(String value)
```


يحصل أو يعيّن السلسلة التي تحتوي على امتداد(ات) اسم الملف المستخدمة في الترميز. يتم فصل الامتدادات بفواصل منقوطة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | java.lang.String |  |

### getMimeType() {#getMimeType--}
```
public String getMimeType()
```


يحصل أو يضبط سلسلة تحتوي على نوع MIME (Multipurpose Internet Mail Extensions) للشفرة.

**Returns:**
java.lang.String
### setMimeType(String value) {#setMimeType-java.lang.String-}
```
public void setMimeType(String value)
```


يحصل أو يضبط سلسلة تحتوي على نوع MIME (Multipurpose Internet Mail Extensions) للشفرة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | java.lang.String |  |

### getVersion() {#getVersion--}
```
public int getVersion()
```


يحصل أو يضبط رقم إصدار الشفرة.

**Returns:**
int
### setVersion(int value) {#setVersion-int-}
```
public void setVersion(int value)
```


يحصل أو يضبط رقم إصدار الشفرة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | int |  |

### getSignaturePatterns() {#getSignaturePatterns--}
```
public byte[][] getSignaturePatterns()
```


يحصل أو يضبط مصفوفة ثنائية الأبعاد من البايتات تمثل توقيع الشفرة.

**Returns:**
byte[][]
### setSignaturePatterns(byte[][] value) {#setSignaturePatterns-byte-----}
```
public void setSignaturePatterns(byte[][] value)
```


يحصل أو يضبط مصفوفة ثنائية الأبعاد من البايتات تمثل توقيع الشفرة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | byte[][] |  |

### getSignatureMasks() {#getSignatureMasks--}
```
public byte[][] getSignatureMasks()
```


يحصل أو يضبط مصفوفة ثنائية الأبعاد من البايتات يمكن استخدامها كمرشح.

**Returns:**
byte[][]
### setSignatureMasks(byte[][] value) {#setSignatureMasks-byte-----}
```
public void setSignatureMasks(byte[][] value)
```


يحصل أو يضبط مصفوفة ثنائية الأبعاد من البايتات يمكن استخدامها كمرشح.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | byte[][] |  |

### getImageDecoders() {#getImageDecoders--}
```
public static ImageCodecInfo[] getImageDecoders()
```


يرجع مصفوفة من كائنات [ImageCodecInfo](../../com.aspose.drawing.imaging/imagecodecinfo) التي تحتوي على معلومات حول مفككات الصور المدمجة في GDI+.

**Returns:**
com.aspose.drawing.imaging.ImageCodecInfo[] - مصفوفة من كائنات [ImageCodecInfo](../../com.aspose.drawing.imaging/imagecodecinfo). كل كائن [ImageCodecInfo](../../com.aspose.drawing.imaging/imagecodecinfo) في المصفوفة يحتوي على معلومات حول أحد محولات فك الترميز المدمجة للصور.
### getImageEncoders() {#getImageEncoders--}
```
public static ImageCodecInfo[] getImageEncoders()
```


يرجع مصفوفة من كائنات [ImageCodecInfo](../../com.aspose.drawing.imaging/imagecodecinfo) التي تحتوي على معلومات حول مشفرات الصور المدمجة في GDI+.

**Returns:**
com.aspose.drawing.imaging.ImageCodecInfo[] - مصفوفة من كائنات [ImageCodecInfo](../../com.aspose.drawing.imaging/imagecodecinfo). كل كائن [ImageCodecInfo](../../com.aspose.drawing.imaging/imagecodecinfo) في المصفوفة يحتوي على معلومات حول أحد محولات الترميز المدمجة للصور.
