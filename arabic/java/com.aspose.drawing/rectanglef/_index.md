---
title: "RectangleF"
second_title: "مرجع واجهة برمجة تطبيقات Aspose.Drawing for Java"
description: "يخزن مجموعة من أربعة أعداد عائمة تمثل موقع وحجم مستطيل."
type: docs
weight: 39
url: /ar/java/com.aspose.drawing/rectanglef/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.lang.Struct

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable, java.lang.Cloneable
```
public class RectangleF extends Struct<RectangleF> implements System.IEquatable<RectangleF>, Cloneable
```

يخزن مجموعة من أربعة أعداد عائمة تمثل موقع وحجم المستطيل. للحصول على وظائف مناطق أكثر تقدماً، استخدم كائن Region.
## المنشئات

| المنشئ | الوصف |
| --- | --- |
| [RectangleF()](#RectangleF--) |  |
| [RectangleF(PointF location, SizeF size)](#RectangleF-com.aspose.drawing.PointF-com.aspose.drawing.SizeF-) | يُهيئ نسخة جديدة من بنية RectangleF بالموقع والحجم المحددين. |
| [RectangleF(float x, float y, float width, float height)](#RectangleF-float-float-float-float-) | يُهيئ نسخة جديدة من بنية RectangleF بالموقع والحجم المحددين. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [fromPoints(PointF point1, PointF point2)](#fromPoints-com.aspose.drawing.PointF-com.aspose.drawing.PointF-) | ينشئ مستطيلًا جديدًا من نقطتين. |
| [to_RectangleF(Rectangle r)](#to-RectangleF-com.aspose.drawing.Rectangle-) | يحوّل بنية Rectangle المحددة إلى بنية RectangleF. |
| [op_Equality(RectangleF left, RectangleF right)](#op-Equality-com.aspose.drawing.RectangleF-com.aspose.drawing.RectangleF-) | يفحص ما إذا كان بناؤا [RectangleF](../../com.aspose.drawing/rectanglef) يمتلكان موقعًا وحجمًا متساويين. |
| [op_Inequality(RectangleF left, RectangleF right)](#op-Inequality-com.aspose.drawing.RectangleF-com.aspose.drawing.RectangleF-) | يفحص ما إذا كان بناؤا [RectangleF](../../com.aspose.drawing/rectanglef) يختلفان في الموقع أو الحجم. |
| [fromLTRB(float left, float top, float right, float bottom)](#fromLTRB-float-float-float-float-) | ينشئ بنية RectangleF بزاوية علوية يسرى وزاوية سفلية يمنى في المواقع المحددة. |
| [inflate(RectangleF rect, float x, float y)](#inflate-com.aspose.drawing.RectangleF-float-float-) | ينشئ ويعيد نسخة موسعة من بنية [RectangleF](../../com.aspose.drawing/rectanglef) المحددة. |
| [intersect(RectangleF a, RectangleF b)](#intersect-com.aspose.drawing.RectangleF-com.aspose.drawing.RectangleF-) | يعيد بنية [RectangleF](../../com.aspose.drawing/rectanglef) تمثل تقاطع مستطيلين. |
| [union(RectangleF a, RectangleF b)](#union-com.aspose.drawing.RectangleF-com.aspose.drawing.RectangleF-) | ينشئ أصغر مستطيل ثالث ممكن يمكنه احتواء المستطيلين اللذين يشكلان اتحادًا. |
| [isEquals(RectangleF obj1, RectangleF obj2)](#isEquals-com.aspose.drawing.RectangleF-com.aspose.drawing.RectangleF-) |  |
| [getEmpty()](#getEmpty--) |  |
| [isEmpty()](#isEmpty--) | يحصل على قيمة تشير إلى ما إذا كانت الخاصية `RectangleF.Width` أو `RectangleF.Height` لهذا [RectangleF](../../com.aspose.drawing/rectanglef) تساوي صفر. |
| [getX()](#getX--) | يحصل على إحداثي x للزاوية العلوية اليسرى لهذه بنية RectangleF. |
| [setX(float value)](#setX-float-) | يضبط إحداثي x للزاوية العلوية اليسرى لهذه بنية RectangleF. |
| [getY()](#getY--) | يحصل على إحداثي x للزاوية العلوية اليسرى لهذه بنية RectangleF. |
| [setY(float value)](#setY-float-) | يضبط إحداثي x للزاوية العلوية اليسرى لهذه بنية RectangleF. |
| [getLocation()](#getLocation--) | يحصل على إحداثيات الزاوية العلوية اليسرى لهذه بنية [RectangleF](../../com.aspose.drawing/rectanglef). |
| [setLocation(PointF value)](#setLocation-com.aspose.drawing.PointF-) | يضبط إحداثيات الزاوية العلوية اليسرى لهذه بنية [RectangleF](../../com.aspose.drawing/rectanglef). |
| [getWidth()](#getWidth--) | يحصل على عرض هذه بنية RectangleF. |
| [setWidth(float value)](#setWidth-float-) | يضبط عرض هذه بنية RectangleF. |
| [getHeight()](#getHeight--) | يحصل على ارتفاع هذه بنية RectangleF. |
| [setHeight(float value)](#setHeight-float-) | يضبط ارتفاع هذه بنية RectangleF. |
| [getSize()](#getSize--) | يحصل على حجم هذا [RectangleF](../../com.aspose.drawing/rectanglef). |
| [setSize(SizeF value)](#setSize-com.aspose.drawing.SizeF-) | يضبط حجم هذا [RectangleF](../../com.aspose.drawing/rectanglef). |
| [getLeft()](#getLeft--) | يحصل على إحداثي x للحافة اليسرى لهذه بنية RectangleF. |
| [getTop()](#getTop--) | يحصل على إحداثي y للحد العلوي لهذا الهيكل RectangleF. |
| [getRight()](#getRight--) | يحصل على إحداثي x الذي هو مجموع X والعرض لهذا الهيكل RectangleF. |
| [getBottom()](#getBottom--) | يحصل على إحداثي y الذي هو مجموع Y والارتفاع لهذا الهيكل RectangleF. |
| [toString()](#toString--) |  |
| [inflate(float x, float y)](#inflate-float-float-) | يوسع هذا الهيكل [RectangleF](../../com.aspose.drawing/rectanglef) بالمقدار المحدد. |
| [inflate(SizeF size)](#inflate-com.aspose.drawing.SizeF-) | يوسع هذا [RectangleF](../../com.aspose.drawing/rectanglef) بالمقدار المحدد. |
| [intersect(RectangleF rect)](#intersect-com.aspose.drawing.RectangleF-) | يستبدل هذا الهيكل [RectangleF](../../com.aspose.drawing/rectanglef) بالتقاطع بينه وبين الهيكل [RectangleF](../../com.aspose.drawing/rectanglef) المحدد. |
| [intersectsWith(RectangleF rect)](#intersectsWith-com.aspose.drawing.RectangleF-) | يحدد ما إذا كان هذا المستطيل يتقاطع مع `rect`. |
| [offset(PointF pos)](#offset-com.aspose.drawing.PointF-) | يضبط موقع هذا المستطيل بالمقدار المحدد. |
| [offset(float x, float y)](#offset-float-float-) | يضبط موقع هذا المستطيل بالمقدار المحدد. |
| [contains(float x, float y)](#contains-float-float-) | يحدد ما إذا كانت النقطة المحددة موجودة داخل هذا الهيكل [RectangleF](../../com.aspose.drawing/rectanglef). |
| [contains(PointF pt)](#contains-com.aspose.drawing.PointF-) | يحدد ما إذا كانت النقطة المحددة موجودة داخل هذا الهيكل [RectangleF](../../com.aspose.drawing/rectanglef). |
| [contains(RectangleF rect)](#contains-com.aspose.drawing.RectangleF-) | يحدد ما إذا كانت المنطقة المستطيلة التي يمثلها `rect` موجودة بالكامل داخل هذا الهيكل [RectangleF](../../com.aspose.drawing/rectanglef). |
| [equals(Object obj)](#equals-java.lang.Object-) | يحدد ما إذا كان الكائن المحدد Object يساوي هذه الحالة. |
| [hashCode()](#hashCode--) | يرجع رمز تجزئة لهذه الحالة. |
| [equals(RectangleF other)](#equals-com.aspose.drawing.RectangleF-) | يفحص ما إذا كان الهيكل [RectangleF](../../com.aspose.drawing/rectanglef) الآخر له نفس الموقع والحجم لهذا الهيكل [RectangleF](../../com.aspose.drawing/rectanglef). |
| [CloneTo(RectangleF that)](#CloneTo-com.aspose.drawing.RectangleF-) |  |
| [Clone()](#Clone--) |  |
| [clone()](#clone--) |  |
### RectangleF() {#RectangleF--}
```
public RectangleF()
```


### RectangleF(PointF location, SizeF size) {#RectangleF-com.aspose.drawing.PointF-com.aspose.drawing.SizeF-}
```
public RectangleF(PointF location, SizeF size)
```


يُهيئ نسخة جديدة من بنية RectangleF بالموقع والحجم المحددين.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| location | [PointF](../../com.aspose.drawing/pointf) | نقطة PointF تمثل الزاوية العليا اليسرى للمنطقة المستطيلة. |
| size | [SizeF](../../com.aspose.drawing/sizef) | حجم SizeF يمثل العرض والارتفاع للمنطقة المستطيلة. |

### RectangleF(float x, float y, float width, float height) {#RectangleF-float-float-float-float-}
```
public RectangleF(float x, float y, float width, float height)
```


يُهيئ نسخة جديدة من بنية RectangleF بالموقع والحجم المحددين.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| x | float | إحداثي x للزاوية العليا اليسرى للمستطيل. |
| y | float | إحداثي y للزاوية العليا اليسرى للمستطيل. |
| العرض | float | عرض المستطيل. |
| الارتفاع | float | ارتفاع المستطيل. |

### fromPoints(PointF point1, PointF point2) {#fromPoints-com.aspose.drawing.PointF-com.aspose.drawing.PointF-}
```
public static RectangleF fromPoints(PointF point1, PointF point2)
```


ينشئ مستطيلًا جديدًا من نقطتين. سيتم تطبيع المستطيل المُنشأ بحيث يكون (اليسار، الأعلى) أصغر من (اليمين، الأسفل).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| point1 | [PointF](../../com.aspose.drawing/pointf) | النقطة الأولى. |
| point2 | [PointF](../../com.aspose.drawing/pointf) | النقطة الثانية. |

**Returns:**
[RectangleF](../../com.aspose.drawing/rectanglef) - A newly created rectangle.
### to_RectangleF(Rectangle r) {#to-RectangleF-com.aspose.drawing.Rectangle-}
```
public static RectangleF to_RectangleF(Rectangle r)
```


يحوّل بنية Rectangle المحددة إلى بنية RectangleF.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| r | [Rectangle](../../com.aspose.drawing/rectangle) | هيكل Rectangle للتحويل. |

**Returns:**
[RectangleF](../../com.aspose.drawing/rectanglef) - The RectangleF structure that is converted from the specified Rectangle structure.
### op_Equality(RectangleF left, RectangleF right) {#op-Equality-com.aspose.drawing.RectangleF-com.aspose.drawing.RectangleF-}
```
public static boolean op_Equality(RectangleF left, RectangleF right)
```


يفحص ما إذا كان بناؤا [RectangleF](../../com.aspose.drawing/rectanglef) يمتلكان موقعًا وحجمًا متساويين.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| left | [RectangleF](../../com.aspose.drawing/rectanglef) | الـ [RectangleF](../../com.aspose.drawing/rectanglef) الهيكل الذي يقع إلى يسار عامل المساواة. |
| right | [RectangleF](../../com.aspose.drawing/rectanglef) | الـ [RectangleF](../../com.aspose.drawing/rectanglef) الهيكل الذي يقع إلى يمين عامل المساواة. |

**Returns:**
منطقي - يعيد هذا العامل true إذا كان الهيكلان المحددان من نوع [RectangleF](../../com.aspose.drawing/rectanglef) متساويين في خصائص `RectangleF.X` و `RectangleF.Y` و `RectangleF.Width` و `RectangleF.Height`.
### op_Inequality(RectangleF left, RectangleF right) {#op-Inequality-com.aspose.drawing.RectangleF-com.aspose.drawing.RectangleF-}
```
public static boolean op_Inequality(RectangleF left, RectangleF right)
```


يفحص ما إذا كان بناؤا [RectangleF](../../com.aspose.drawing/rectanglef) يختلفان في الموقع أو الحجم.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| left | [RectangleF](../../com.aspose.drawing/rectanglef) | الـ [RectangleF](../../com.aspose.drawing/rectanglef) الهيكل الذي يقع إلى يسار عامل عدم المساواة. |
| right | [RectangleF](../../com.aspose.drawing/rectanglef) | الـ [RectangleF](../../com.aspose.drawing/rectanglef) الهيكل الذي يقع إلى يمين عامل عدم المساواة. |

**Returns:**
منطقي - يعيد هذا العامل true إذا كان أي من خصائص `RectangleF.X` أو `RectangleF.Y` أو `RectangleF.Width` أو `RectangleF.Height` للهيكلين من نوع [Rectangle](../../com.aspose.drawing/rectangle) غير متساوية؛ وإلا false.
### fromLTRB(float left, float top, float right, float bottom) {#fromLTRB-float-float-float-float-}
```
public static RectangleF fromLTRB(float left, float top, float right, float bottom)
```


ينشئ بنية RectangleF بزاوية علوية يسرى وزاوية سفلية يمنى في المواقع المحددة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| يسار | float | الإحداثي السيني للزاوية العليا اليسرى للمنطقة المستطيلة. |
| أعلى | float | الإحداثي الصادي للزاوية العليا اليسرى للمنطقة المستطيلة. |
| يمين | float | الإحداثي السيني للزاوية السفلية اليمنى للمنطقة المستطيلة. |
| أسفل | float | الإحداثي الصادي للزاوية السفلية اليمنى للمنطقة المستطيلة. |

**Returns:**
[RectangleF](../../com.aspose.drawing/rectanglef) - The new RectangleF that this method creates.
### inflate(RectangleF rect, float x, float y) {#inflate-com.aspose.drawing.RectangleF-float-float-}
```
public static RectangleF inflate(RectangleF rect, float x, float y)
```


ينشئ ويعيد نسخة موسعة من الهيكل [RectangleF](../../com.aspose.drawing/rectanglef) المحدد. يتم توسيع النسخة بالمقدار المحدد. يظل المستطيل الأصلي غير معدل.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | [RectangleF](../../com.aspose.drawing/rectanglef) | الـ [RectangleF](../../com.aspose.drawing/rectanglef) الذي سيُنسخ. هذا المستطيل غير معدل. |
| x | float | المقدار الذي سيُوسّع به نسخة المستطيل أفقياً. |
| y | float | المقدار الذي سيُوسّع به نسخة المستطيل عمودياً. |

**Returns:**
[RectangleF](../../com.aspose.drawing/rectanglef) - The inflated [RectangleF](../../com.aspose.drawing/rectanglef).
### intersect(RectangleF a, RectangleF b) {#intersect-com.aspose.drawing.RectangleF-com.aspose.drawing.RectangleF-}
```
public static RectangleF intersect(RectangleF a, RectangleF b)
```


يعيد هيكلًا من نوع [RectangleF](../../com.aspose.drawing/rectanglef) يمثل تقاطع مستطيلين. إذا لم يكن هناك تقاطع، يتم إرجاع [RectangleF](../../com.aspose.drawing/rectanglef) فارغ.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| a | [RectangleF](../../com.aspose.drawing/rectanglef) | المستطيل الأول للتقاطع. |
| b | [RectangleF](../../com.aspose.drawing/rectanglef) | المستطيل الثاني للتقاطع. |

**Returns:**
[RectangleF](../../com.aspose.drawing/rectanglef) - A third [RectangleF](../../com.aspose.drawing/rectanglef) structure the size of which represents the overlapped area of the two specified rectangles.
### union(RectangleF a, RectangleF b) {#union-com.aspose.drawing.RectangleF-com.aspose.drawing.RectangleF-}
```
public static RectangleF union(RectangleF a, RectangleF b)
```


ينشئ أصغر مستطيل ثالث ممكن يمكنه احتواء المستطيلين اللذين يشكلان اتحادًا.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| a | [RectangleF](../../com.aspose.drawing/rectanglef) | المستطيل الأول للاتحاد. |
| b | [RectangleF](../../com.aspose.drawing/rectanglef) | المستطيل الثاني للاتحاد. |

**Returns:**
[RectangleF](../../com.aspose.drawing/rectanglef) - A third [RectangleF](../../com.aspose.drawing/rectanglef) structure that contains both of the two rectangles that form the union.
### isEquals(RectangleF obj1, RectangleF obj2) {#isEquals-com.aspose.drawing.RectangleF-com.aspose.drawing.RectangleF-}
```
public static boolean isEquals(RectangleF obj1, RectangleF obj2)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| obj1 | [RectangleF](../../com.aspose.drawing/rectanglef) |  |
| obj2 | [RectangleF](../../com.aspose.drawing/rectanglef) |  |

**Returns:**
boolean
### getEmpty() {#getEmpty--}
```
public static RectangleF getEmpty()
```




**Returns:**
[RectangleF](../../com.aspose.drawing/rectanglef)
### isEmpty() {#isEmpty--}
```
public final boolean isEmpty()
```


يحصل على قيمة تشير إلى ما إذا كانت الخاصية `RectangleF.Width` أو `RectangleF.Height` لهذا [RectangleF](../../com.aspose.drawing/rectanglef) تساوي صفر.

**Returns:**
منطقي - تُعيد هذه الخاصية true إذا كانت خاصية `RectangleF.Width` أو `P:RectangleF.Height` لهذا الـ [RectangleF](../../com.aspose.drawing/rectanglef) تساوي صفرًا؛ وإلا false.
### getX() {#getX--}
```
public final float getX()
```


يحصل على إحداثي x للزاوية العلوية اليسرى لهذه بنية RectangleF.

**Returns:**
عائم - الإحداثي السيني للزاوية العليا اليسرى لهذا الهيكل RectangleF.
### setX(float value) {#setX-float-}
```
public final void setX(float value)
```


يضبط إحداثي x للزاوية العلوية اليسرى لهذه بنية RectangleF.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | float | الإحداثي السيني للزاوية العلوية اليسرى لهذا الهيكل RectangleF. |

### getY() {#getY--}
```
public final float getY()
```


يحصل على إحداثي x للزاوية العلوية اليسرى لهذه بنية RectangleF.

**Returns:**
عائم - الإحداثي السيني للزاوية العليا اليسرى لهذا الهيكل RectangleF.
### setY(float value) {#setY-float-}
```
public final void setY(float value)
```


يضبط إحداثي x للزاوية العلوية اليسرى لهذه بنية RectangleF.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | float | الإحداثي السيني للزاوية العلوية اليسرى لهذا الهيكل RectangleF. |

### getLocation() {#getLocation--}
```
public final PointF getLocation()
```


يحصل على إحداثيات الزاوية العلوية اليسرى لهذه بنية [RectangleF](../../com.aspose.drawing/rectanglef).

**Returns:**
[PointF](../../com.aspose.drawing/pointf) - A [PointF](../../com.aspose.drawing/pointf) that represents the upper-left corner of this [RectangleF](../../com.aspose.drawing/rectanglef) structure.
### setLocation(PointF value) {#setLocation-com.aspose.drawing.PointF-}
```
public final void setLocation(PointF value)
```


يضبط إحداثيات الزاوية العلوية اليسرى لهذه بنية [RectangleF](../../com.aspose.drawing/rectanglef).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | [PointF](../../com.aspose.drawing/pointf) | إحداثيات الزاوية العلوية اليسرى لهذا الهيكل [RectangleF](../../com.aspose.drawing/rectanglef). |

### getWidth() {#getWidth--}
```
public final float getWidth()
```


يحصل على عرض هذه بنية RectangleF.

**Returns:**
float - عرض هذا الهيكل RectangleF.
### setWidth(float value) {#setWidth-float-}
```
public final void setWidth(float value)
```


يضبط عرض هذه بنية RectangleF.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | float | عرض هذا الهيكل RectangleF. |

### getHeight() {#getHeight--}
```
public final float getHeight()
```


يحصل على ارتفاع هذه بنية RectangleF.

**Returns:**
float - ارتفاع هذا الهيكل RectangleF.
### setHeight(float value) {#setHeight-float-}
```
public final void setHeight(float value)
```


يضبط ارتفاع هذه بنية RectangleF.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | float | ارتفاع هذا الهيكل RectangleF. |

### getSize() {#getSize--}
```
public final SizeF getSize()
```


يحصل على حجم هذا [RectangleF](../../com.aspose.drawing/rectanglef).

**Returns:**
[SizeF](../../com.aspose.drawing/sizef) - A [SizeF](../../com.aspose.drawing/sizef) that represents the width and height of this [RectangleF](../../com.aspose.drawing/rectanglef) structure.
### setSize(SizeF value) {#setSize-com.aspose.drawing.SizeF-}
```
public final void setSize(SizeF value)
```


يضبط حجم هذا [RectangleF](../../com.aspose.drawing/rectanglef).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| value | [SizeF](../../com.aspose.drawing/sizef) | حجم هذا [RectangleF](../../com.aspose.drawing/rectanglef). |

### getLeft() {#getLeft--}
```
public final float getLeft()
```


يحصل على إحداثي x للحافة اليسرى لهذه بنية RectangleF.

**Returns:**
float - الإحداثي السيني للحافة اليسرى لهذا الهيكل RectangleF.
### getTop() {#getTop--}
```
public final float getTop()
```


يحصل على إحداثي y للحد العلوي لهذا الهيكل RectangleF.

**Returns:**
float - الإحداثي الصادي للحافة العلوية لهذا الهيكل RectangleF.
### getRight() {#getRight--}
```
public final float getRight()
```


يحصل على إحداثي x الذي هو مجموع X والعرض لهذا الهيكل RectangleF.

**Returns:**
float - الإحداثي السيني الذي هو مجموع X والعرض لهذا الهيكل RectangleF.
### getBottom() {#getBottom--}
```
public final float getBottom()
```


يحصل على إحداثي y الذي هو مجموع Y والارتفاع لهذا الهيكل RectangleF.

**Returns:**
float - الإحداثي الصادي الذي هو مجموع Y والارتفاع لهذا الهيكل RectangleF.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### inflate(float x, float y) {#inflate-float-float-}
```
public final void inflate(float x, float y)
```


يوسع هذا الهيكل [RectangleF](../../com.aspose.drawing/rectanglef) بالمقدار المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| x | float | القيمة لتوسيع هذا الهيكل [RectangleF](../../com.aspose.drawing/rectanglef) أفقياً. |
| y | float | القيمة لتوسيع هذا الهيكل [RectangleF](../../com.aspose.drawing/rectanglef) عمودياً. |

### inflate(SizeF size) {#inflate-com.aspose.drawing.SizeF-}
```
public final void inflate(SizeF size)
```


يوسع هذا [RectangleF](../../com.aspose.drawing/rectanglef) بالمقدار المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| size | [SizeF](../../com.aspose.drawing/sizef) | القيمة لتوسيع هذا المستطيل. |

### intersect(RectangleF rect) {#intersect-com.aspose.drawing.RectangleF-}
```
public final void intersect(RectangleF rect)
```


يستبدل هذا الهيكل [RectangleF](../../com.aspose.drawing/rectanglef) بالتقاطع بينه وبين الهيكل [RectangleF](../../com.aspose.drawing/rectanglef) المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | [RectangleF](../../com.aspose.drawing/rectanglef) | المستطيل للتقاطع. |

### intersectsWith(RectangleF rect) {#intersectsWith-com.aspose.drawing.RectangleF-}
```
public final boolean intersectsWith(RectangleF rect)
```


يحدد ما إذا كان هذا المستطيل يتقاطع مع `rect`.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | [RectangleF](../../com.aspose.drawing/rectanglef) | المستطيل للاختبار. |

**Returns:**
boolean - تُعيد هذه الطريقة true إذا كان هناك أي تقاطع.
### offset(PointF pos) {#offset-com.aspose.drawing.PointF-}
```
public final void offset(PointF pos)
```


يضبط موقع هذا المستطيل بالمقدار المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| pos | [PointF](../../com.aspose.drawing/pointf) | القيمة لإزاحة الموقع. |

### offset(float x, float y) {#offset-float-float-}
```
public final void offset(float x, float y)
```


يضبط موقع هذا المستطيل بالمقدار المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| x | float | القيمة لإزاحة الموقع أفقياً. |
| y | float | القيمة لإزاحة الموقع عمودياً. |

### contains(float x, float y) {#contains-float-float-}
```
public final boolean contains(float x, float y)
```


يحدد ما إذا كانت النقطة المحددة موجودة داخل هذا الهيكل [RectangleF](../../com.aspose.drawing/rectanglef).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| x | float | الإحداثي السيني للنقطة للاختبار. |
| y | float | الإحداثي الصادي للنقطة للاختبار. |

**Returns:**
boolean - تُعيد هذه الطريقة `true` إذا كانت النقطة المحددة بـ x و y موجودة داخل هذا الهيكل [RectangleF](../../com.aspose.drawing/rectanglef)؛ وإلا `false`.
### contains(PointF pt) {#contains-com.aspose.drawing.PointF-}
```
public final boolean contains(PointF pt)
```


يحدد ما إذا كانت النقطة المحددة موجودة داخل هذا الهيكل [RectangleF](../../com.aspose.drawing/rectanglef).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| pt | [PointF](../../com.aspose.drawing/pointf) | الـ [PointF](../../com.aspose.drawing/pointf) للاختبار. |

**Returns:**
boolean - تُعيد هذه الطريقة `true` إذا كانت النقطة الممثلة بالمعامل pt موجودة داخل هذا الهيكل [RectangleF](../../com.aspose.drawing/rectanglef)؛ وإلا `false`.
### contains(RectangleF rect) {#contains-com.aspose.drawing.RectangleF-}
```
public final boolean contains(RectangleF rect)
```


يحدد ما إذا كانت المنطقة المستطيلة التي يمثلها `rect` موجودة بالكامل داخل هذا الهيكل [RectangleF](../../com.aspose.drawing/rectanglef).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | [RectangleF](../../com.aspose.drawing/rectanglef) | الـ [RectangleF](../../com.aspose.drawing/rectanglef) للاختبار. |

**Returns:**
منطقي - تُعيد هذه الطريقة `true` إذا كانت المنطقة المستطيلة التي يمثلها `rect` مُضمنة بالكامل داخل المنطقة المستطيلة التي يمثلها هذا [RectangleF](../../com.aspose.drawing/rectanglef)؛ وإلا `false`.
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


يحدد ما إذا كان الكائن المحدد Object يساوي هذه الحالة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| obj | java.lang.Object | الكائن للمقارنة مع هذه الحالة. |

**Returns:**
منطقي - `true` إذا كان الكائن المحدد مساوٍ لهذه الحالة؛ وإلا `false`.
### hashCode() {#hashCode--}
```
public int hashCode()
```


يرجع رمز تجزئة لهذه الحالة.

**Returns:**
عدد صحيح - رمز تجزئة لهذه الحالة، مناسب للاستخدام في خوارزميات التجزئة وهياكل البيانات مثل جدول التجزئة.
### equals(RectangleF other) {#equals-com.aspose.drawing.RectangleF-}
```
public final boolean equals(RectangleF other)
```


يفحص ما إذا كان الهيكل [RectangleF](../../com.aspose.drawing/rectanglef) الآخر له نفس الموقع والحجم لهذا الهيكل [RectangleF](../../com.aspose.drawing/rectanglef).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| other | [RectangleF](../../com.aspose.drawing/rectanglef) | مستطيل آخر للاختبار |

**Returns:**
منطقي - تُعيد هذه الطريقة `true` إذا كان هيكل [RectangleF](../../com.aspose.drawing/rectanglef) الآخر وخصائصه X وY والعرض والارتفاع مساوية للخصائص المقابلة لهذا الهيكل [RectangleF](../../com.aspose.drawing/rectanglef)؛ وإلا `false`.
### CloneTo(RectangleF that) {#CloneTo-com.aspose.drawing.RectangleF-}
```
public void CloneTo(RectangleF that)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| that | [RectangleF](../../com.aspose.drawing/rectanglef) |  |

### Clone() {#Clone--}
```
public RectangleF Clone()
```




**Returns:**
[RectangleF](../../com.aspose.drawing/rectanglef)
### clone() {#clone--}
```
public Object clone()
```




**Returns:**
java.lang.Object
