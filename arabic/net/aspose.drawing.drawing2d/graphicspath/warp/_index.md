---
title: "GraphicsPath.Warp"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "طريقة GraphicsPath. تطبق تحويل تشويه معرف بواسطة مستطيل ومُعَدل إلى هذا GraphicsPath"
type: docs
weight: 350
url: /ar/net/aspose.drawing.drawing2d/graphicspath/warp/
---
## Warp(PointF[], RectangleF) {#warp}

تطبق تحويل تشويه، معرف بواسطة مستطيل ومُعَدل، على هذا [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| destPoints | PointF[] | مصفوفة من هياكل PointF التي تحدد مُعَدلًا يتم تحويل المستطيل المحدد بواسطة *srcRect* إليه. يمكن أن تحتوي المصفوفة على ثلاثة أو أربعة عناصر. إذا احتوت المصفوفة على ثلاثة عناصر، فإن الزاوية السفلية اليمنى للمُعَدل تُستنتج من النقاط الثلاث الأولى. |
| srcRect | RectangleF | كائن RectangleF يمثل المستطيل الذي يتم تحويله إلى المُعَدل المحدد بواسطة *destPoints*. |

### انظر أيضًا

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix) {#warp_1}

تطبق تحويل تشويه، معرف بواسطة مستطيل ومُعَدل، على هذا [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| destPoints | PointF[] | مصفوفة من هياكل PointF التي تحدد مُعَدلًا يتم تحويل المستطيل المحدد بواسطة *srcRect* إليه. يمكن أن تحتوي المصفوفة على ثلاثة أو أربعة عناصر. إذا احتوت المصفوفة على ثلاثة عناصر، فإن الزاوية السفلية اليمنى للمُعَدل تُستنتج من النقاط الثلاث الأولى. |
| srcRect | RectangleF | كائن RectangleF يمثل المستطيل الذي يتم تحويله إلى المُعَدل المحدد بواسطة *destPoints*. |
| matrix | Matrix | كائن [`Matrix`](../../matrix/) يحدد تحويلًا هندسيًا لتطبيقه على المسار. |

### انظر أيضًا

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode) {#warp_2}

تطبق تحويل تشويه، معرف بواسطة مستطيل ومُعَدل، على هذا [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| destPoints | PointF[] | مصفوفة من هياكل PointF التي تحدد مُعَدلًا يتم تحويل المستطيل المحدد بواسطة *srcRect* إليه. يمكن أن تحتوي المصفوفة على ثلاثة أو أربعة عناصر. إذا احتوت المصفوفة على ثلاثة عناصر، فإن الزاوية السفلية اليمنى للمُعَدل تُستنتج من النقاط الثلاث الأولى. |
| srcRect | RectangleF | كائن RectangleF يمثل المستطيل الذي يتم تحويله إلى المُعَدل المحدد بواسطة *destPoints*. |
| matrix | Matrix | كائن [`Matrix`](../../matrix/) يحدد تحويلًا هندسيًا لتطبيقه على المسار. |
| warpMode | WarpMode | تعداد [`WarpMode`](../../warpmode/) يحدد ما إذا كانت عملية التشويه هذه تستخدم وضع المنظور أو الوضع الثنائي الخط. |

### انظر أيضًا

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode, float) {#warp_3}

تطبق تحويل تشويه، معرف بواسطة مستطيل ومُعَدل، على هذا [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode, 
    float flatness)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| destPoints | PointF[] | مصفوفة من هياكل PointF التي تحدد مُعَدلًا يتم تحويل المستطيل المحدد بواسطة *srcRect* إليه. يمكن أن تحتوي المصفوفة على ثلاثة أو أربعة عناصر. إذا احتوت المصفوفة على ثلاثة عناصر، فإن الزاوية السفلية اليمنى للمُعَدل تُستنتج من النقاط الثلاث الأولى. |
| srcRect | RectangleF | كائن RectangleF يمثل المستطيل الذي يتم تحويله إلى المُعَدل المحدد بواسطة *destPoints*. |
| matrix | Matrix | كائن [`Matrix`](../../matrix/) يحدد تحويلًا هندسيًا لتطبيقه على المسار. |
| warpMode | WarpMode | تعداد [`WarpMode`](../../warpmode/) يحدد ما إذا كانت عملية التشويه هذه تستخدم وضع المنظور أو الوضع الثنائي الخط. |
| flatness | Single | قيمة من 0 إلى 1 تحدد مدى تسطيح المسار الناتج. لمزيد من المعلومات، راجع طرق Flatten. |

### انظر أيضًا

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


