---
title: "CopyPixelOperation"
second_title: "مرجع واجهة برمجة تطبيقات Aspose.Drawing for Java"
description: "يحدد كيفية دمج لون المصدر في عملية نسخ البكسل مع لون الوجهة للحصول على اللون النهائي."
type: docs
weight: 18
url: /ar/java/com.aspose.drawing/copypixeloperation/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class CopyPixelOperation extends System.Enum
```

يحدد كيفية دمج لون المصدر في عملية نسخ البكسل مع لون الوجهة للحصول على اللون النهائي.
## الحقول

| حقل | الوصف |
| --- | --- |
| [NoMirrorBitmap](#NoMirrorBitmap) | الصورة النقطية غير معكوسة. |
| [Blackness](#Blackness) | يتم ملء منطقة الوجهة باستخدام اللون المرتبط بالفهرس 0 في لوحة الألوان الفعلية. |
| [NotSourceErase](#NotSourceErase) | يتم دمج ألوان المصدر والوجهة باستخدام عامل Boolean `OR`، ثم يتم عكس اللون الناتج. |
| [NotSourceCopy](#NotSourceCopy) | يتم نسخ منطقة المصدر المعكوسة إلى الوجهة. |
| [SourceErase](#SourceErase) | يتم دمج الألوان المعكوسة لمنطقة الوجهة مع ألوان منطقة المصدر باستخدام عامل Boolean `AND`. |
| [DestinationInvert](#DestinationInvert) | يتم عكس منطقة الوجهة. |
| [PatInvert](#PatInvert) | يتم دمج ألوان الفرشاة المحددة حاليًا في سياق جهاز الوجهة مع ألوان الوجهة باستخدام عامل Boolean `XOR`. |
| [SourceInvert](#SourceInvert) | يتم دمج ألوان مناطق المصدر والوجهة باستخدام عامل Boolean `XOR`. |
| [SourceAnd](#SourceAnd) | يتم دمج ألوان مناطق المصدر والوجهة باستخدام عامل Boolean `AND`. |
| [MergePaint](#MergePaint) | يتم دمج ألوان منطقة المصدر المعكوسة مع ألوان منطقة الوجهة باستخدام عامل Boolean `OR`. |
| [MergeCopy](#MergeCopy) | يتم دمج ألوان منطقة المصدر مع ألوان الفرشاة المحددة في سياق جهاز الوجهة باستخدام عامل Boolean `AND`. |
| [SourceCopy](#SourceCopy) | يتم نسخ منطقة المصدر مباشرة إلى منطقة الوجهة. |
| [SourcePaint](#SourcePaint) | يتم دمج ألوان مناطق المصدر والوجهة باستخدام عامل Boolean `OR`. |
| [PatCopy](#PatCopy) | يتم نسخ الفرشاة المحددة حاليًا في سياق جهاز الوجهة إلى صورة البتات (bitmap) الوجهة. |
| [PatPaint](#PatPaint) | يتم دمج ألوان الفرشاة المحددة حاليًا في سياق جهاز الوجهة مع ألوان منطقة المصدر المعكوسة باستخدام عامل Boolean `OR`. |
| [Whiteness](#Whiteness) | يتم ملء منطقة الوجهة باستخدام اللون المرتبط بالفهرس 1 في لوحة الألوان الفعلية. |
| [CaptureBlt](#CaptureBlt) | تُدرج النوافذ المكدسة فوق نافذتك في الصورة الناتجة. |
### NoMirrorBitmap {#NoMirrorBitmap}
```
public static final int NoMirrorBitmap
```


الصورة النقطية غير معكوسة.

### Blackness {#Blackness}
```
public static final int Blackness
```


يتم ملء منطقة الوجهة باستخدام اللون المرتبط بالفهرس 0 في لوحة الألوان الفعلية. (هذا اللون هو الأسود في لوحة الألوان الفعلية الافتراضية.)

### NotSourceErase {#NotSourceErase}
```
public static final int NotSourceErase
```


يتم دمج ألوان المصدر والوجهة باستخدام عامل Boolean `OR`، ثم يتم عكس اللون الناتج.

### NotSourceCopy {#NotSourceCopy}
```
public static final int NotSourceCopy
```


يتم نسخ منطقة المصدر المعكوسة إلى الوجهة.

### SourceErase {#SourceErase}
```
public static final int SourceErase
```


يتم دمج الألوان المعكوسة لمنطقة الوجهة مع ألوان منطقة المصدر باستخدام عامل Boolean `AND`.

### DestinationInvert {#DestinationInvert}
```
public static final int DestinationInvert
```


يتم عكس منطقة الوجهة.

### PatInvert {#PatInvert}
```
public static final int PatInvert
```


يتم دمج ألوان الفرشاة المحددة حاليًا في سياق جهاز الوجهة مع ألوان الوجهة باستخدام عامل Boolean `XOR`.

### SourceInvert {#SourceInvert}
```
public static final int SourceInvert
```


يتم دمج ألوان مناطق المصدر والوجهة باستخدام عامل Boolean `XOR`.

### SourceAnd {#SourceAnd}
```
public static final int SourceAnd
```


يتم دمج ألوان مناطق المصدر والوجهة باستخدام عامل Boolean `AND`.

### MergePaint {#MergePaint}
```
public static final int MergePaint
```


يتم دمج ألوان منطقة المصدر المعكوسة مع ألوان منطقة الوجهة باستخدام عامل Boolean `OR`.

### MergeCopy {#MergeCopy}
```
public static final int MergeCopy
```


يتم دمج ألوان منطقة المصدر مع ألوان الفرشاة المحددة في سياق جهاز الوجهة باستخدام عامل Boolean `AND`.

### SourceCopy {#SourceCopy}
```
public static final int SourceCopy
```


يتم نسخ منطقة المصدر مباشرة إلى منطقة الوجهة.

### SourcePaint {#SourcePaint}
```
public static final int SourcePaint
```


يتم دمج ألوان مناطق المصدر والوجهة باستخدام عامل Boolean `OR`.

### PatCopy {#PatCopy}
```
public static final int PatCopy
```


يتم نسخ الفرشاة المحددة حاليًا في سياق جهاز الوجهة إلى صورة البتات (bitmap) الوجهة.

### PatPaint {#PatPaint}
```
public static final int PatPaint
```


يتم دمج ألوان الفرشاة المحددة حاليًا في سياق جهاز الوجهة مع ألوان منطقة المصدر المعكوسة باستخدام عامل Boolean `OR`. ثم يُدمج ناتج هذه العملية مع ألوان منطقة الوجهة باستخدام عامل Boolean `OR`.

### Whiteness {#Whiteness}
```
public static final int Whiteness
```


يتم ملء منطقة الوجهة باستخدام اللون المرتبط بالفهرس 1 في لوحة الألوان الفعلية. (هذا اللون هو الأبيض في لوحة الألوان الفعلية الافتراضية.)

### CaptureBlt {#CaptureBlt}
```
public static final int CaptureBlt
```


تُدرج النوافذ المكدسة فوق نافذتك في الصورة الناتجة. بشكل افتراضي، تحتوي الصورة فقط على نافذتك. لاحظ أن هذا عادةً لا يمكن استخدامه لسياقات أجهزة الطباعة.

