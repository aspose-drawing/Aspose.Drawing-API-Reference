---
title: "Graphics.MeasureString"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "طريقة Graphics. تقيس السلسلة المحددة عند رسمها باستخدام Font المحدد."
type: docs
weight: 620
url: /ar/net/aspose.drawing/graphics/measurestring/
---
## MeasureString(string, Font) {#measurestring}

يقيس السلسلة المحددة عند رسمها باستخدام الخط المحدد.

```csharp
public SizeF MeasureString(string text, Font font)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| text | String | السلسلة للقياس. |
| font | Font | الخط الذي يحدد تنسيق النص للسلسلة. |

### قيمة الإرجاع

هذه الطريقة تُرجع هيكل SizeF الذي يمثل الحجم، بالوحدات المحددة بواسطة الخاصية PageUnit، للسلسلة المحددة بواسطة معامل *text* كما تُرسم بمعامل *font*.

### انظر أيضًا

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF) {#measurestring_2}

يقيس السلسلة المحددة عند رسمها باستخدام الخط المحدد.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| text | String | السلسلة للقياس. |
| font | Font | الخط الذي يحدد تنسيق النص للسلسلة. |
| layoutArea | SizeF | بنية SizeF التي تحدد مساحة التخطيط القصوى للنص. |

### قيمة الإرجاع

هذه الطريقة تُرجع هيكل SizeF الذي يمثل الحجم، بالوحدات المحددة بواسطة الخاصية PageUnit، للسلسلة المحددة بواسطة معامل *text* كما تُرسم بمعامل *font*.

### انظر أيضًا

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int) {#measurestring_5}

يقيس السلسلة المحددة عند رسمها باستخدام الخط المحدد.

```csharp
public SizeF MeasureString(string text, Font font, int width)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| text | String | السلسلة للقياس. |
| font | Font | الخط الذي يحدد تنسيق النص للسلسلة. |
| العرض | Int32 | العرض الأقصى للسلسلة بالبكسل. |

### قيمة الإرجاع

هذه الطريقة تُرجع هيكل SizeF الذي يمثل الحجم، بالوحدات المحددة بواسطة الخاصية PageUnit، للسلسلة المحددة بواسطة معامل *text* كما تُرسم بمعامل *font*.

### انظر أيضًا

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, PointF, StringFormat) {#measurestring_1}

يقيس السلسلة المحددة عند رسمها باستخدام الخط المحدد وتنسيقها باستخدام StringFormat المحدد.

```csharp
public SizeF MeasureString(string text, Font font, PointF origin, StringFormat stringFormat)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| text | String | السلسلة للقياس. |
| font | Font | Font يحدد تنسيق النص للسلسلة. |
| الأصل | PointF | بنية PointF التي تمثل الزاوية العليا اليسرى للسلسلة. |
| stringFormat | StringFormat | StringFormat التي تمثل معلومات التنسيق، مثل تباعد الأسطر، للسلسلة. |

### قيمة الإرجاع

هذه الطريقة تُرجع بنية SizeF التي تمثل الحجم، بالوحدات المحددة بواسطة الخاصية PageUnit، للسلسلة المحددة بواسطة معامل *text* كما يتم رسمها باستخدام معامل *font* ومعامل *stringFormat*.

### انظر أيضًا

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* struct [PointF](../../pointf/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, int, StringFormat) {#measurestring_6}

يقيس السلسلة المحددة عند رسمها باستخدام الخط المحدد وتنسيقها باستخدام StringFormat المحدد.

```csharp
public SizeF MeasureString(string text, Font font, int width, StringFormat format)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| text | String | السلسلة للقياس. |
| font | Font | الخط الذي يحدد تنسيق النص للسلسلة. |
| العرض | Int32 | العرض الأقصى للسلسلة. |
| تنسيق | StringFormat | StringFormat التي تمثل معلومات التنسيق، مثل تباعد الأسطر، للسلسلة. |

### قيمة الإرجاع

هذه الطريقة تُرجع بنية SizeF التي تمثل الحجم، بالوحدات المحددة بواسطة الخاصية PageUnit، للسلسلة المحددة في معامل *text* كما يتم رسمها باستخدام معامل *font* ومعامل *format*.

### انظر أيضًا

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat) {#measurestring_3}

يقيس السلسلة المحددة عند رسمها باستخدام الخط المحدد وتنسيقها باستخدام StringFormat المحدد.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| text | String | السلسلة للقياس. |
| font | Font | Font يحدد تنسيق النص للسلسلة. |
| layoutArea | SizeF | بنية SizeF التي تحدد مساحة التخطيط القصوى للنص. |
| stringFormat | StringFormat | StringFormat التي تمثل معلومات التنسيق، مثل تباعد الأسطر، للسلسلة. |

### قيمة الإرجاع

هذه الطريقة تُرجع بنية SizeF التي تمثل الحجم، بالوحدات المحددة بواسطة الخاصية PageUnit، للسلسلة المحددة في معامل *text* كما يتم رسمها باستخدام معامل *font* ومعامل *stringFormat*.

### انظر أيضًا

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## MeasureString(string, Font, SizeF, StringFormat, out int, out int) {#measurestring_4}

يقيس السلسلة المحددة عند رسمها باستخدام الخط المحدد وتنسيقها باستخدام StringFormat المحدد.

```csharp
public SizeF MeasureString(string text, Font font, SizeF layoutArea, StringFormat stringFormat, 
    out int charactersFitted, out int linesFilled)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| text | String | السلسلة للقياس. |
| font | Font | Font يحدد تنسيق النص للسلسلة. |
| layoutArea | SizeF | بنية SizeF التي تحدد مساحة التخطيط القصوى للنص. |
| stringFormat | StringFormat | StringFormat التي تمثل معلومات التنسيق، مثل تباعد الأسطر، للسلسلة. |
| charactersFitted | Int32& | عدد الأحرف في السلسلة. |
| linesFilled | Int32& | عدد أسطر النص في السلسلة. |

### قيمة الإرجاع

هذه الطريقة تُرجع بنية SizeF التي تمثل الحجم، بالوحدات المحددة بواسطة الخاصية PageUnit، للسلسلة المحددة في معامل *text* كما يتم رسمها باستخدام معامل *font* ومعامل *stringFormat*.

### انظر أيضًا

* struct [SizeF](../../sizef/)
* class [Font](../../font/)
* class [StringFormat](../../stringformat/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


