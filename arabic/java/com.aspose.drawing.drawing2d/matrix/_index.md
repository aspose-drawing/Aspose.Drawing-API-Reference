---
title: "Matrix"
second_title: "مرجع واجهة برمجة تطبيقات Aspose.Drawing for Java"
description: "يغلف مصفوفة affine 3×3 تمثل تحويلًا هندسيًا."
type: docs
weight: 33
url: /ar/java/com.aspose.drawing.drawing2d/matrix/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable
```
public final class Matrix implements System.IDisposable
```

يحتوي على مصفوفة إقليدية 3×3 تمثل تحويلًا هندسيًا. لا يمكن وراثة هذه الفئة.
## المنشئات

| المنشئ | الوصف |
| --- | --- |
| [Matrix()](#Matrix--) | يُنشئ مثالًا جديدًا من فئة Matrix كمصفوفة هوية. |
| [Matrix(float m11, float m12, float m21, float m22, float dx, float dy)](#Matrix-float-float-float-float-float-float-) | يُنشئ مثالًا جديدًا من فئة Matrix بالعناصر المحددة. |
| [Matrix(Rectangle rect, Point[] plgpts)](#Matrix-com.aspose.drawing.Rectangle-com.aspose.drawing.Point---) | يُنشئ مثالًا جديدًا من فئة [Matrix](../../com.aspose.drawing.drawing2d/matrix) للتحويل الهندسي المحدد بواسطة المستطيل المحدد ومصفوفة النقاط. |
| [Matrix(RectangleF rect, PointF[] plgpts)](#Matrix-com.aspose.drawing.RectangleF-com.aspose.drawing.PointF---) | يُنشئ مثالًا جديدًا من فئة [Matrix](../../com.aspose.drawing.drawing2d/matrix) للتحويل الهندسي المحدد بواسطة المستطيل المحدد ومصفوفة النقاط. |
## الحقول

| حقل | الوصف |
| --- | --- |
| [IdentityTransform](#IdentityTransform) |  |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [getElements()](#getElements--) | يحصل على مصفوفة من القيم العائمة التي تمثل عناصر هذه المصفوفة. |
| [isIdentity()](#isIdentity--) | يحصل على قيمة تُشير إلى ما إذا كانت هذه المصفوفة هي مصفوفة هوية. |
| [isInvertible()](#isInvertible--) | يحصل على قيمة تُشير إلى ما إذا كانت هذه المصفوفة قابلة للعكس. |
| [getOffsetX()](#getOffsetX--) | يحصل على قيمة الإزاحة x (قيمة dx، أو العنصر في الصف الثالث والعمود الأول) لهذا Matrix. |
| [getOffsetY()](#getOffsetY--) | يحصل على قيمة الإزاحة y (القيمة `dy`، أو العنصر في الصف الثالث والعمود الثاني) لهذا Matrix. |
| [dispose()](#dispose--) | يطلق جميع الموارد المستخدمة بواسطة هذا Matrix. |
| [deepClone()](#deepClone--) | ينشئ نسخة مطابقة من هذا Matrix. |
| [invert()](#invert--) | يعكس هذا Matrix إذا كان قابلاً للعكس. |
| [translate(float offsetX, float offsetY)](#translate-float-float-) | يطبق متجه الإزاحة المحدد (offsetX و offsetY) على هذا Matrix بإلحاق متجه الإزاحة في المقدمة. |
| [translate(float offsetX, float offsetY, int order)](#translate-float-float-int-) | يطبق متجه الإزاحة المحدد على هذا Matrix بالترتيب المحدد. |
| [transformVectors(PointF[] pts)](#transformVectors-com.aspose.drawing.PointF---) | يضرب كل متجه في مصفوفة في الـmatrix. |
| [scale(float scaleX, float scaleY)](#scale-float-float-) | يطبق متجه القياس المحدد على هذا Matrix بإلحاق متجه القياس في المقدمة. |
| [scale(float scaleX, float scaleY, int order)](#scale-float-float-int-) | يطبق متجه القياس المحدد (scaleX و scaleY) على هذا Matrix باستخدام الترتيب المحدد. |
| [shear(float shearX, float shearY)](#shear-float-float-) | يطبق متجه القص المحدد على هذا Matrix بإلحاق تحويل القص في المقدمة. |
| [shear(float shearX, float shearY, int order)](#shear-float-float-int-) | يطبق متجه القص المحدد على هذا Matrix بالترتيب المحدد. |
| [rotateAt(float angle, PointF point)](#rotateAt-float-com.aspose.drawing.PointF-) | يطبق دورانًا باتجاه عقارب الساعة على هذا Matrix حول النقطة المحددة في معامل point، وعن طريق إلحاق الدوران. |
| [rotateAt(float angle, PointF point, int order)](#rotateAt-float-com.aspose.drawing.PointF-int-) | يطبق دورانًا باتجاه عقارب الساعة حول النقطة المحددة على هذا Matrix بالترتيب المحدد. |
| [transformPoints(PointF[] pts)](#transformPoints-com.aspose.drawing.PointF---) | يطبق التحويل الهندسي الممثل بهذا [Matrix](../../com.aspose.drawing.drawing2d/matrix) على مصفوفة محددة من النقاط. |
| [transformPoints(Point[] pts)](#transformPoints-com.aspose.drawing.Point---) | يطبق التحويل الهندسي الممثل بهذا [Matrix](../../com.aspose.drawing.drawing2d/matrix) على مصفوفة محددة من النقاط. |
| [multiply(Matrix matrix)](#multiply-com.aspose.drawing.drawing2d.Matrix-) | يضرب هذا [Matrix](../../com.aspose.drawing.drawing2d/matrix) بالمصفوفة المحددة في معامل `matrix`، بإلحاق الـ[Matrix](../../com.aspose.drawing.drawing2d/matrix) المحدد. |
| [multiply(Matrix matrix, int order)](#multiply-com.aspose.drawing.drawing2d.Matrix-int-) | يضرب هذا [Matrix](../../com.aspose.drawing.drawing2d/matrix) بالمصفوفة المحددة في معامل `matrix`، وفي الترتيب المحدد في معامل `order`. |
| [rotate(float angle)](#rotate-float-) | إلحاق إلى هذا [Matrix](../../com.aspose.drawing.drawing2d/matrix) دوران باتجاه عقارب الساعة، حول الأصل وبالزاوية المحددة. |
| [rotate(float angle, int order)](#rotate-float-int-) | يطبق دورانًا باتجاه عقارب الساعة بمقدار محدد في معامل الزاوية، حول الأصل (إحداثيات x و y صفر) لهذا [Matrix](../../com.aspose.drawing.drawing2d/matrix). |
| [reset()](#reset--) | يعيد تعيين هذا [Matrix](../../com.aspose.drawing.drawing2d/matrix) ليحتوي على عناصر مصفوفة الهوية. |
### Matrix() {#Matrix--}
```
public Matrix()
```


يُنشئ مثالًا جديدًا من فئة Matrix كمصفوفة هوية.

### Matrix(float m11, float m12, float m21, float m22, float dx, float dy) {#Matrix-float-float-float-float-float-float-}
```
public Matrix(float m11, float m12, float m21, float m22, float dx, float dy)
```


يُنشئ مثالًا جديدًا من فئة Matrix بالعناصر المحددة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| m11 | float | القيمة في الصف الأول والعمود الأول للـMatrix الجديد. |
| m12 | float | القيمة في الصف الأول والعمود الثاني للـMatrix الجديد. |
| m21 | float | القيمة في الصف الثاني والعمود الأول للمصفوفة الجديدة. |
| m22 | float | القيمة في الصف الثاني والعمود الثاني للمصفوفة الجديدة. |
| dx | float | القيمة في الصف الثالث والعمود الأول للمصفوفة الجديدة. |
| dy | float | القيمة في الصف الثالث والعمود الثاني للمصفوفة الجديدة. |

### Matrix(Rectangle rect, Point[] plgpts) {#Matrix-com.aspose.drawing.Rectangle-com.aspose.drawing.Point---}
```
public Matrix(Rectangle rect, Point[] plgpts)
```


يُنشئ مثالًا جديدًا من فئة [Matrix](../../com.aspose.drawing.drawing2d/matrix) للتحويل الهندسي المحدد بواسطة المستطيل المحدد ومصفوفة النقاط.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | [Rectangle](../../com.aspose.drawing/rectangle) | هيكل [Rectangle](../../com.aspose.drawing/rectangle) يمثل المستطيل الذي سيتم تحويله. |
| plgpts | [Point\[\]](../../com.aspose.drawing/point) | مصفوفة من ثلاثة هياكل [Point](../../com.aspose.drawing/point) تمثل نقاط متوازي أضلاع التي سيتم تحويل الزوايا العليا اليسرى، العليا اليمنى، والسفلى اليسرى للمستطيل إليها. الزاوية السفلى اليمنى للمتوازي أضلاع مفترضة بناءً على الزوايا الثلاث الأولى. |

### Matrix(RectangleF rect, PointF[] plgpts) {#Matrix-com.aspose.drawing.RectangleF-com.aspose.drawing.PointF---}
```
public Matrix(RectangleF rect, PointF[] plgpts)
```


يُنشئ مثالًا جديدًا من فئة [Matrix](../../com.aspose.drawing.drawing2d/matrix) للتحويل الهندسي المحدد بواسطة المستطيل المحدد ومصفوفة النقاط.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | [RectangleF](../../com.aspose.drawing/rectanglef) | هيكل [RectangleF](../../com.aspose.drawing/rectanglef) يمثل المستطيل الذي سيتم تحويله. |
| plgpts | [PointF\[\]](../../com.aspose.drawing/pointf) | مصفوفة من ثلاثة هياكل [PointF](../../com.aspose.drawing/pointf) تمثل نقاط متوازي أضلاع التي سيتم تحويل الزوايا العليا اليسرى، العليا اليمنى، والسفلى اليسرى للمستطيل إليها. الزاوية السفلى اليمنى للمتوازي أضلاع مفترضة بناءً على الزوايا الثلاث الأولى. |

### IdentityTransform {#IdentityTransform}
```
public static final Matrix IdentityTransform
```


### getElements() {#getElements--}
```
public float[] getElements()
```


يحصل على مصفوفة من القيم العائمة التي تمثل عناصر هذه المصفوفة.

**Returns:**
float[] - مصفوفة من القيم العشرية تمثل عناصر هذه المصفوفة.
### isIdentity() {#isIdentity--}
```
public boolean isIdentity()
```


يحصل على قيمة تُشير إلى ما إذا كانت هذه المصفوفة هي مصفوفة هوية.

**Returns:**
boolean - قيمة تشير إلى ما إذا كانت هذه المصفوفة هي مصفوفة الهوية.
### isInvertible() {#isInvertible--}
```
public boolean isInvertible()
```


يحصل على قيمة تُشير إلى ما إذا كانت هذه المصفوفة قابلة للعكس.

**Returns:**
boolean - قيمة تشير إلى ما إذا كانت هذه المصفوفة قابلة للعكس.
### getOffsetX() {#getOffsetX--}
```
public float getOffsetX()
```


يحصل على قيمة الإزاحة x (قيمة dx، أو العنصر في الصف الثالث والعمود الأول) لهذا Matrix.

**Returns:**
float - قيمة الإزاحة في الاتجاه x (قيمة dx، أو العنصر في الصف الثالث والعمود الأول) لهذه المصفوفة.
### getOffsetY() {#getOffsetY--}
```
public float getOffsetY()
```


يحصل على قيمة الإزاحة y (القيمة `dy`، أو العنصر في الصف الثالث والعمود الثاني) لهذا Matrix.

**Returns:**
float - قيمة الإزاحة في الاتجاه y (القيمة `dy`، أو العنصر في الصف الثالث والعمود الثاني) لهذه المصفوفة.
### dispose() {#dispose--}
```
public void dispose()
```


يطلق جميع الموارد المستخدمة بواسطة هذا Matrix.

--------------------

هذه الطريقة لا تقوم بأي شيء فعليًا. إنها فقط للتوافق مع واجهة برمجة تطبيقات System.Drawing.

### deepClone() {#deepClone--}
```
public Matrix deepClone()
```


ينشئ نسخة مطابقة من هذا Matrix.

**Returns:**
[Matrix](../../com.aspose.drawing.drawing2d/matrix) - The Matrix that this method creates.
### invert() {#invert--}
```
public void invert()
```


يعكس هذا Matrix إذا كان قابلاً للعكس.

### translate(float offsetX, float offsetY) {#translate-float-float-}
```
public void translate(float offsetX, float offsetY)
```


يطبق متجه الإزاحة المحدد (offsetX و offsetY) على هذا Matrix بإلحاق متجه الإزاحة في المقدمة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| offsetX | float | قيمة x التي يتم من خلالها إزاحة هذه المصفوفة. |
| offsetY | float | قيمة y التي يتم من خلالها إزاحة هذه المصفوفة. |

### translate(float offsetX, float offsetY, int order) {#translate-float-float-int-}
```
public void translate(float offsetX, float offsetY, int order)
```


يطبق متجه الإزاحة المحدد على هذا Matrix بالترتيب المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| offsetX | float | قيمة x التي يتم من خلالها إزاحة هذه المصفوفة. |
| offsetY | float | قيمة y التي يتم من خلالها إزاحة هذه المصفوفة. |
| ترتيب | int | MatrixOrder يحدد الترتيب (إلحاق أو إلحاق مسبق) الذي يتم فيه تطبيق الإزاحة على هذه المصفوفة. |

### transformVectors(PointF[] pts) {#transformVectors-com.aspose.drawing.PointF---}
```
public void transformVectors(PointF[] pts)
```


يضرب كل متجه في مصفوفة بالمصفوفة. يتم تجاهل عناصر الإزاحة في هذه المصفوفة (الصف الثالث).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| pts | [PointF\[\]](../../com.aspose.drawing/pointf) | مصفوفة من هياكل [PointF](../../com.aspose.drawing/pointf) تمثل النقاط التي سيتم تحويلها. |

### scale(float scaleX, float scaleY) {#scale-float-float-}
```
public void scale(float scaleX, float scaleY)
```


يطبق متجه القياس المحدد على هذا Matrix بإلحاق متجه القياس في المقدمة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| scaleX | float | القيمة التي يتم من خلالها تكبير/تصغير هذه المصفوفة في اتجاه المحور x. |
| scaleY | float | القيمة التي يتم من خلالها تحجيم هذه المصفوفة في اتجاه المحور ص. |

### scale(float scaleX, float scaleY, int order) {#scale-float-float-int-}
```
public void scale(float scaleX, float scaleY, int order)
```


يطبق متجه القياس المحدد (scaleX و scaleY) على هذا Matrix باستخدام الترتيب المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| scaleX | float | القيمة التي يتم من خلالها تكبير/تصغير هذه المصفوفة في اتجاه المحور x. |
| scaleY | float | القيمة التي يتم من خلالها تحجيم هذه المصفوفة في اتجاه المحور ص. |
| ترتيب | int | كائن MatrixOrder يحدد الترتيب (إلحاق أو إلحاق مسبق) الذي يُطبق فيه متجه التحجيم على هذه المصفوفة. |

### shear(float shearX, float shearY) {#shear-float-float-}
```
public void shear(float shearX, float shearY)
```


يطبق متجه القص المحدد على هذا Matrix بإلحاق تحويل القص في المقدمة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| shearX | float | عامل القص الأفقي. |
| shearY | float | عامل القص العمودي. |

### shear(float shearX, float shearY, int order) {#shear-float-float-int-}
```
public void shear(float shearX, float shearY, int order)
```


يطبق متجه القص المحدد على هذا Matrix بالترتيب المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| shearX | float | عامل القص الأفقي. |
| shearY | float | عامل القص العمودي. |
| ترتيب | int | كائن MatrixOrder يحدد الترتيب (إلحاق أو إلحاق مسبق) الذي يُطبق فيه القص. |

### rotateAt(float angle, PointF point) {#rotateAt-float-com.aspose.drawing.PointF-}
```
public void rotateAt(float angle, PointF point)
```


يطبق دورانًا باتجاه عقارب الساعة على هذا Matrix حول النقطة المحددة في معامل point، وعن طريق إلحاق الدوران.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| زاوية | float | زاوية (مدى) الدوران، بالدرجات. |
| point | [PointF](../../com.aspose.drawing/pointf) | كائن PointF يمثل مركز الدوران. |

### rotateAt(float angle, PointF point, int order) {#rotateAt-float-com.aspose.drawing.PointF-int-}
```
public void rotateAt(float angle, PointF point, int order)
```


يطبق دورانًا باتجاه عقارب الساعة حول النقطة المحددة على هذا Matrix بالترتيب المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| زاوية | float | زاوية الدوران، بالدرجات. |
| point | [PointF](../../com.aspose.drawing/pointf) | كائن PointF يمثل مركز الدوران. |
| ترتيب | int | كائن MatrixOrder يحدد الترتيب (إلحاق أو إلحاق مسبق) الذي يُطبق فيه الدوران. |

### transformPoints(PointF[] pts) {#transformPoints-com.aspose.drawing.PointF---}
```
public void transformPoints(PointF[] pts)
```


يطبق التحويل الهندسي الممثل بهذا [Matrix](../../com.aspose.drawing.drawing2d/matrix) على مصفوفة محددة من النقاط.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| pts | [PointF\[\]](../../com.aspose.drawing/pointf) | مصفوفة من هياكل [PointF](../../com.aspose.drawing/pointf) تمثل النقاط التي سيتم تحويلها. |

### transformPoints(Point[] pts) {#transformPoints-com.aspose.drawing.Point---}
```
public void transformPoints(Point[] pts)
```


يطبق التحويل الهندسي الممثل بهذا [Matrix](../../com.aspose.drawing.drawing2d/matrix) على مصفوفة محددة من النقاط.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| pts | [Point\[\]](../../com.aspose.drawing/point) | مصفوفة من هياكل [Point](../../com.aspose.drawing/point) التي تمثل النقاط المراد تحويلها. |

### multiply(Matrix matrix) {#multiply-com.aspose.drawing.drawing2d.Matrix-}
```
public void multiply(Matrix matrix)
```


يضرب هذا [Matrix](../../com.aspose.drawing.drawing2d/matrix) بالمصفوفة المحددة في معامل `matrix`، بإلحاق الـ[Matrix](../../com.aspose.drawing.drawing2d/matrix) المحدد.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| matrix | [Matrix](../../com.aspose.drawing.drawing2d/matrix) | الـ[Matrix](../../com.aspose.drawing.drawing2d/matrix) التي يتم ضرب هذه الـ[Matrix](../../com.aspose.drawing.drawing2d/matrix) بها. |

### multiply(Matrix matrix, int order) {#multiply-com.aspose.drawing.drawing2d.Matrix-int-}
```
public void multiply(Matrix matrix, int order)
```


يضرب هذا [Matrix](../../com.aspose.drawing.drawing2d/matrix) بالمصفوفة المحددة في معامل `matrix`، وفي الترتيب المحدد في معامل `order`.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| matrix | [Matrix](../../com.aspose.drawing.drawing2d/matrix) | الـ[Matrix](../../com.aspose.drawing.drawing2d/matrix) التي يتم ضرب هذه الـ[Matrix](../../com.aspose.drawing.drawing2d/matrix) بها. |
| order | int | الـ[MatrixOrder](../../com.aspose.drawing.drawing2d/matrixorder) التي تمثل ترتيب الضرب. |

### rotate(float angle) {#rotate-float-}
```
public void rotate(float angle)
```


إلحاق إلى هذا [Matrix](../../com.aspose.drawing.drawing2d/matrix) دوران باتجاه عقارب الساعة، حول الأصل وبالزاوية المحددة.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| زاوية | float | زاوية الدوران، بالدرجات. |

### rotate(float angle, int order) {#rotate-float-int-}
```
public void rotate(float angle, int order)
```


يطبق دورانًا باتجاه عقارب الساعة بمقدار محدد في معامل الزاوية، حول الأصل (إحداثيات x و y صفر) لهذا [Matrix](../../com.aspose.drawing.drawing2d/matrix).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| زاوية | float | زاوية الدوران، بالدرجات. |
| order | int | كائن [MatrixOrder](../../com.aspose.drawing.drawing2d/matrixorder) يحدد الترتيب (إلحاق أو إلحاق مسبق) الذي يُطبق فيه الدوران على هذه الـ[Matrix](../../com.aspose.drawing.drawing2d/matrix). |

### reset() {#reset--}
```
public void reset()
```


يعيد تعيين هذا [Matrix](../../com.aspose.drawing.drawing2d/matrix) ليحتوي على عناصر مصفوفة الهوية.

