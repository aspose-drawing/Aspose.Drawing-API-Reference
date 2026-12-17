---
title: "Region.IsVisible"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "طريقة Region. تختبر ما إذا كانت النقطة المحددة موجودة داخل هذا الـ Region."
type: docs
weight: 130
url: /ar/net/aspose.drawing/region/isvisible/
---
## IsVisible(float, float) {#isvisible_11}

يفحص ما إذا كانت النقطة المحددة موجودة داخل هذه المنطقة.

```csharp
public bool IsVisible(float x, float y)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| x | Single | الإحداثي السيني للنقطة التي سيتم اختبارها. |
| y | Single | الإحداثي الصادي للنقطة التي سيتم اختبارها. |

### قيمة الإرجاع

true عندما تكون النقطة المحددة داخل هذه Region؛ وإلا، false.

### انظر أيضًا

* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(PointF) {#isvisible_2}

يفحص ما إذا كانت بنية PointF المحددة موجودة داخل هذه المنطقة.

```csharp
public bool IsVisible(PointF point)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| نقطة | PointF | الهيكل PointF للاختبار. |

### قيمة الإرجاع

true عندما *point* داخل هذه Region؛ وإلا، false.

### انظر أيضًا

* struct [PointF](../../pointf/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(float, float, Graphics) {#isvisible_12}

يفحص ما إذا كانت النقطة المحددة موجودة داخل هذه المنطقة عند رسمها باستخدام Graphics المحدد.

```csharp
public bool IsVisible(float x, float y, Graphics g)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| x | Single | الإحداثي السيني للنقطة التي سيتم اختبارها. |
| y | Single | الإحداثي الصادي للنقطة التي سيتم اختبارها. |
| g | Graphics | Graphics تمثّل سياق رسومي. |

### قيمة الإرجاع

true عندما تكون النقطة المحددة داخل هذه Region؛ وإلا، false.

### انظر أيضًا

* class [Graphics](../../graphics/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(PointF, Graphics) {#isvisible_3}

يفحص ما إذا كانت بنية PointF المحددة موجودة داخل هذه المنطقة عند رسمها باستخدام Graphics المحدد.

```csharp
public bool IsVisible(PointF point, Graphics g)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| نقطة | PointF | الهيكل PointF للاختبار. |
| g | Graphics | Graphics تمثّل سياق رسومي. |

### قيمة الإرجاع

true عندما *point* داخل هذه Region؛ وإلا، false.

### انظر أيضًا

* struct [PointF](../../pointf/)
* class [Graphics](../../graphics/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(float, float, float, float) {#isvisible_13}

يفحص ما إذا كان أي جزء من المستطيل المحدد موجودًا داخل هذه المنطقة.

```csharp
public bool IsVisible(float x, float y, float width, float height)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| x | Single | الإحداثي x للزاوية العلوية اليسرى للمستطيل للاختبار. |
| y | Single | الإحداثي y للزاوية العلوية اليسرى للمستطيل للاختبار. |
| العرض | Single | العرض للمستطيل للاختبار. |
| الارتفاع | Single | الارتفاع للمستطيل للاختبار. |

### قيمة الإرجاع

true عندما يكون أي جزء من المستطيل المحدد داخل كائن Region هذا؛ وإلا، false.

### انظر أيضًا

* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(RectangleF) {#isvisible_6}

يفحص ما إذا كان أي جزء من بنية RectangleF المحددة موجودًا داخل هذه المنطقة.

```csharp
public bool IsVisible(RectangleF rect)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | RectangleF | الهيكل RectangleF للاختبار. |

### قيمة الإرجاع

true عندما يكون أي جزء من *rect* داخل هذه Region؛ وإلا، false.

### انظر أيضًا

* struct [RectangleF](../../rectanglef/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(float, float, float, float, Graphics) {#isvisible_14}

يفحص ما إذا كان أي جزء من المستطيل المحدد موجودًا داخل هذه المنطقة عند رسمها باستخدام Graphics المحدد.

```csharp
public bool IsVisible(float x, float y, float width, float height, Graphics g)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| x | Single | الإحداثي x للزاوية العلوية اليسرى للمستطيل للاختبار. |
| y | Single | الإحداثي y للزاوية العلوية اليسرى للمستطيل للاختبار. |
| العرض | Single | العرض للمستطيل للاختبار. |
| الارتفاع | Single | الارتفاع للمستطيل للاختبار. |
| g | Graphics | Graphics تمثّل سياق رسومي. |

### قيمة الإرجاع

true عندما يكون أي جزء من المستطيل المحدد داخل هذه Region؛ وإلا، false.

### انظر أيضًا

* class [Graphics](../../graphics/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(RectangleF, Graphics) {#isvisible_7}

يفحص ما إذا كان أي جزء من بنية RectangleF المحددة موجودًا داخل هذه المنطقة عند رسمها باستخدام Graphics المحدد.

```csharp
public bool IsVisible(RectangleF rect, Graphics g)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | RectangleF | الهيكل RectangleF للاختبار. |
| g | Graphics | Graphics تمثّل سياق رسومي. |

### قيمة الإرجاع

true عندما *rect* داخل هذه Region؛ وإلا، false.

### انظر أيضًا

* struct [RectangleF](../../rectanglef/)
* class [Graphics](../../graphics/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(int, int, Graphics) {#isvisible_8}

يفحص ما إذا كانت النقطة المحددة موجودة داخل كائن Region هذا عند رسمه باستخدام كائن Graphics المحدد.

```csharp
public bool IsVisible(int x, int y, Graphics g)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| x | Int32 | الإحداثي السيني للنقطة التي سيتم اختبارها. |
| y | Int32 | الإحداثي الصادي للنقطة التي سيتم اختبارها. |
| g | Graphics | Graphics تمثّل سياق رسومي. |

### قيمة الإرجاع

true عندما تكون النقطة المحددة داخل هذه Region؛ وإلا، false.

### انظر أيضًا

* class [Graphics](../../graphics/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(Point) {#isvisible}

يفحص ما إذا كانت بنية Point المحددة موجودة داخل هذه المنطقة.

```csharp
public bool IsVisible(Point point)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| نقطة | Point | الهيكل Point للاختبار. |

### قيمة الإرجاع

true عندما *point* داخل هذه Region؛ وإلا، false.

### انظر أيضًا

* struct [Point](../../point/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(Point, Graphics) {#isvisible_1}

يفحص ما إذا كانت بنية Point المحددة موجودة داخل هذه المنطقة عند رسمها باستخدام Graphics المحدد.

```csharp
public bool IsVisible(Point point, Graphics g)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| نقطة | Point | الهيكل Point للاختبار. |
| g | Graphics | Graphics تمثّل سياق رسومي. |

### قيمة الإرجاع

true عندما *point* داخل هذه Region؛ وإلا، false.

### انظر أيضًا

* struct [Point](../../point/)
* class [Graphics](../../graphics/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(int, int, int, int) {#isvisible_9}

يفحص ما إذا كان أي جزء من المستطيل المحدد موجودًا داخل هذه المنطقة.

```csharp
public bool IsVisible(int x, int y, int width, int height)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| x | Int32 | الإحداثي x للزاوية العلوية اليسرى للمستطيل للاختبار. |
| y | Int32 | الإحداثي y للزاوية العلوية اليسرى للمستطيل للاختبار. |
| العرض | Int32 | العرض للمستطيل للاختبار. |
| الارتفاع | Int32 | الارتفاع للمستطيل للاختبار. |

### قيمة الإرجاع

true عندما يكون أي جزء من المستطيل المحدد داخل هذه Region؛ وإلا، false.

### انظر أيضًا

* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(Rectangle) {#isvisible_4}

يفحص ما إذا كان أي جزء من بنية المستطيل المحددة موجودًا داخل هذه المنطقة.

```csharp
public bool IsVisible(Rectangle rect)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | Rectangle | الهيكل Rectangle للاختبار. |

### قيمة الإرجاع

هذه الطريقة تُعيد true عندما يكون أي جزء من *rect* داخل هذه Region؛ وإلا، false.

### انظر أيضًا

* struct [Rectangle](../../rectangle/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(int, int, int, int, Graphics) {#isvisible_10}

يفحص ما إذا كان أي جزء من المستطيل المحدد موجودًا داخل هذه المنطقة عند رسمها باستخدام Graphics المحدد.

```csharp
public bool IsVisible(int x, int y, int width, int height, Graphics g)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| x | Int32 | الإحداثي x للزاوية العلوية اليسرى للمستطيل للاختبار. |
| y | Int32 | الإحداثي y للزاوية العلوية اليسرى للمستطيل للاختبار. |
| العرض | Int32 | العرض للمستطيل للاختبار. |
| الارتفاع | Int32 | الارتفاع للمستطيل للاختبار. |
| g | Graphics | Graphics تمثّل سياق رسومي. |

### قيمة الإرجاع

true عندما يكون أي جزء من المستطيل المحدد داخل هذه Region؛ وإلا، false.

### انظر أيضًا

* class [Graphics](../../graphics/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)

---

## IsVisible(Rectangle, Graphics) {#isvisible_5}

يفحص ما إذا كان أي جزء من بنية المستطيل المحددة موجودًا داخل هذه المنطقة عند رسمها باستخدام Graphics المحدد.

```csharp
public bool IsVisible(Rectangle rect, Graphics g)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| rect | Rectangle | الهيكل Rectangle للاختبار. |
| g | Graphics | Graphics تمثّل سياق رسومي. |

### قيمة الإرجاع

true عندما يكون أي جزء من *rect* داخل هذه Region؛ وإلا، false.

### انظر أيضًا

* struct [Rectangle](../../rectangle/)
* class [Graphics](../../graphics/)
* class [Region](../)
* namespace [Aspose.Drawing](../../region/)
* assembly [Aspose.Drawing.Common](../../../)


