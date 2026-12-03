---
title: "SizeF"
second_title: "مرجع واجهة برمجة تطبيقات Aspose.Drawing for Java"
description: "يخزن زوجًا مرتبًا من الأعداد ذات الفاصلة العائمة عادةً العرض والارتفاع لمستطيل."
type: docs
weight: 43
url: /ar/java/com.aspose.drawing/sizef/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.lang.Struct

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable, java.lang.Cloneable
```
public class SizeF extends Struct<SizeF> implements System.IEquatable<SizeF>, Cloneable
```

يخزن زوجًا مرتبًا من الأعداد العائمة، عادةً عرض وارتفاع مستطيل.
## المنشئات

| المنشئ | الوصف |
| --- | --- |
| [SizeF()](#SizeF--) |  |
| [SizeF(float width, float height)](#SizeF-float-float-) | ينشئ نسخة جديدة من بنية SizeF من الأبعاد المحددة. |
| [SizeF(PointF pt)](#SizeF-com.aspose.drawing.PointF-) | ينشئ نسخة جديدة من بنية [SizeF](../../com.aspose.drawing/sizef). |
| [SizeF(SizeF size)](#SizeF-com.aspose.drawing.SizeF-) | ينشئ نسخة جديدة من بنية [SizeF](../../com.aspose.drawing/sizef). |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [op_Equality(SizeF sz1, SizeF sz2)](#op-Equality-com.aspose.drawing.SizeF-com.aspose.drawing.SizeF-) | يفحص ما إذا كانت بنية [SizeF](../../com.aspose.drawing/sizef) اثنتين متساويتين. |
| [op_Inequality(SizeF sz1, SizeF sz2)](#op-Inequality-com.aspose.drawing.SizeF-com.aspose.drawing.SizeF-) | يفحص ما إذا كانت بنية [SizeF](../../com.aspose.drawing/sizef) اثنتين مختلفة. |
| [add(SizeF sz1, SizeF sz2)](#add-com.aspose.drawing.SizeF-com.aspose.drawing.SizeF-) | يضيف العرض والارتفاع لبنية [SizeF](../../com.aspose.drawing/sizef) واحدة إلى العرض والارتفاع لبنية [SizeF](../../com.aspose.drawing/sizef) أخرى. |
| [subtract(SizeF sz1, SizeF sz2)](#subtract-com.aspose.drawing.SizeF-com.aspose.drawing.SizeF-) | يطرح العرض والارتفاع لبنية [SizeF](../../com.aspose.drawing/sizef) واحدة من العرض والارتفاع لبنية [SizeF](../../com.aspose.drawing/sizef) أخرى. |
| [op_Addition(SizeF sz1, SizeF sz2)](#op-Addition-com.aspose.drawing.SizeF-com.aspose.drawing.SizeF-) | يضيف العرض والارتفاع لبنية [SizeF](../../com.aspose.drawing/sizef) واحدة إلى العرض والارتفاع لبنية [SizeF](../../com.aspose.drawing/sizef) أخرى. |
| [op_Subtraction(SizeF sz1, SizeF sz2)](#op-Subtraction-com.aspose.drawing.SizeF-com.aspose.drawing.SizeF-) | يطرح العرض والارتفاع لبنية [SizeF](../../com.aspose.drawing/sizef) واحدة من العرض والارتفاع لبنية [SizeF](../../com.aspose.drawing/sizef) أخرى. |
| [op_Multiply(float left, SizeF right)](#op-Multiply-float-com.aspose.drawing.SizeF-) | يضرب [SizeF](../../com.aspose.drawing/sizef) في قيمة `float` منتجًا [SizeF](../../com.aspose.drawing/sizef). |
| [op_Multiply(SizeF left, float right)](#op-Multiply-com.aspose.drawing.SizeF-float-) | يضرب [SizeF](../../com.aspose.drawing/sizef) في قيمة `float` منتجًا [SizeF](../../com.aspose.drawing/sizef). |
| [op_Division(SizeF left, float right)](#op-Division-com.aspose.drawing.SizeF-float-) | يقسم [SizeF](../../com.aspose.drawing/sizef) على قيمة `float` منتجًا [SizeF](../../com.aspose.drawing/sizef). |
| [to_PointF(SizeF size)](#to-PointF-com.aspose.drawing.SizeF-) |  |
| [isEquals(SizeF obj1, SizeF obj2)](#isEquals-com.aspose.drawing.SizeF-com.aspose.drawing.SizeF-) |  |
| [getEmpty()](#getEmpty--) |  |
| [isEmpty()](#isEmpty--) | يحصل على قيمة تشير إلى ما إذا كانت بنية [SizeF](../../com.aspose.drawing/sizef) هذه ذات عرض وارتفاع صفر. |
| [getWidth()](#getWidth--) | يحصل على المكوّن الأفقي لهذه بنية SizeF. |
| [setWidth(float value)](#setWidth-float-) | يضبط المكوّن الأفقي لهذه بنية SizeF. |
| [getHeight()](#getHeight--) | يحصل على المكوّن العمودي لهذه بنية SizeF. |
| [setHeight(float value)](#setHeight-float-) | يضبط المكوّن العمودي لهذه بنية SizeF. |
| [hashCode()](#hashCode--) | يعيد رمز تجزئة (hash code) لهذه بنية [SizeF](../../com.aspose.drawing/sizef). |
| [toString()](#toString--) |  |
| [equals(Object obj)](#equals-java.lang.Object-) | يختبر لمعرفة ما إذا كان الكائن المحدد هو بنية [SizeF](../../com.aspose.drawing/sizef) ذات الأبعاد نفسها مثل هذه البنية [SizeF](../../com.aspose.drawing/sizef). |
| [toSize()](#toSize--) | يحوّل بنية [SizeF](../../com.aspose.drawing/sizef) إلى بنية [Size](../../com.aspose.drawing/size). |
| [toPointF()](#toPointF--) | يحوّل بنية [SizeF](../../com.aspose.drawing/sizef) إلى بنية [PointF](../../com.aspose.drawing/pointf). |
| [equals(SizeF other)](#equals-com.aspose.drawing.SizeF-) | يختبر ما إذا كانت بنية [SizeF](../../com.aspose.drawing/sizef) أخرى لها نفس حجم هذه البنية [SizeF](../../com.aspose.drawing/sizef). |
| [CloneTo(SizeF that)](#CloneTo-com.aspose.drawing.SizeF-) |  |
| [Clone()](#Clone--) |  |
| [clone()](#clone--) |  |
### SizeF() {#SizeF--}
```
public SizeF()
```


### SizeF(float width, float height) {#SizeF-float-float-}
```
public SizeF(float width, float height)
```


ينشئ نسخة جديدة من بنية SizeF من الأبعاد المحددة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| العرض | float | مكوّن العرض في بنية SizeF الجديدة. |
| الارتفاع | float | مكوّن الارتفاع في بنية SizeF الجديدة. |

### SizeF(PointF pt) {#SizeF-com.aspose.drawing.PointF-}
```
public SizeF(PointF pt)
```


ينشئ نسخة جديدة من بنية [SizeF](../../com.aspose.drawing/sizef).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| pt | [PointF](../../com.aspose.drawing/pointf) | البنية [PointF](../../com.aspose.drawing/pointf) التي تُستخدم لتهيئة هذه البنية [SizeF](../../com.aspose.drawing/sizef). |

### SizeF(SizeF size) {#SizeF-com.aspose.drawing.SizeF-}
```
public SizeF(SizeF size)
```


ينشئ نسخة جديدة من بنية [SizeF](../../com.aspose.drawing/sizef).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| size | [SizeF](../../com.aspose.drawing/sizef) | البنية [SizeF](../../com.aspose.drawing/sizef) التي تُستخدم لإنشاء البنية الجديدة [SizeF](../../com.aspose.drawing/sizef). |

### op_Equality(SizeF sz1, SizeF sz2) {#op-Equality-com.aspose.drawing.SizeF-com.aspose.drawing.SizeF-}
```
public static boolean op_Equality(SizeF sz1, SizeF sz2)
```


يفحص ما إذا كانت بنية [SizeF](../../com.aspose.drawing/sizef) اثنتين متساويتين.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| sz1 | [SizeF](../../com.aspose.drawing/sizef) | البنية [SizeF](../../com.aspose.drawing/sizef) على الجانب الأيسر من عامل المساواة. |
| sz2 | [SizeF](../../com.aspose.drawing/sizef) | البنية [SizeF](../../com.aspose.drawing/sizef) على الجانب الأيمن من عامل المساواة. |

**Returns:**
منطقي - يُعيد هذا العامل القيمة true إذا كان `sz1` و `sz2` لهما عرض وارتفاع متساويين؛ وإلا، false.
### op_Inequality(SizeF sz1, SizeF sz2) {#op-Inequality-com.aspose.drawing.SizeF-com.aspose.drawing.SizeF-}
```
public static boolean op_Inequality(SizeF sz1, SizeF sz2)
```


يفحص ما إذا كانت بنية [SizeF](../../com.aspose.drawing/sizef) اثنتين مختلفة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| sz1 | [SizeF](../../com.aspose.drawing/sizef) | البنية [SizeF](../../com.aspose.drawing/sizef) على الجانب الأيسر من عامل عدم المساواة. |
| sz2 | [SizeF](../../com.aspose.drawing/sizef) | البنية [SizeF](../../com.aspose.drawing/sizef) على الجانب الأيمن من عامل عدم المساواة. |

**Returns:**
منطقي - يُعيد هذا العامل القيمة true إذا كان `sz1` و `sz2` يختلفان إما في العرض أو الارتفاع؛ false إذا كان `sz1` و `sz2` متساويين.
### add(SizeF sz1, SizeF sz2) {#add-com.aspose.drawing.SizeF-com.aspose.drawing.SizeF-}
```
public static SizeF add(SizeF sz1, SizeF sz2)
```


يضيف العرض والارتفاع لبنية [SizeF](../../com.aspose.drawing/sizef) واحدة إلى العرض والارتفاع لبنية [SizeF](../../com.aspose.drawing/sizef) أخرى.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| sz1 | [SizeF](../../com.aspose.drawing/sizef) | البنية [SizeF](../../com.aspose.drawing/sizef) الأولى للإضافة. |
| sz2 | [SizeF](../../com.aspose.drawing/sizef) | البنية [SizeF](../../com.aspose.drawing/sizef) الثانية للإضافة. |

**Returns:**
[SizeF](../../com.aspose.drawing/sizef) - A [SizeF](../../com.aspose.drawing/sizef) structure that is the result of the addition operation.
### subtract(SizeF sz1, SizeF sz2) {#subtract-com.aspose.drawing.SizeF-com.aspose.drawing.SizeF-}
```
public static SizeF subtract(SizeF sz1, SizeF sz2)
```


يطرح العرض والارتفاع لبنية [SizeF](../../com.aspose.drawing/sizef) واحدة من العرض والارتفاع لبنية [SizeF](../../com.aspose.drawing/sizef) أخرى.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| sz1 | [SizeF](../../com.aspose.drawing/sizef) | البنية [SizeF](../../com.aspose.drawing/sizef) على الجانب الأيسر من عامل الطرح. |
| sz2 | [SizeF](../../com.aspose.drawing/sizef) | البنية [SizeF](../../com.aspose.drawing/sizef) على الجانب الأيمن من عامل الطرح. |

**Returns:**
[SizeF](../../com.aspose.drawing/sizef) - A [SizeF](../../com.aspose.drawing/sizef) structure that is a result of the subtraction operation.
### op_Addition(SizeF sz1, SizeF sz2) {#op-Addition-com.aspose.drawing.SizeF-com.aspose.drawing.SizeF-}
```
public static SizeF op_Addition(SizeF sz1, SizeF sz2)
```


يضيف العرض والارتفاع لبنية [SizeF](../../com.aspose.drawing/sizef) واحدة إلى العرض والارتفاع لبنية [SizeF](../../com.aspose.drawing/sizef) أخرى.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| sz1 | [SizeF](../../com.aspose.drawing/sizef) | البنية [SizeF](../../com.aspose.drawing/sizef) الأولى للإضافة. |
| sz2 | [SizeF](../../com.aspose.drawing/sizef) | البنية [SizeF](../../com.aspose.drawing/sizef) الثانية للإضافة. |

**Returns:**
[SizeF](../../com.aspose.drawing/sizef) - A [Size](../../com.aspose.drawing/size) structure that is the result of the addition operation.
### op_Subtraction(SizeF sz1, SizeF sz2) {#op-Subtraction-com.aspose.drawing.SizeF-com.aspose.drawing.SizeF-}
```
public static SizeF op_Subtraction(SizeF sz1, SizeF sz2)
```


يطرح العرض والارتفاع لبنية [SizeF](../../com.aspose.drawing/sizef) واحدة من العرض والارتفاع لبنية [SizeF](../../com.aspose.drawing/sizef) أخرى.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| sz1 | [SizeF](../../com.aspose.drawing/sizef) | البنية [SizeF](../../com.aspose.drawing/sizef) على الجانب الأيسر من عامل الطرح. |
| sz2 | [SizeF](../../com.aspose.drawing/sizef) | البنية [SizeF](../../com.aspose.drawing/sizef) على الجانب الأيمن من عامل الطرح. |

**Returns:**
[SizeF](../../com.aspose.drawing/sizef) - A [SizeF](../../com.aspose.drawing/sizef) that is the result of the subtraction operation.
### op_Multiply(float left, SizeF right) {#op-Multiply-float-com.aspose.drawing.SizeF-}
```
public static SizeF op_Multiply(float left, SizeF right)
```


يضرب [SizeF](../../com.aspose.drawing/sizef) في قيمة `float` منتجًا [SizeF](../../com.aspose.drawing/sizef).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| يسار | float | المضاعف من النوع `float`. |
| right | [SizeF](../../com.aspose.drawing/sizef) | المُضروب من النوع [SizeF](../../com.aspose.drawing/sizef). |

**Returns:**
[SizeF](../../com.aspose.drawing/sizef) - Product of type [SizeF](../../com.aspose.drawing/sizef).
### op_Multiply(SizeF left, float right) {#op-Multiply-com.aspose.drawing.SizeF-float-}
```
public static SizeF op_Multiply(SizeF left, float right)
```


يضرب [SizeF](../../com.aspose.drawing/sizef) في قيمة `float` منتجًا [SizeF](../../com.aspose.drawing/sizef).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| left | [SizeF](../../com.aspose.drawing/sizef) | المُضروب من النوع [SizeF](../../com.aspose.drawing/sizef). |
| يمين | float | المضاعف من النوع `float`. |

**Returns:**
[SizeF](../../com.aspose.drawing/sizef) - Product of type [SizeF](../../com.aspose.drawing/sizef).
### op_Division(SizeF left, float right) {#op-Division-com.aspose.drawing.SizeF-float-}
```
public static SizeF op_Division(SizeF left, float right)
```


يقسم [SizeF](../../com.aspose.drawing/sizef) على قيمة `float` منتجًا [SizeF](../../com.aspose.drawing/sizef).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| left | [SizeF](../../com.aspose.drawing/sizef) | المقسوم من النوع [SizeF](../../com.aspose.drawing/sizef). |
| يمين | float | المقسوم منه من النوع `int`. |

**Returns:**
[SizeF](../../com.aspose.drawing/sizef) - Result of type [SizeF](../../com.aspose.drawing/sizef).
### to_PointF(SizeF size) {#to-PointF-com.aspose.drawing.SizeF-}
```
public static PointF to_PointF(SizeF size)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| size | [SizeF](../../com.aspose.drawing/sizef) |  |

**Returns:**
[PointF](../../com.aspose.drawing/pointf)
### isEquals(SizeF obj1, SizeF obj2) {#isEquals-com.aspose.drawing.SizeF-com.aspose.drawing.SizeF-}
```
public static boolean isEquals(SizeF obj1, SizeF obj2)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| obj1 | [SizeF](../../com.aspose.drawing/sizef) |  |
| obj2 | [SizeF](../../com.aspose.drawing/sizef) |  |

**Returns:**
boolean
### getEmpty() {#getEmpty--}
```
public static SizeF getEmpty()
```




**Returns:**
[SizeF](../../com.aspose.drawing/sizef)
### isEmpty() {#isEmpty--}
```
public final boolean isEmpty()
```


يحصل على قيمة تشير إلى ما إذا كانت بنية [SizeF](../../com.aspose.drawing/sizef) هذه ذات عرض وارتفاع صفر.

**Returns:**
منطقي - قيمة تشير إلى ما إذا كانت بنية [SizeF](../../com.aspose.drawing/sizef) هذه ذات عرض وارتفاع صفر.
### getWidth() {#getWidth--}
```
public final float getWidth()
```


يحصل على المكوّن الأفقي لهذه بنية SizeF.

**Returns:**
float - المكوّن الأفقي لهذه بنية SizeF.
### setWidth(float value) {#setWidth-float-}
```
public final void setWidth(float value)
```


يضبط المكوّن الأفقي لهذه بنية SizeF.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | float | المكوّن الأفقي لهذه بنية SizeF. |

### getHeight() {#getHeight--}
```
public final float getHeight()
```


يحصل على المكوّن العمودي لهذه بنية SizeF.

**Returns:**
float - المكوّن العمودي لهذه بنية SizeF.
### setHeight(float value) {#setHeight-float-}
```
public final void setHeight(float value)
```


يضبط المكوّن العمودي لهذه بنية SizeF.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | float | المكوّن العمودي لهذه بنية SizeF. |

### hashCode() {#hashCode--}
```
public int hashCode()
```


يعيد رمز تجزئة (hash code) لهذه بنية [SizeF](../../com.aspose.drawing/sizef).

**Returns:**
int - قيمة عددية تحدد قيمة تجزئة لهذا الهيكل [SizeF](../../com.aspose.drawing/sizef).
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


يختبر لمعرفة ما إذا كان الكائن المحدد هو بنية [SizeF](../../com.aspose.drawing/sizef) ذات الأبعاد نفسها مثل هذه البنية [SizeF](../../com.aspose.drawing/sizef).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| obj | java.lang.Object | الكائن لاختباره. |

**Returns:**
boolean - تُعيد هذه الطريقة `true` إذا كان obj هو [SizeF](../../com.aspose.drawing/sizef) وله نفس العرض والارتفاع مثل هذا SizeF؛ وإلا `false`.
### toSize() {#toSize--}
```
public final Size toSize()
```


يحوّل بنية [SizeF](../../com.aspose.drawing/sizef) إلى بنية [Size](../../com.aspose.drawing/size).

**Returns:**
[Size](../../com.aspose.drawing/size) - Returns a [Size](../../com.aspose.drawing/size) structure.
### toPointF() {#toPointF--}
```
public final PointF toPointF()
```


يحوّل بنية [SizeF](../../com.aspose.drawing/sizef) إلى بنية [PointF](../../com.aspose.drawing/pointf).

**Returns:**
[PointF](../../com.aspose.drawing/pointf) - Returns a [PointF](../../com.aspose.drawing/pointf) structure.
### equals(SizeF other) {#equals-com.aspose.drawing.SizeF-}
```
public final boolean equals(SizeF other)
```


يختبر ما إذا كانت بنية [SizeF](../../com.aspose.drawing/sizef) أخرى لها نفس حجم هذه البنية [SizeF](../../com.aspose.drawing/sizef).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| other | [SizeF](../../com.aspose.drawing/sizef) | حجم آخر لاختباره |

**Returns:**
boolean - تُعيد هذه الطريقة `true` إذا كان هيكل [SizeF](../../com.aspose.drawing/sizef) الآخر وخصائص العرض والارتفاع الخاصة به مساوية للخصائص المقابلة لهذا الهيكل [SizeF](../../com.aspose.drawing/sizef)؛ وإلا `false`.
### CloneTo(SizeF that) {#CloneTo-com.aspose.drawing.SizeF-}
```
public void CloneTo(SizeF that)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| that | [SizeF](../../com.aspose.drawing/sizef) |  |

### Clone() {#Clone--}
```
public SizeF Clone()
```




**Returns:**
[SizeF](../../com.aspose.drawing/sizef)
### clone() {#clone--}
```
public Object clone()
```




**Returns:**
java.lang.Object
