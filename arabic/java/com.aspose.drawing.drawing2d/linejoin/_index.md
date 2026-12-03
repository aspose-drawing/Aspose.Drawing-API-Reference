---
title: "LineJoin"
second_title: "مرجع واجهة برمجة تطبيقات Aspose.Drawing for Java"
description: "يحدد كيفية ربط مقاطع الخط أو المنحنى المتتالية في مسار فرعي للشكل الموجود داخل كائن GraphicsPath."
type: docs
weight: 30
url: /ar/java/com.aspose.drawing.drawing2d/linejoin/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class LineJoin extends System.Enum
```

يحدد كيفية ربط مقاطع الخط أو المنحنى المتتالية في شكل (مسار فرعي) موجود داخل كائن GraphicsPath.
## الحقول

| حقل | الوصف |
| --- | --- |
| [Miter](#Miter) | يحدد وصلة مِترية. |
| [Bevel](#Bevel) | يحدد وصلة مائلة. |
| [Round](#Round) | يحدد وصلة دائرية. |
| [MiterClipped](#MiterClipped) | يحدد وصلة مِترية. |
### Miter {#Miter}
```
public static final int Miter
```


يحدد وصلة مِترية. ينتج ذلك زاوية حادة أو زاوية مقصوصة، حسب ما إذا كان طول المِتر يتجاوز حد المِتر.

--------------------

في الوقت الحالي، تعمل وصلة المِتر فعليًا كـ MiterClipped.

### Bevel {#Bevel}
```
public static final int Bevel
```


يحدد وصلة مائلة. ينتج ذلك زاوية قطرية.

### Round {#Round}
```
public static final int Round
```


يحدد وصلة دائرية. ينتج ذلك قوسًا دائريًا ناعمًا بين الخطوط.

### MiterClipped {#MiterClipped}
```
public static final int MiterClipped
```


يحدد وصلة مِترية. ينتج ذلك زاوية حادة أو زاوية مائلة، حسب ما إذا كان طول المِتر يتجاوز حد المِتر.

