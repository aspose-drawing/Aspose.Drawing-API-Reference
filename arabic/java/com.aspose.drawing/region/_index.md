---
title: "Region"
second_title: "مرجع واجهة برمجة تطبيقات Aspose.Drawing for Java"
description: "يصف داخل الشكل الرسومي المكوّن من مستطيلات ومسارات."
type: docs
weight: 40
url: /ar/java/com.aspose.drawing/region/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable
```
public final class Region implements System.IDisposable
```

يصف داخل شكل رسومي مكوّن من مستطيلات ومسارات. لا يمكن وراثة هذه الفئة.
## المنشئات

| المنشئ | الوصف |
| --- | --- |
| [Region()](#Region--) | ينشئ مثيلًا جديدًا للفئة [Region](../../com.aspose.drawing/region). |
| [Region(RectangleF rect)](#Region-com.aspose.drawing.RectangleF-) | ينشئ مثيلًا جديدًا للفئة [Region](../../com.aspose.drawing/region) من البنية المحددة [RectangleF](../../com.aspose.drawing/rectanglef). |
| [Region(Rectangle rect)](#Region-com.aspose.drawing.Rectangle-) | ينشئ مثيلًا جديدًا للفئة [Region](../../com.aspose.drawing/region) من البنية المحددة [Rectangle](../../com.aspose.drawing/rectangle). |
| [Region(GraphicsPath path)](#Region-com.aspose.drawing.drawing2d.GraphicsPath-) | ينشئ مثيلًا جديدًا للفئة [Region](../../com.aspose.drawing/region) باستخدام [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) المحدد. |
| [Region(RegionData rgnData)](#Region-com.aspose.drawing.drawing2d.RegionData-) | ينشئ مثيلًا جديدًا للفئة [Region](../../com.aspose.drawing/region) من البيانات المحددة. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [dispose()](#dispose--) | يطلق جميع الموارد المستخدمة بواسطة هذا [Region](../../com.aspose.drawing/region). |
| [equals(Region region, Graphics g)](#equals-com.aspose.drawing.Region-com.aspose.drawing.Graphics-) | يفحص ما إذا كان [Region](../../com.aspose.drawing/region) المحدد مطابقًا لهذا [Region](../../com.aspose.drawing/region) على سطح الرسم المحدد. |
| [deepClone()](#deepClone--) | ينشئ نسخة مطابقة تمامًا من هذا [Region](../../com.aspose.drawing/region). |
| [makeInfinite()](#makeInfinite--) | يُهيئ هذا الكائن [Region](../../com.aspose.drawing/region) إلى داخل لا نهائي. |
| [makeEmpty()](#makeEmpty--) | يُهيئ هذا [Region](../../com.aspose.drawing/region) إلى داخل فارغ. |
| [intersect(RectangleF rect)](#intersect-com.aspose.drawing.RectangleF-) | يُحدّث هذا [Region](../../com.aspose.drawing/region) إلى تقاطع نفسه مع البنية المحددة [RectangleF](../../com.aspose.drawing/rectanglef). |
| [intersect(Rectangle rect)](#intersect-com.aspose.drawing.Rectangle-) | يُحدّث هذا [Region](../../com.aspose.drawing/region) إلى تقاطع نفسه مع البنية المحددة [Rectangle](../../com.aspose.drawing/rectangle). |
| [intersect(GraphicsPath path)](#intersect-com.aspose.drawing.drawing2d.GraphicsPath-) | يُحدّث هذا [Region](../../com.aspose.drawing/region) إلى تقاطع نفسه مع [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) المحدد. |
| [intersect(Region region)](#intersect-com.aspose.drawing.Region-) | يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) إلى تقاطع نفسه مع [Region](../../com.aspose.drawing/region) المحدد. |
| [union(RectangleF rect)](#union-com.aspose.drawing.RectangleF-) | يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) إلى اتحاد نفسه مع بنية [RectangleF](../../com.aspose.drawing/rectanglef) المحددة. |
| [union(Rectangle rect)](#union-com.aspose.drawing.Rectangle-) | يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) إلى اتحاد نفسه مع بنية [Rectangle](../../com.aspose.drawing/rectangle) المحددة. |
| [union(GraphicsPath path)](#union-com.aspose.drawing.drawing2d.GraphicsPath-) | يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) إلى اتحاد نفسه مع [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) المحدد. |
| [union(Region region)](#union-com.aspose.drawing.Region-) | يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) إلى اتحاد نفسه مع [Region](../../com.aspose.drawing/region) المحدد. |
| [getRegionData()](#getRegionData--) | يعيد كائن [RegionData](../../com.aspose.drawing.drawing2d/regiondata) الذي يمثل المعلومات التي تصف هذا [Region](../../com.aspose.drawing/region). |
| [xor(RectangleF rect)](#xor-com.aspose.drawing.RectangleF-) | يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) إلى الاتحاد مع استبعاد تقاطع نفسه مع بنية [RectangleF](../../com.aspose.drawing/rectanglef) المحددة. |
| [xor(Rectangle rect)](#xor-com.aspose.drawing.Rectangle-) | يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) إلى الاتحاد مع استبعاد تقاطع نفسه مع بنية [Rectangle](../../com.aspose.drawing/rectangle) المحددة. |
| [xor(GraphicsPath path)](#xor-com.aspose.drawing.drawing2d.GraphicsPath-) | يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) إلى الاتحاد مع استبعاد تقاطع نفسه مع [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) المحدد. |
| [xor(Region region)](#xor-com.aspose.drawing.Region-) | يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) إلى الاتحاد مع استبعاد تقاطع نفسه مع [Region](../../com.aspose.drawing/region) المحدد. |
| [exclude(RectangleF rect)](#exclude-com.aspose.drawing.RectangleF-) | يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) ليحتوي فقط على الجزء الداخلي منه الذي لا يتقاطع مع بنية [RectangleF](../../com.aspose.drawing/rectanglef) المحددة. |
| [exclude(Rectangle rect)](#exclude-com.aspose.drawing.Rectangle-) | يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) ليحتوي فقط على الجزء الداخلي منه الذي لا يتقاطع مع بنية [Rectangle](../../com.aspose.drawing/rectangle) المحددة. |
| [exclude(GraphicsPath path)](#exclude-com.aspose.drawing.drawing2d.GraphicsPath-) | يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) ليحتوي فقط على الجزء الداخلي منه الذي لا يتقاطع مع [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) المحدد. |
| [exclude(Region region)](#exclude-com.aspose.drawing.Region-) | يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) ليحتوي فقط على الجزء الداخلي منه الذي لا يتقاطع مع [Region](../../com.aspose.drawing/region) المحدد. |
| [complement(RectangleF rect)](#complement-com.aspose.drawing.RectangleF-) | يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) ليحتوي على الجزء من بنية [RectangleF](../../com.aspose.drawing/rectanglef) المحددة الذي لا يتقاطع مع هذا [Region](../../com.aspose.drawing/region). |
| [complement(Rectangle rect)](#complement-com.aspose.drawing.Rectangle-) | يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) ليحتوي على الجزء من بنية [Rectangle](../../com.aspose.drawing/rectangle) المحددة الذي لا يتقاطع مع هذا [Region](../../com.aspose.drawing/region). |
| [complement(GraphicsPath path)](#complement-com.aspose.drawing.drawing2d.GraphicsPath-) | يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) ليحتوي على الجزء من [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) المحدد الذي لا يتقاطع مع هذا [Region](../../com.aspose.drawing/region). |
| [complement(Region region)](#complement-com.aspose.drawing.Region-) | يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) ليحتوي على الجزء من [Region](../../com.aspose.drawing/region) المحدد الذي لا يتقاطع مع هذا [Region](../../com.aspose.drawing/region). |
| [translate(float dx, float dy)](#translate-float-float-) | يقوم بإزاحة إحداثيات هذا [Region](../../com.aspose.drawing/region) بالمقدار المحدد. |
| [translate(int dx, int dy)](#translate-int-int-) | يقوم بإزاحة إحداثيات هذا [Region](../../com.aspose.drawing/region) بالمقدار المحدد. |
| [transform(Matrix matrix)](#transform-com.aspose.drawing.drawing2d.Matrix-) | يقوم بتحويل هذا [Region](../../com.aspose.drawing/region) باستخدام [Matrix](../../com.aspose.drawing.drawing2d/matrix) المحدد. |
| [getBounds(Graphics g)](#getBounds-com.aspose.drawing.Graphics-) | يحصل على بنية [RectangleF](../../com.aspose.drawing/rectanglef) تمثل مستطيلًا يحد هذا [Region](../../com.aspose.drawing/region) على سطح الرسم لكائن [Graphics](../../com.aspose.drawing/graphics). |
| [getRegionScans(Matrix matrix)](#getRegionScans-com.aspose.drawing.drawing2d.Matrix-) | يعيد مصفوفة من بنى [RectangleF](../../com.aspose.drawing/rectanglef) التي تقرب هذا [Region](../../com.aspose.drawing/region) بعد تطبيق التحويل بالمصفوفة المحددة. |
| [isEmpty(Graphics g)](#isEmpty-com.aspose.drawing.Graphics-) | يفحص ما إذا كان هذا [Region](../../com.aspose.drawing/region) يحتوي على داخلية فارغة على سطح الرسم المحدد. |
| [isInfinite(Graphics g)](#isInfinite-com.aspose.drawing.Graphics-) | يفحص ما إذا كان هذا [Region](../../com.aspose.drawing/region) يحتوي على داخلية لا نهائية على سطح الرسم المحدد. |
| [isVisible(float x, float y)](#isVisible-float-float-) | يفحص ما إذا كانت النقطة المحددة موجودة داخل هذا [Region](../../com.aspose.drawing/region). |
| [isVisible(PointF point)](#isVisible-com.aspose.drawing.PointF-) | يفحص ما إذا كانت بنية [PointF](../../com.aspose.drawing/pointf) المحددة موجودة داخل هذا [Region](../../com.aspose.drawing/region). |
| [isVisible(float x, float y, Graphics g)](#isVisible-float-float-com.aspose.drawing.Graphics-) | يفحص ما إذا كانت النقطة المحددة موجودة داخل هذا [Region](../../com.aspose.drawing/region) عند رسمها باستخدام الـ [Graphics](../../com.aspose.drawing/graphics) المحدد. |
| [isVisible(PointF point, Graphics g)](#isVisible-com.aspose.drawing.PointF-com.aspose.drawing.Graphics-) | يفحص ما إذا كانت بنية [PointF](../../com.aspose.drawing/pointf) المحددة موجودة داخل هذا [Region](../../com.aspose.drawing/region) عند رسمها باستخدام الـ [Graphics](../../com.aspose.drawing/graphics) المحدد. |
| [isVisible(float x, float y, float width, float height)](#isVisible-float-float-float-float-) | يفحص ما إذا كان أي جزء من المستطيل المحدد موجود داخل هذا [Region](../../com.aspose.drawing/region). |
| [isVisible(RectangleF rect)](#isVisible-com.aspose.drawing.RectangleF-) | يفحص ما إذا كان أي جزء من بنية [RectangleF](../../com.aspose.drawing/rectanglef) المحددة موجود داخل هذا [Region](../../com.aspose.drawing/region). |
| [isVisible(float x, float y, float width, float height, Graphics g)](#isVisible-float-float-float-float-com.aspose.drawing.Graphics-) | يفحص ما إذا كان أي جزء من المستطيل المحدد موجود داخل هذا [Region](../../com.aspose.drawing/region) عند رسمه باستخدام الـ [Graphics](../../com.aspose.drawing/graphics) المحدد. |
| [isVisible(RectangleF rect, Graphics g)](#isVisible-com.aspose.drawing.RectangleF-com.aspose.drawing.Graphics-) | يفحص ما إذا كان أي جزء من بنية [RectangleF](../../com.aspose.drawing/rectanglef) المحددة موجود داخل هذا [Region](../../com.aspose.drawing/region) عند رسمه باستخدام الـ [Graphics](../../com.aspose.drawing/graphics) المحدد. |
| [isVisible(int x, int y, Graphics g)](#isVisible-int-int-com.aspose.drawing.Graphics-) | يفحص ما إذا كانت النقطة المحددة موجودة داخل كائن [Region](../../com.aspose.drawing/region) عند رسمه باستخدام كائن [Graphics](../../com.aspose.drawing/graphics) المحدد. |
| [isVisible(Point point)](#isVisible-com.aspose.drawing.Point-) | يفحص ما إذا كانت بنية [Point](../../com.aspose.drawing/point) المحددة موجودة داخل هذا [Region](../../com.aspose.drawing/region). |
| [isVisible(Point point, Graphics g)](#isVisible-com.aspose.drawing.Point-com.aspose.drawing.Graphics-) | يفحص ما إذا كانت بنية [Point](../../com.aspose.drawing/point) المحددة موجودة داخل هذا [Region](../../com.aspose.drawing/region) عند رسمها باستخدام الـ [Graphics](../../com.aspose.drawing/graphics) المحدد. |
| [isVisible(int x, int y, int width, int height)](#isVisible-int-int-int-int-) | يفحص ما إذا كان أي جزء من المستطيل المحدد موجود داخل هذا [Region](../../com.aspose.drawing/region). |
| [isVisible(Rectangle rect)](#isVisible-com.aspose.drawing.Rectangle-) | يفحص ما إذا كان أي جزء من بنية [Rectangle](../../com.aspose.drawing/rectangle) المحددة موجود داخل هذا [Region](../../com.aspose.drawing/region). |
| [isVisible(int x, int y, int width, int height, Graphics g)](#isVisible-int-int-int-int-com.aspose.drawing.Graphics-) | يفحص ما إذا كان أي جزء من المستطيل المحدد موجود داخل هذا [Region](../../com.aspose.drawing/region) عند رسمه باستخدام الـ [Graphics](../../com.aspose.drawing/graphics) المحدد. |
| [isVisible(Rectangle rect, Graphics g)](#isVisible-com.aspose.drawing.Rectangle-com.aspose.drawing.Graphics-) | يفحص ما إذا كان أي جزء من بنية [Rectangle](../../com.aspose.drawing/rectangle) المحددة موجود داخل هذا [Region](../../com.aspose.drawing/region) عند رسمه باستخدام الـ [Graphics](../../com.aspose.drawing/graphics) المحدد. |
### Region() {#Region--}
```
public Region()
```


ينشئ مثيلًا جديدًا للفئة [Region](../../com.aspose.drawing/region).

### Region(RectangleF rect) {#Region-com.aspose.drawing.RectangleF-}
```
public Region(RectangleF rect)
```


ينشئ مثيلًا جديدًا للفئة [Region](../../com.aspose.drawing/region) من البنية المحددة [RectangleF](../../com.aspose.drawing/rectanglef).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | [RectangleF](../../com.aspose.drawing/rectanglef) | بنية [RectangleF](../../com.aspose.drawing/rectanglef) التي تحدد داخلية الـ [Region](../../com.aspose.drawing/region) الجديد. |

### Region(Rectangle rect) {#Region-com.aspose.drawing.Rectangle-}
```
public Region(Rectangle rect)
```


ينشئ مثيلًا جديدًا للفئة [Region](../../com.aspose.drawing/region) من البنية المحددة [Rectangle](../../com.aspose.drawing/rectangle).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | [Rectangle](../../com.aspose.drawing/rectangle) | بنية [Rectangle](../../com.aspose.drawing/rectangle) التي تحدد داخلية الـ [Region](../../com.aspose.drawing/region) الجديد. |

### Region(GraphicsPath path) {#Region-com.aspose.drawing.drawing2d.GraphicsPath-}
```
public Region(GraphicsPath path)
```


ينشئ مثيلًا جديدًا للفئة [Region](../../com.aspose.drawing/region) باستخدام [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| path | [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) | كائن [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) الذي يحدد الـ [Region](../../com.aspose.drawing/region) الجديد. |

### Region(RegionData rgnData) {#Region-com.aspose.drawing.drawing2d.RegionData-}
```
public Region(RegionData rgnData)
```


ينشئ مثيلًا جديدًا للفئة [Region](../../com.aspose.drawing/region) من البيانات المحددة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rgnData | [RegionData](../../com.aspose.drawing.drawing2d/regiondata) | كائن [RegionData](../../com.aspose.drawing.drawing2d/regiondata) الذي يحدد داخلية الـ [Region](../../com.aspose.drawing/region) الجديد. |

### dispose() {#dispose--}
```
public void dispose()
```


يطلق جميع الموارد المستخدمة بواسطة هذا [Region](../../com.aspose.drawing/region).

### equals(Region region, Graphics g) {#equals-com.aspose.drawing.Region-com.aspose.drawing.Graphics-}
```
public boolean equals(Region region, Graphics g)
```


يفحص ما إذا كان [Region](../../com.aspose.drawing/region) المحدد مطابقًا لهذا [Region](../../com.aspose.drawing/region) على سطح الرسم المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| region | [Region](../../com.aspose.drawing/region) | الـ [Region](../../com.aspose.drawing/region) للاختبار. |
| g | [Graphics](../../com.aspose.drawing/graphics) | كائن [Graphics](../../com.aspose.drawing/graphics) الذي يمثل سطح رسم. |

**Returns:**
boolean - true إذا كانت داخلية المنطقة مطابقة لداخلية هذه المنطقة عندما يتم تطبيق التحويل المرتبط بالمعامل `g`؛ وإلا false.
### deepClone() {#deepClone--}
```
public Region deepClone()
```


ينشئ نسخة مطابقة تمامًا من هذا [Region](../../com.aspose.drawing/region).

**Returns:**
[Region](../../com.aspose.drawing/region) - The [Region](../../com.aspose.drawing/region) that this method creates.
### makeInfinite() {#makeInfinite--}
```
public void makeInfinite()
```


يُهيئ هذا الكائن [Region](../../com.aspose.drawing/region) إلى داخل لا نهائي.

### makeEmpty() {#makeEmpty--}
```
public void makeEmpty()
```


يُهيئ هذا [Region](../../com.aspose.drawing/region) إلى داخل فارغ.

### intersect(RectangleF rect) {#intersect-com.aspose.drawing.RectangleF-}
```
public void intersect(RectangleF rect)
```


يُحدّث هذا [Region](../../com.aspose.drawing/region) إلى تقاطع نفسه مع البنية المحددة [RectangleF](../../com.aspose.drawing/rectanglef).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | [RectangleF](../../com.aspose.drawing/rectanglef) | بنية [RectangleF](../../com.aspose.drawing/rectanglef) للتقاطع مع هذا [Region](../../com.aspose.drawing/region). |

### intersect(Rectangle rect) {#intersect-com.aspose.drawing.Rectangle-}
```
public void intersect(Rectangle rect)
```


يُحدّث هذا [Region](../../com.aspose.drawing/region) إلى تقاطع نفسه مع البنية المحددة [Rectangle](../../com.aspose.drawing/rectangle).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | [Rectangle](../../com.aspose.drawing/rectangle) | بنية [Rectangle](../../com.aspose.drawing/rectangle) للتقاطع مع هذا [Region](../../com.aspose.drawing/region). |

### intersect(GraphicsPath path) {#intersect-com.aspose.drawing.drawing2d.GraphicsPath-}
```
public void intersect(GraphicsPath path)
```


يُحدّث هذا [Region](../../com.aspose.drawing/region) إلى تقاطع نفسه مع [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| path | [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) | كائن [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) للتقاطع مع هذا [Region](../../com.aspose.drawing/region). |

### intersect(Region region) {#intersect-com.aspose.drawing.Region-}
```
public void intersect(Region region)
```


يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) إلى تقاطع نفسه مع [Region](../../com.aspose.drawing/region) المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| region | [Region](../../com.aspose.drawing/region) | الـ [Region](../../com.aspose.drawing/region) للتقاطع مع هذا [Region](../../com.aspose.drawing/region). |

### union(RectangleF rect) {#union-com.aspose.drawing.RectangleF-}
```
public void union(RectangleF rect)
```


يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) إلى اتحاد نفسه مع بنية [RectangleF](../../com.aspose.drawing/rectanglef) المحددة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
|  | rect | [RectangleF](../../com.aspose.drawing/rectanglef) | الـ [RectangleF](../../com.aspose.drawing/rectanglef) بنية للتوحيد مع هذا [Region](../../com.aspose.drawing/region). |

--------------------

الاتحاد يترك المنطقة اللانهائية كغير نهائية. |

### union(Rectangle rect) {#union-com.aspose.drawing.Rectangle-}
```
public void union(Rectangle rect)
```


يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) إلى اتحاد نفسه مع بنية [Rectangle](../../com.aspose.drawing/rectangle) المحددة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
|  | rect | [Rectangle](../../com.aspose.drawing/rectangle) | الـ [Rectangle](../../com.aspose.drawing/rectangle) بنية للتوحيد مع هذا [Region](../../com.aspose.drawing/region). |

--------------------

الاتحاد يترك المنطقة اللانهائية كغير نهائية. |

### union(GraphicsPath path) {#union-com.aspose.drawing.drawing2d.GraphicsPath-}
```
public void union(GraphicsPath path)
```


يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) إلى اتحاد نفسه مع [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
|  | path | [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) | الـ [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) للتوحيد مع هذا [Region](../../com.aspose.drawing/region). |

--------------------

الاتحاد يترك المنطقة اللانهائية كغير نهائية. |

### union(Region region) {#union-com.aspose.drawing.Region-}
```
public void union(Region region)
```


يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) إلى اتحاد نفسه مع [Region](../../com.aspose.drawing/region) المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
|  | region | [Region](../../com.aspose.drawing/region) | الـ [Region](../../com.aspose.drawing/region) للتوحيد مع هذا [Region](../../com.aspose.drawing/region). |

--------------------

الاتحاد يترك المنطقة اللانهائية كغير نهائية. |

### getRegionData() {#getRegionData--}
```
public RegionData getRegionData()
```


يعيد كائن [RegionData](../../com.aspose.drawing.drawing2d/regiondata) الذي يمثل المعلومات التي تصف هذا [Region](../../com.aspose.drawing/region).

**Returns:**
[RegionData](../../com.aspose.drawing.drawing2d/regiondata) - A [RegionData](../../com.aspose.drawing.drawing2d/regiondata) that represents the information that describes this [Region](../../com.aspose.drawing/region).
### xor(RectangleF rect) {#xor-com.aspose.drawing.RectangleF-}
```
public void xor(RectangleF rect)
```


يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) إلى الاتحاد مع استبعاد تقاطع نفسه مع بنية [RectangleF](../../com.aspose.drawing/rectanglef) المحددة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | [RectangleF](../../com.aspose.drawing/rectanglef) | الـ [RectangleF](../../com.aspose.drawing/rectanglef) بنية لـ `M:Region.Xor(Drawing2D.GraphicsPath)` مع هذا [Region](../../com.aspose.drawing/region). |

### xor(Rectangle rect) {#xor-com.aspose.drawing.Rectangle-}
```
public void xor(Rectangle rect)
```


يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) إلى الاتحاد مع استبعاد تقاطع نفسه مع بنية [Rectangle](../../com.aspose.drawing/rectangle) المحددة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | [Rectangle](../../com.aspose.drawing/rectangle) | الـ [Rectangle](../../com.aspose.drawing/rectangle) بنية لـ `M:Region.Xor(Rectangle)` مع هذا [Region](../../com.aspose.drawing/region). |

### xor(GraphicsPath path) {#xor-com.aspose.drawing.drawing2d.GraphicsPath-}
```
public void xor(GraphicsPath path)
```


يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) إلى الاتحاد مع استبعاد تقاطع نفسه مع [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| path | [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) | الـ [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) لـ `M:Region.Xor(GraphicsPath)` مع هذا [Region](../../com.aspose.drawing/region). |

### xor(Region region) {#xor-com.aspose.drawing.Region-}
```
public void xor(Region region)
```


يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) إلى الاتحاد مع استبعاد تقاطع نفسه مع [Region](../../com.aspose.drawing/region) المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| region | [Region](../../com.aspose.drawing/region) | الـ [Region](../../com.aspose.drawing/region) لـ `M:Region.Xor(Region)` مع هذا [Region](../../com.aspose.drawing/region). |

### exclude(RectangleF rect) {#exclude-com.aspose.drawing.RectangleF-}
```
public void exclude(RectangleF rect)
```


يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) ليحتوي فقط على الجزء الداخلي منه الذي لا يتقاطع مع بنية [RectangleF](../../com.aspose.drawing/rectanglef) المحددة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | [RectangleF](../../com.aspose.drawing/rectanglef) | الـ [RectangleF](../../com.aspose.drawing/rectanglef) بنية لاستبعادها من هذا [Region](../../com.aspose.drawing/region). |

### exclude(Rectangle rect) {#exclude-com.aspose.drawing.Rectangle-}
```
public void exclude(Rectangle rect)
```


يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) ليحتوي فقط على الجزء الداخلي منه الذي لا يتقاطع مع بنية [Rectangle](../../com.aspose.drawing/rectangle) المحددة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | [Rectangle](../../com.aspose.drawing/rectangle) | الـ [Rectangle](../../com.aspose.drawing/rectangle) بنية لاستبعادها من هذا [Region](../../com.aspose.drawing/region). |

### exclude(GraphicsPath path) {#exclude-com.aspose.drawing.drawing2d.GraphicsPath-}
```
public void exclude(GraphicsPath path)
```


يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) ليحتوي فقط على الجزء الداخلي منه الذي لا يتقاطع مع [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| path | [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) | الـ [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) لاستبعادها من هذا [Region](../../com.aspose.drawing/region). |

### exclude(Region region) {#exclude-com.aspose.drawing.Region-}
```
public void exclude(Region region)
```


يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) ليحتوي فقط على الجزء الداخلي منه الذي لا يتقاطع مع [Region](../../com.aspose.drawing/region) المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| region | [Region](../../com.aspose.drawing/region) | الـ [Region](../../com.aspose.drawing/region) لاستبعادها من هذا [Region](../../com.aspose.drawing/region). |

### complement(RectangleF rect) {#complement-com.aspose.drawing.RectangleF-}
```
public void complement(RectangleF rect)
```


يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) ليحتوي على الجزء من بنية [RectangleF](../../com.aspose.drawing/rectanglef) المحددة الذي لا يتقاطع مع هذا [Region](../../com.aspose.drawing/region).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | [RectangleF](../../com.aspose.drawing/rectanglef) | الـ [RectangleF](../../com.aspose.drawing/rectanglef) بنية لتكملة هذا [Region](../../com.aspose.drawing/region). |

### complement(Rectangle rect) {#complement-com.aspose.drawing.Rectangle-}
```
public void complement(Rectangle rect)
```


يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) ليحتوي على الجزء من بنية [Rectangle](../../com.aspose.drawing/rectangle) المحددة الذي لا يتقاطع مع هذا [Region](../../com.aspose.drawing/region).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | [Rectangle](../../com.aspose.drawing/rectangle) | الـ [Rectangle](../../com.aspose.drawing/rectangle) بنية لتكملة هذا [Region](../../com.aspose.drawing/region). |

### complement(GraphicsPath path) {#complement-com.aspose.drawing.drawing2d.GraphicsPath-}
```
public void complement(GraphicsPath path)
```


يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) ليحتوي على الجزء من [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) المحدد الذي لا يتقاطع مع هذا [Region](../../com.aspose.drawing/region).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| path | [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) | الـ [GraphicsPath](../../com.aspose.drawing.drawing2d/graphicspath) لتكملة هذا [Region](../../com.aspose.drawing/region). |

### complement(Region region) {#complement-com.aspose.drawing.Region-}
```
public void complement(Region region)
```


يقوم بتحديث هذا [Region](../../com.aspose.drawing/region) ليحتوي على الجزء من [Region](../../com.aspose.drawing/region) المحدد الذي لا يتقاطع مع هذا [Region](../../com.aspose.drawing/region).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| region | [Region](../../com.aspose.drawing/region) | كائن الـ [Region](../../com.aspose.drawing/region) لتكملة كائن الـ [Region](../../com.aspose.drawing/region). |

### translate(float dx, float dy) {#translate-float-float-}
```
public void translate(float dx, float dy)
```


يقوم بإزاحة إحداثيات هذا [Region](../../com.aspose.drawing/region) بالمقدار المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| dx | float | القيمة لإزاحة هذا [Region](../../com.aspose.drawing/region) أفقياً. |
| dy | float | القيمة لإزاحة هذا [Region](../../com.aspose.drawing/region) عمودياً. |

### translate(int dx, int dy) {#translate-int-int-}
```
public void translate(int dx, int dy)
```


يقوم بإزاحة إحداثيات هذا [Region](../../com.aspose.drawing/region) بالمقدار المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| dx | int | القيمة لإزاحة هذا [Region](../../com.aspose.drawing/region) أفقياً |
| dy | int | القيمة لإزاحة هذا [Region](../../com.aspose.drawing/region) عمودياً. |

### transform(Matrix matrix) {#transform-com.aspose.drawing.drawing2d.Matrix-}
```
public void transform(Matrix matrix)
```


يقوم بتحويل هذا [Region](../../com.aspose.drawing/region) باستخدام [Matrix](../../com.aspose.drawing.drawing2d/matrix) المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| matrix | [Matrix](../../com.aspose.drawing.drawing2d/matrix) | الـ [Matrix](../../com.aspose.drawing.drawing2d/matrix) التي يتم من خلالها تحويل هذا [Region](../../com.aspose.drawing/region). |

### getBounds(Graphics g) {#getBounds-com.aspose.drawing.Graphics-}
```
public RectangleF getBounds(Graphics g)
```


يحصل على بنية [RectangleF](../../com.aspose.drawing/rectanglef) تمثل مستطيلًا يحد هذا [Region](../../com.aspose.drawing/region) على سطح الرسم لكائن [Graphics](../../com.aspose.drawing/graphics).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| g | [Graphics](../../com.aspose.drawing/graphics) | الـ [Graphics](../../com.aspose.drawing/graphics) التي يُرسم عليها هذا [Region](../../com.aspose.drawing/region). |

**Returns:**
[RectangleF](../../com.aspose.drawing/rectanglef) - A [RectangleF](../../com.aspose.drawing/rectanglef) structure that represents the bounding rectangle for this [Region](../../com.aspose.drawing/region) on the specified drawing surface.
### getRegionScans(Matrix matrix) {#getRegionScans-com.aspose.drawing.drawing2d.Matrix-}
```
public RectangleF[] getRegionScans(Matrix matrix)
```


يعيد مصفوفة من بنى [RectangleF](../../com.aspose.drawing/rectanglef) التي تقرب هذا [Region](../../com.aspose.drawing/region) بعد تطبيق التحويل بالمصفوفة المحددة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| matrix | [Matrix](../../com.aspose.drawing.drawing2d/matrix) | مصفوفة [Matrix](../../com.aspose.drawing.drawing2d/matrix) تمثّل تحويلًا هندسيًا لتطبيقه على المنطقة. |

**Returns:**
com.aspose.drawing.RectangleF[] - مصفوفة من بنى [RectangleF](../../com.aspose.drawing/rectanglef) التي تقرب هذا [Region](../../com.aspose.drawing/region) بعد تطبيق تحويل المصفوفة المحدد.
### isEmpty(Graphics g) {#isEmpty-com.aspose.drawing.Graphics-}
```
public boolean isEmpty(Graphics g)
```


يفحص ما إذا كان هذا [Region](../../com.aspose.drawing/region) يحتوي على داخلية فارغة على سطح الرسم المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| g | [Graphics](../../com.aspose.drawing/graphics) | كائن [Graphics](../../com.aspose.drawing/graphics) الذي يمثل سطح رسم. |

**Returns:**
منطقي - true إذا كان داخل هذا [Region](../../com.aspose.drawing/region) فارغًا عندما يتم تطبيق التحويل المرتبط بـ `g`؛ وإلا، false.
### isInfinite(Graphics g) {#isInfinite-com.aspose.drawing.Graphics-}
```
public boolean isInfinite(Graphics g)
```


يفحص ما إذا كان هذا [Region](../../com.aspose.drawing/region) يحتوي على داخلية لا نهائية على سطح الرسم المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| g | [Graphics](../../com.aspose.drawing/graphics) | كائن [Graphics](../../com.aspose.drawing/graphics) الذي يمثل سطح رسم. |

**Returns:**
منطقي - true إذا كان داخل هذا [Region](../../com.aspose.drawing/region) لا نهائيًا عندما يتم تطبيق التحويل المرتبط بـ `g`؛ وإلا، false.
### isVisible(float x, float y) {#isVisible-float-float-}
```
public boolean isVisible(float x, float y)
```


يفحص ما إذا كانت النقطة المحددة موجودة داخل هذا [Region](../../com.aspose.drawing/region).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| x | float | الإحداثي السيني للنقطة التي سيتم اختبارها. |
| y | float | الإحداثي الصادي للنقطة للاختبار. |

**Returns:**
منطقي - true عندما تكون النقطة المحددة موجودة داخل هذا [Region](../../com.aspose.drawing/region)؛ وإلا، false.
### isVisible(PointF point) {#isVisible-com.aspose.drawing.PointF-}
```
public boolean isVisible(PointF point)
```


يفحص ما إذا كانت بنية [PointF](../../com.aspose.drawing/pointf) المحددة موجودة داخل هذا [Region](../../com.aspose.drawing/region).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| point | [PointF](../../com.aspose.drawing/pointf) | الـ [PointF](../../com.aspose.drawing/pointf) الهيكل لاختباره. |

**Returns:**
منطقي - true عندما تكون `point` موجودة داخل هذا [Region](../../com.aspose.drawing/region)؛ وإلا، false.
### isVisible(float x, float y, Graphics g) {#isVisible-float-float-com.aspose.drawing.Graphics-}
```
public boolean isVisible(float x, float y, Graphics g)
```


يفحص ما إذا كانت النقطة المحددة موجودة داخل هذا [Region](../../com.aspose.drawing/region) عند رسمها باستخدام الـ [Graphics](../../com.aspose.drawing/graphics) المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| x | float | الإحداثي السيني للنقطة التي سيتم اختبارها. |
| y | float | الإحداثي الصادي للنقطة للاختبار. |
| g | [Graphics](../../com.aspose.drawing/graphics) | كائن [Graphics](../../com.aspose.drawing/graphics) يمثل سياق رسومي. |

**Returns:**
منطقي - true عندما تكون النقطة المحددة موجودة داخل هذا [Region](../../com.aspose.drawing/region)؛ وإلا، false.
### isVisible(PointF point, Graphics g) {#isVisible-com.aspose.drawing.PointF-com.aspose.drawing.Graphics-}
```
public boolean isVisible(PointF point, Graphics g)
```


يفحص ما إذا كانت بنية [PointF](../../com.aspose.drawing/pointf) المحددة موجودة داخل هذا [Region](../../com.aspose.drawing/region) عند رسمها باستخدام الـ [Graphics](../../com.aspose.drawing/graphics) المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| point | [PointF](../../com.aspose.drawing/pointf) | الـ [PointF](../../com.aspose.drawing/pointf) الهيكل لاختباره. |
| g | [Graphics](../../com.aspose.drawing/graphics) | كائن [Graphics](../../com.aspose.drawing/graphics) يمثل سياق رسومي. |

**Returns:**
منطقي - true عندما تكون `point` موجودة داخل هذا [Region](../../com.aspose.drawing/region)؛ وإلا، false.
### isVisible(float x, float y, float width, float height) {#isVisible-float-float-float-float-}
```
public boolean isVisible(float x, float y, float width, float height)
```


يفحص ما إذا كان أي جزء من المستطيل المحدد موجود داخل هذا [Region](../../com.aspose.drawing/region).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| x | float | الإحداثي السيني للزاوية العليا اليسرى للمستطيل لاختباره. |
| y | float | الإحداثي الصادي للزاوية العليا اليسرى للمستطيل لاختباره. |
| العرض | float | عرض المستطيل لاختباره. |
| الارتفاع | float | ارتفاع المستطيل لاختباره. |

**Returns:**
منطقي - true عندما يكون أي جزء من المستطيل المحدد موجودًا داخل كائن [Region](../../com.aspose.drawing/region) هذا؛ وإلا، false.
### isVisible(RectangleF rect) {#isVisible-com.aspose.drawing.RectangleF-}
```
public boolean isVisible(RectangleF rect)
```


يفحص ما إذا كان أي جزء من بنية [RectangleF](../../com.aspose.drawing/rectanglef) المحددة موجود داخل هذا [Region](../../com.aspose.drawing/region).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | [RectangleF](../../com.aspose.drawing/rectanglef) | الـ [RectangleF](../../com.aspose.drawing/rectanglef) الهيكل لاختباره. |

**Returns:**
منطقي - true عندما يكون أي جزء من `rect` موجودًا داخل هذا [Region](../../com.aspose.drawing/region)؛ وإلا، false.
### isVisible(float x, float y, float width, float height, Graphics g) {#isVisible-float-float-float-float-com.aspose.drawing.Graphics-}
```
public boolean isVisible(float x, float y, float width, float height, Graphics g)
```


يفحص ما إذا كان أي جزء من المستطيل المحدد موجود داخل هذا [Region](../../com.aspose.drawing/region) عند رسمه باستخدام الـ [Graphics](../../com.aspose.drawing/graphics) المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| x | float | الإحداثي السيني للزاوية العليا اليسرى للمستطيل لاختباره. |
| y | float | الإحداثي الصادي للزاوية العليا اليسرى للمستطيل لاختباره. |
| العرض | float | عرض المستطيل لاختباره. |
| الارتفاع | float | ارتفاع المستطيل لاختباره. |
| g | [Graphics](../../com.aspose.drawing/graphics) | كائن [Graphics](../../com.aspose.drawing/graphics) يمثل سياق رسومي. |

**Returns:**
منطقي - true عندما يكون أي جزء من المستطيل المحدد موجودًا داخل هذا [Region](../../com.aspose.drawing/region)؛ وإلا، false.
### isVisible(RectangleF rect, Graphics g) {#isVisible-com.aspose.drawing.RectangleF-com.aspose.drawing.Graphics-}
```
public boolean isVisible(RectangleF rect, Graphics g)
```


يفحص ما إذا كان أي جزء من بنية [RectangleF](../../com.aspose.drawing/rectanglef) المحددة موجود داخل هذا [Region](../../com.aspose.drawing/region) عند رسمه باستخدام الـ [Graphics](../../com.aspose.drawing/graphics) المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | [RectangleF](../../com.aspose.drawing/rectanglef) | الـ [RectangleF](../../com.aspose.drawing/rectanglef) الهيكل لاختباره. |
| g | [Graphics](../../com.aspose.drawing/graphics) | كائن [Graphics](../../com.aspose.drawing/graphics) يمثل سياق رسومي. |

**Returns:**
منطقي - true عندما تكون `rect` موجودة داخل هذا [Region](../../com.aspose.drawing/region)؛ وإلا، false.
### isVisible(int x, int y, Graphics g) {#isVisible-int-int-com.aspose.drawing.Graphics-}
```
public boolean isVisible(int x, int y, Graphics g)
```


يفحص ما إذا كانت النقطة المحددة موجودة داخل كائن [Region](../../com.aspose.drawing/region) عند رسمه باستخدام كائن [Graphics](../../com.aspose.drawing/graphics) المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| x | int | الإحداثي السيني للنقطة التي سيتم اختبارها. |
| y | int | الإحداثي الصادي للنقطة للاختبار. |
| g | [Graphics](../../com.aspose.drawing/graphics) | كائن [Graphics](../../com.aspose.drawing/graphics) يمثل سياق رسومي. |

**Returns:**
منطقي - true عندما تكون النقطة المحددة موجودة داخل هذا [Region](../../com.aspose.drawing/region)؛ وإلا، false.
### isVisible(Point point) {#isVisible-com.aspose.drawing.Point-}
```
public boolean isVisible(Point point)
```


يفحص ما إذا كانت بنية [Point](../../com.aspose.drawing/point) المحددة موجودة داخل هذا [Region](../../com.aspose.drawing/region).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| point | [Point](../../com.aspose.drawing/point) | الـ [Point](../../com.aspose.drawing/point) الهيكل لاختباره. |

**Returns:**
منطقي - true عندما تكون `point` موجودة داخل هذا [Region](../../com.aspose.drawing/region)؛ وإلا، false.
### isVisible(Point point, Graphics g) {#isVisible-com.aspose.drawing.Point-com.aspose.drawing.Graphics-}
```
public boolean isVisible(Point point, Graphics g)
```


يفحص ما إذا كانت بنية [Point](../../com.aspose.drawing/point) المحددة موجودة داخل هذا [Region](../../com.aspose.drawing/region) عند رسمها باستخدام الـ [Graphics](../../com.aspose.drawing/graphics) المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| point | [Point](../../com.aspose.drawing/point) | الـ [Point](../../com.aspose.drawing/point) الهيكل لاختباره. |
| g | [Graphics](../../com.aspose.drawing/graphics) | كائن [Graphics](../../com.aspose.drawing/graphics) يمثل سياق رسومي. |

**Returns:**
منطقي - true عندما تكون `point` موجودة داخل هذا [Region](../../com.aspose.drawing/region)؛ وإلا، false.
### isVisible(int x, int y, int width, int height) {#isVisible-int-int-int-int-}
```
public boolean isVisible(int x, int y, int width, int height)
```


يفحص ما إذا كان أي جزء من المستطيل المحدد موجود داخل هذا [Region](../../com.aspose.drawing/region).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| x | int | الإحداثي السيني للزاوية العليا اليسرى للمستطيل لاختباره. |
| y | int | الإحداثي الصادي للزاوية العليا اليسرى للمستطيل لاختباره. |
| العرض | int | عرض المستطيل لاختباره. |
| الارتفاع | int | ارتفاع المستطيل لاختباره. |

**Returns:**
منطقي - true عندما يكون أي جزء من المستطيل المحدد موجودًا داخل هذا [Region](../../com.aspose.drawing/region)؛ وإلا، false.
### isVisible(Rectangle rect) {#isVisible-com.aspose.drawing.Rectangle-}
```
public boolean isVisible(Rectangle rect)
```


يفحص ما إذا كان أي جزء من بنية [Rectangle](../../com.aspose.drawing/rectangle) المحددة موجود داخل هذا [Region](../../com.aspose.drawing/region).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | [Rectangle](../../com.aspose.drawing/rectangle) | الـ [Rectangle](../../com.aspose.drawing/rectangle) الهيكل لاختباره. |

**Returns:**
منطقي - تُعيد هذه الطريقة true عندما يكون أي جزء من `rect` موجودًا داخل هذا [Region](../../com.aspose.drawing/region)؛ وإلا، false.
### isVisible(int x, int y, int width, int height, Graphics g) {#isVisible-int-int-int-int-com.aspose.drawing.Graphics-}
```
public boolean isVisible(int x, int y, int width, int height, Graphics g)
```


يفحص ما إذا كان أي جزء من المستطيل المحدد موجود داخل هذا [Region](../../com.aspose.drawing/region) عند رسمه باستخدام الـ [Graphics](../../com.aspose.drawing/graphics) المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| x | int | الإحداثي السيني للزاوية العليا اليسرى للمستطيل لاختباره. |
| y | int | الإحداثي الصادي للزاوية العليا اليسرى للمستطيل لاختباره. |
| العرض | int | عرض المستطيل لاختباره. |
| الارتفاع | int | ارتفاع المستطيل لاختباره. |
| g | [Graphics](../../com.aspose.drawing/graphics) | كائن [Graphics](../../com.aspose.drawing/graphics) يمثل سياق رسومي. |

**Returns:**
منطقي - true عندما يكون أي جزء من المستطيل المحدد موجودًا داخل هذا [Region](../../com.aspose.drawing/region)؛ وإلا، false.
### isVisible(Rectangle rect, Graphics g) {#isVisible-com.aspose.drawing.Rectangle-com.aspose.drawing.Graphics-}
```
public boolean isVisible(Rectangle rect, Graphics g)
```


يفحص ما إذا كان أي جزء من بنية [Rectangle](../../com.aspose.drawing/rectangle) المحددة موجود داخل هذا [Region](../../com.aspose.drawing/region) عند رسمه باستخدام الـ [Graphics](../../com.aspose.drawing/graphics) المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | [Rectangle](../../com.aspose.drawing/rectangle) | الـ [Rectangle](../../com.aspose.drawing/rectangle) الهيكل لاختباره. |
| g | [Graphics](../../com.aspose.drawing/graphics) | كائن [Graphics](../../com.aspose.drawing/graphics) يمثل سياق رسومي. |

**Returns:**
منطقي - true عندما يكون أي جزء من `rect` موجودًا داخل هذا [Region](../../com.aspose.drawing/region)؛ وإلا، false.
