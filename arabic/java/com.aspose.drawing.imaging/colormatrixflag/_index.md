---
title: "ColorMatrixFlag"
second_title: "مرجع واجهة برمجة تطبيقات Aspose.Drawing for Java"
description: "يحدد أنواع الصور والألوان التي سيتأثر بها إعدادات تعديل اللون وتدرج الرمادي لـ ."
type: docs
weight: 15
url: /ar/java/com.aspose.drawing.imaging/colormatrixflag/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class ColorMatrixFlag extends System.Enum
```

يحدد أنواع الصور والألوان التي سيتأثر بها إعدادات تعديل اللون وتدرج الرمادي لـ [ImageAttributes](../../com.aspose.drawing.imaging/imageattributes).
## الحقول

| حقل | الوصف |
| --- | --- |
| [Default](#Default) | جميع قيم اللون، بما في ذلك درجات الرمادي، يتم تعديلها بواسطة نفس مصفوفة تعديل اللون. |
| [SkipGrays](#SkipGrays) | جميع الألوان يتم تعديلها، لكن درجات الرمادي لا يتم تعديلها. |
| [AltGrays](#AltGrays) | يتم تعديل الظلال الرمادية فقط. |
### Default {#Default}
```
public static final int Default
```


جميع قيم اللون، بما في ذلك درجات الرمادي، يتم تعديلها بواسطة نفس مصفوفة تعديل اللون.

### SkipGrays {#SkipGrays}
```
public static final int SkipGrays
```


يتم تعديل جميع الألوان، لكن الظلال الرمادية لا يتم تعديلها. الظل الرمادي هو أي لون له نفس القيمة لمكوّناته الحمراء والخضراء والزرقاء.

### AltGrays {#AltGrays}
```
public static final int AltGrays
```


يتم تعديل الظلال الرمادية فقط.

