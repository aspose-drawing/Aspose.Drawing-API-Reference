---
title: "Graphics.EnumerateMetafile"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "طريقة Graphics. تُرسل السجلات في ملف Metafile المحدد واحدة تلو الأخرى إلى طريقة رد نداء للعرض عند نقطة محددة باستخدام سمات الصورة المحددة."
type: docs
weight: 460
url: /ar/net/aspose.drawing/graphics/enumeratemetafile/
---
## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_11}

تُرسل السجلات في [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدة تلو الأخرى، إلى طريقة رد نداء للعرض عند نقطة محددة باستخدام سمات الصورة المحددة.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoint | PointF | بنية [`PointF`](../../pointf/) التي تحدد موقع الزاوية العليا اليسرى للملف المرسوم. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) التي تحدد معلومات سمات الصورة للصور المرسومة. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_10}

تُرسل السجلات في [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدة تلو الأخرى، إلى طريقة رد نداء للعرض عند نقطة محددة.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoint | PointF | بنية [`PointF`](../../pointf/) التي تحدد موقع الزاوية العليا اليسرى للملف المرسوم. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc) {#enumeratemetafile_15}

تُرسل السجلات في [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدة تلو الأخرى، إلى طريقة رد نداء للعرض في متوازي أضلاع محدد.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoints | PointF[] | مصفوفة من ثلاث بنى [`PointF`](../../pointf/) تُحدد متوازي أضلاع يحدد حجم وموقع الملف المرسوم. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc) {#enumeratemetafile_3}

تُرسل السجلات في [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدة تلو الأخرى، إلى طريقة رد نداء للعرض عند نقطة محددة.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoint | Point | بنية [`Point`](../../point/) التي تحدد موقع الزاوية العليا اليسرى للملف المرسوم. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_4}

تُرسل السجلات في [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدة تلو الأخرى، إلى طريقة رد نداء للعرض عند نقطة محددة.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoint | Point | بنية [`Point`](../../point/) التي تحدد موقع الزاوية العليا اليسرى للملف المرسوم. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_5}

تُرسل السجلات في [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدة تلو الأخرى، إلى طريقة رد نداء للعرض عند نقطة محددة باستخدام سمات الصورة المحددة.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoint | Point | بنية [`Point`](../../point/) التي تحدد موقع الزاوية العليا اليسرى للملف المرسوم. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) التي تحدد معلومات سمات الصورة للصور المرسومة. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc) {#enumeratemetafile_33}

تُرسل سجلات [`Metafile`](../../../aspose.drawing.imaging/metafile/) المحدد، واحدة تلو الأخرى، إلى طريقة رد نداء للعرض في مستطيل محدد.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destRect | RectangleF | بنية [`RectangleF`](../../rectanglef/) التي تحدد موقع وحجم الملف المرسوم. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_34}

تُرسل سجلات [`Metafile`](../../../aspose.drawing.imaging/metafile/) المحدد، واحدة تلو الأخرى، إلى طريقة رد نداء للعرض في مستطيل محدد.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destRect | RectangleF | بنية [`RectangleF`](../../rectanglef/) التي تحدد موقع وحجم الملف المرسوم. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_35}

تُرسل سجلات [`Metafile`](../../../aspose.drawing.imaging/metafile/) المحدد، واحدة تلو الأخرى، إلى طريقة رد نداء للعرض في مستطيل محدد باستخدام سمات الصورة المحددة.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destRect | RectangleF | بنية [`RectangleF`](../../rectanglef/) التي تحدد موقع وحجم الملف المرسوم. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) التي تحدد معلومات سمات الصورة للصور المرسومة. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc) {#enumeratemetafile_27}

تُرسل سجلات [`Metafile`](../../../aspose.drawing.imaging/metafile/) المحدد، واحدة تلو الأخرى، إلى طريقة رد نداء للعرض في مستطيل محدد.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, EnumerateMetafileProc callback)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destRect | Rectangle | بنية [`Rectangle`](../../rectangle/) التي تحدد موقع وحجم الملف المرسوم. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc) {#enumeratemetafile_9}

تُرسل السجلات في [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدة تلو الأخرى، إلى طريقة رد نداء للعرض عند نقطة محددة.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoint | PointF | بنية [`PointF`](../../pointf/) التي تحدد موقع الزاوية العليا اليسرى للملف المرسوم. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_16}

تُرسل السجلات في [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدة تلو الأخرى، إلى طريقة رد نداء للعرض في متوازي أضلاع محدد.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoints | PointF[] | مصفوفة من ثلاث بنى [`PointF`](../../pointf/) تُحدد متوازي أضلاع يحدد حجم وموقع الملف المرسوم. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_22}

تُرسل السجلات في [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدة تلو الأخرى، إلى طريقة رد نداء للعرض في متوازي أضلاع محدد.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoints | Point[] | مصفوفة من ثلاث بنى [`Point`](../../point/) تُحدد متوازي أضلاع يحدد حجم وموقع الملف المرسوم. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc) {#enumeratemetafile_21}

تُرسل السجلات في [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدة تلو الأخرى، إلى طريقة رد نداء للعرض في متوازي أضلاع محدد.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, EnumerateMetafileProc callback)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoints | Point[] | مصفوفة من ثلاث بنى [`Point`](../../point/) تُحدد متوازي أضلاع يحدد حجم وموقع الملف المرسوم. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_20}

تُرسل السجلات في مستطيل مختار من [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدة تلو الأخرى، إلى طريقة رد نداء للعرض في متوازي أضلاع محدد باستخدام سمات الصورة المحددة.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoints | Point[] | مصفوفة من ثلاث بنى [`Point`](../../point/) تُحدد متوازي أضلاع يحدد حجم وموقع الملف المرسوم. |
| srcRect | Rectangle | بنية [`Rectangle`](../../rectangle/) التي تحدد الجزء من ملف الميتا، نسبةً إلى زاويته العليا اليسرى، للرسمة. |
| unit | GraphicsUnit | عضو من تعداد [`GraphicsUnit`](../../graphicsunit/) الذي يحدد وحدة القياس المستخدمة لتحديد الجزء من ملف الميتا الذي يحتويه المستطيل المحدد بواسطة المعامل *srcRect*. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) التي تحدد معلومات سمات الصورة للصور المرسومة. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_19}

تُرسل السجلات في مستطيل مختار من [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدة تلو الأخرى، إلى طريقة رد نداء للعرض في متوازي أضلاع محدد.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoints | Point[] | مصفوفة من ثلاث بنى [`Point`](../../point/) تُحدد متوازي أضلاع يحدد حجم وموقع الملف المرسوم. |
| srcRect | Rectangle | بنية [`Rectangle`](../../rectangle/) التي تحدد الجزء من ملف الميتا، نسبةً إلى زاويته العليا اليسرى، للرسمة. |
| srcUnit | GraphicsUnit | عضو من تعداد [`GraphicsUnit`](../../graphicsunit/) الذي يحدد وحدة القياس المستخدمة لتحديد الجزء من ملف الميتا الذي يحتويه المستطيل المحدد بواسطة المعامل *srcRect*. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_18}

تُرسل السجلات في مستطيل مختار من [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدة تلو الأخرى، إلى طريقة رد نداء للعرض في متوازي أضلاع محدد.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoints | Point[] | مصفوفة من ثلاث بنى [`Point`](../../point/) تُحدد متوازي أضلاع يحدد حجم وموقع الملف المرسوم. |
| srcRect | Rectangle | بنية [`Rectangle`](../../rectangle/) التي تحدد الجزء من ملف الميتا، نسبةً إلى زاويته العليا اليسرى، للرسمة. |
| srcUnit | GraphicsUnit | عضو من تعداد [`GraphicsUnit`](../../graphicsunit/) الذي يحدد وحدة القياس المستخدمة لتحديد الجزء من ملف الميتا الذي يحتويه المستطيل المحدد بواسطة المعامل *srcRect*. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_14}

تُرسل السجلات في مستطيل مختار من [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدة تلو الأخرى، إلى طريقة رد نداء للعرض في متوازي أضلاع محدد باستخدام سمات الصورة المحددة.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoints | PointF[] | مصفوفة من ثلاث بنى [`PointF`](../../pointf/) تُحدد متوازي أضلاع يحدد حجم وموقع الملف المرسوم. |
| srcRect | RectangleF | بنية [`RectangleF`](../../rectanglef/) التي تحدد الجزء من ملف الميتا، نسبةً إلى زاويته العليا اليسرى، للرسمة. |
| unit | GraphicsUnit | عضو من تعداد [`GraphicsUnit`](../../graphicsunit/) الذي يحدد وحدة القياس المستخدمة لتحديد الجزء من ملف الميتا الذي يحتويه المستطيل المحدد بواسطة المعامل *srcRect*. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) التي تحدد معلومات سمات الصورة للصور المرسومة. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_13}

تُرسل السجلات في مستطيل مختار من [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدة تلو الأخرى، إلى طريقة رد نداء للعرض في متوازي أضلاع محدد.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoints | PointF[] | مصفوفة من ثلاث بنى [`PointF`](../../pointf/) تُحدد متوازي أضلاع يحدد حجم وموقع الملف المرسوم. |
| srcRect | RectangleF | بنية [`RectangleF`](../../rectanglef/) التي تحدد الجزء من ملف الميتا، نسبةً إلى زاويته العليا اليسرى، للرسمة. |
| srcUnit | GraphicsUnit | عضو من تعداد [`GraphicsUnit`](../../graphicsunit/) الذي يحدد وحدة القياس المستخدمة لتحديد الجزء من ملف الميتا الذي يحتويه المستطيل المحدد بواسطة المعامل *srcRect*. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_12}

يرسل السجلات في مستطيل مختار من S[`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدًا تلو الآخر، إلى طريقة رد نداء لعرضها في متوازي أضلاع محدد.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoints | PointF[] | مصفوفة من ثلاث بنى [`PointF`](../../pointf/) تُحدد متوازي أضلاع يحدد حجم وموقع الملف المرسوم. |
| srcRect | RectangleF | بنية [`RectangleF`](../../rectanglef/) التي تحدد الجزء من ملف الميتا، نسبةً إلى زاويته العليا اليسرى، للرسمة. |
| srcUnit | GraphicsUnit | عضو من تعداد [`GraphicsUnit`](../../graphicsunit/) الذي يحدد وحدة القياس المستخدمة لتحديد الجزء من ملف الميتا الذي يحتويه المستطيل المحدد بواسطة المعامل *srcRect*. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_26}

يرسل سجلات مستطيل مختار من [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدًا تلو الآخر، إلى طريقة رد نداء لعرضها في مستطيل محدد باستخدام سمات الصورة المحددة.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destRect | Rectangle | بنية [`Rectangle`](../../rectangle/) التي تحدد موقع وحجم الملف المرسوم. |
| srcRect | Rectangle | بنية [`Rectangle`](../../rectangle/) التي تحدد الجزء من ملف الميتا، نسبةً إلى زاويته العليا اليسرى، للرسمة. |
| unit | GraphicsUnit | عضو من تعداد [`GraphicsUnit`](../../graphicsunit/) الذي يحدد وحدة القياس المستخدمة لتحديد الجزء من ملف الميتا الذي يحتويه المستطيل المحدد بواسطة المعامل *srcRect*. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) التي تحدد معلومات سمات الصورة للصور المرسومة. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_25}

يرسل سجلات مستطيل مختار من [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدًا تلو الآخر، إلى طريقة رد نداء لعرضها في مستطيل محدد.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destRect | Rectangle | بنية [`Rectangle`](../../rectangle/) التي تحدد موقع وحجم الملف المرسوم. |
| srcRect | Rectangle | بنية [`Rectangle`](../../rectangle/) التي تحدد الجزء من ملف الميتا، نسبةً إلى زاويته العليا اليسرى، للرسمة. |
| srcUnit | GraphicsUnit | عضو من تعداد [`GraphicsUnit`](../../graphicsunit/) الذي يحدد وحدة القياس المستخدمة لتحديد الجزء من ملف الميتا الذي يحتويه المستطيل المحدد بواسطة المعامل *srcRect*. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_24}

يرسل سجلات مستطيل مختار من [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدًا تلو الآخر، إلى طريقة رد نداء لعرضها في مستطيل محدد.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destRect | Rectangle | بنية [`Rectangle`](../../rectangle/) التي تحدد موقع وحجم الملف المرسوم. |
| srcRect | Rectangle | بنية [`Rectangle`](../../rectangle/) التي تحدد الجزء من ملف الميتا، نسبةً إلى زاويته العليا اليسرى، للرسمة. |
| srcUnit | GraphicsUnit | عضو من تعداد [`GraphicsUnit`](../../graphicsunit/) الذي يحدد وحدة القياس المستخدمة لتحديد الجزء من ملف الميتا الذي يحتويه المستطيل المحدد بواسطة المعامل *srcRect*. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_17}

يرسل السجلات في [`Metafile`](../../../aspose.drawing.imaging/metafile/) المحدد، واحدًا تلو الآخر، إلى طريقة رد نداء لعرضها في متوازي أضلاع محدد باستخدام سمات الصورة المحددة.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoints | PointF[] | مصفوفة من ثلاث بنى [`PointF`](../../pointf/) تُحدد متوازي أضلاع يحدد حجم وموقع الملف المرسوم. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) التي تحدد معلومات سمات الصورة للصور المرسومة. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_32}

يرسل سجلات مستطيل مختار من [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدًا تلو الآخر، إلى طريقة رد نداء لعرضها في مستطيل محدد باستخدام سمات الصورة المحددة.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destRect | RectangleF | بنية [`RectangleF`](../../rectanglef/) التي تحدد موقع وحجم الملف المرسوم. |
| srcRect | RectangleF | بنية [`RectangleF`](../../rectanglef/) التي تحدد الجزء من ملف الميتا، نسبةً إلى زاويته العليا اليسرى، للرسمة. |
| unit | GraphicsUnit | عضو من تعداد [`GraphicsUnit`](../../graphicsunit/) الذي يحدد وحدة القياس المستخدمة لتحديد الجزء من ملف الميتا الذي يحتويه المستطيل المحدد بواسطة المعامل *srcRect*. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) التي تحدد معلومات سمات الصورة للصور المرسومة. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_30}

يرسل سجلات مستطيل مختار من [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدًا تلو الآخر، إلى طريقة رد نداء لعرضها في مستطيل محدد.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destRect | RectangleF | بنية [`RectangleF`](../../rectanglef/) التي تحدد موقع وحجم الملف المرسوم. |
| srcRect | RectangleF | بنية [`RectangleF`](../../rectanglef/) التي تحدد الجزء من ملف الميتا، نسبةً إلى زاويته العليا اليسرى، للرسمة. |
| srcUnit | GraphicsUnit | عضو من تعداد [`GraphicsUnit`](../../graphicsunit/) الذي يحدد وحدة القياس المستخدمة لتحديد الجزء من ملف الميتا الذي يحتويه المستطيل المحدد بواسطة المعامل *srcRect*. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_2}

يرسل السجلات في مستطيل مختار من [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدًا تلو الآخر، إلى طريقة رد نداء لعرضها عند نقطة محددة باستخدام سمات الصورة المحددة.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoint | Point | بنية [`Point`](../../point/) التي تحدد موقع الزاوية العليا اليسرى للملف المرسوم. |
| srcRect | Rectangle | بنية [`Rectangle`](../../rectangle/) التي تحدد الجزء من ملف الميتا، نسبةً إلى زاويته العليا اليسرى، للرسمة. |
| unit | GraphicsUnit | عضو من تعداد [`GraphicsUnit`](../../graphicsunit/) الذي يحدد وحدة القياس المستخدمة لتحديد الجزء من ملف الميتا الذي يحتويه المستطيل المحدد بواسطة المعامل *srcRect*. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) التي تحدد معلومات سمات الصورة للصور المرسومة. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_1}

يرسل السجلات في مستطيل مختار من [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدًا تلو الآخر، إلى طريقة رد نداء لعرضها عند نقطة محددة.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoint | Point | بنية [`Point`](../../point/) التي تحدد موقع الزاوية العليا اليسرى للملف المرسوم. |
| srcRect | Rectangle | بنية [`Rectangle`](../../rectangle/) التي تحدد الجزء من ملف الميتا، نسبةً إلى زاويته العليا اليسرى، للرسمة. |
| srcUnit | GraphicsUnit | عضو من تعداد [`GraphicsUnit`](../../graphicsunit/) الذي يحدد وحدة القياس المستخدمة لتحديد الجزء من ملف الميتا الذي يحتويه المستطيل المحدد بواسطة المعامل *srcRect*. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile}

يرسل السجلات في مستطيل مختار من [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدًا تلو الآخر، إلى طريقة رد نداء لعرضها عند نقطة محددة.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoint | Point | بنية [`Point`](../../point/) التي تحدد موقع الزاوية العليا اليسرى للملف المرسوم. |
| srcRect | Rectangle | بنية [`Rectangle`](../../rectangle/) التي تحدد الجزء من ملف الميتا، نسبةً إلى زاويته العليا اليسرى، للرسمة. |
| srcUnit | GraphicsUnit | عضو من تعداد [`GraphicsUnit`](../../graphicsunit/) الذي يحدد وحدة القياس المستخدمة لتحديد الجزء من ملف الميتا الذي يحتويه المستطيل المحدد بواسطة المعامل *srcRect*. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_28}

تُرسل سجلات [`Metafile`](../../../aspose.drawing.imaging/metafile/) المحدد، واحدة تلو الأخرى، إلى طريقة رد نداء للعرض في مستطيل محدد.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destRect | Rectangle | بنية [`RectangleF`](../../rectanglef/) التي تحدد موقع وحجم الملف المرسوم. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_8}

يرسل السجلات في مستطيل مختار من [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدًا تلو الآخر، إلى طريقة رد نداء لعرضها عند نقطة محددة باستخدام سمات الصورة المحددة.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoint | PointF | بنية [`PointF`](../../pointf/) التي تحدد موقع الزاوية العليا اليسرى للملف المرسوم. |
| srcRect | RectangleF | بنية [`RectangleF`](../../rectanglef/) التي تحدد الجزء من ملف الميتا، نسبةً إلى زاويته العليا اليسرى، للرسمة. |
| unit | GraphicsUnit | عضو من تعداد [`GraphicsUnit`](../../graphicsunit/) الذي يحدد وحدة القياس المستخدمة لتحديد الجزء من ملف الميتا الذي يحتويه المستطيل المحدد بواسطة المعامل *srcRect*. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) التي تحدد معلومات سمات الصورة للصور المرسومة. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_7}

يرسل السجلات في مستطيل مختار من [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدًا تلو الآخر، إلى طريقة رد نداء لعرضها عند نقطة محددة.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoint | PointF | بنية [`PointF`](../../pointf/) التي تحدد موقع الزاوية العليا اليسرى للملف المرسوم. |
| srcRect | RectangleF | بنية [`RectangleF`](../../rectanglef/) التي تحدد الجزء من ملف الميتا، نسبةً إلى زاويته العليا اليسرى، للرسمة. |
| srcUnit | GraphicsUnit | عضو من تعداد [`GraphicsUnit`](../../graphicsunit/) الذي يحدد وحدة القياس المستخدمة لتحديد الجزء من ملف الميتا الذي يحتويه المستطيل المحدد بواسطة المعامل *srcRect*. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_6}

يرسل السجلات في مستطيل مختار من [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدًا تلو الآخر، إلى طريقة رد نداء لعرضها عند نقطة محددة.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoint | PointF | بنية [`PointF`](../../pointf/) التي تحدد موقع الزاوية العليا اليسرى للملف المرسوم. |
| srcRect | RectangleF | هيكل System.Drawing.RectangleF الذي يحدد الجزء من ملف الميتا، بالنسبة للزاوية العليا اليسرى، للرسم. |
| srcUnit | GraphicsUnit | عضو من تعداد [`GraphicsUnit`](../../graphicsunit/) الذي يحدد وحدة القياس المستخدمة لتحديد الجزء من ملف الميتا الذي يحتويه المستطيل المحدد بواسطة المعامل *srcRect*. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_23}

يرسل السجلات في [`Metafile`](../../../aspose.drawing.imaging/metafile/) المحدد، واحدًا تلو الآخر، إلى طريقة رد نداء لعرضها في متوازي أضلاع محدد باستخدام سمات الصورة المحددة.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destPoints | Point[] | مصفوفة من ثلاث بنى [`Point`](../../point/) تُحدد متوازي أضلاع يحدد حجم وموقع الملف المرسوم. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) التي تحدد معلومات سمات الصورة للصور المرسومة. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_31}

يرسل سجلات مستطيل مختار من [`Metafile`](../../../aspose.drawing.imaging/metafile/)، واحدًا تلو الآخر، إلى طريقة رد نداء لعرضها في مستطيل محدد.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destRect | RectangleF | بنية [`RectangleF`](../../rectanglef/) التي تحدد موقع وحجم الملف المرسوم. |
| srcRect | RectangleF | بنية [`RectangleF`](../../rectanglef/) التي تحدد الجزء من ملف الميتا، نسبةً إلى زاويته العليا اليسرى، للرسمة. |
| srcUnit | GraphicsUnit | عضو في تعداد [`GraphicsUnit`](../../graphicsunit/) الذي يحدد وحدة القياس المستخدمة لتحديد الجزء من ملف الميتا الذي يحتويه المستطيل المحدد بواسطة المعامل *srcRect*. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_29}

تُرسل سجلات [`Metafile`](../../../aspose.drawing.imaging/metafile/) المحدد، واحدة تلو الأخرى، إلى طريقة رد نداء للعرض في مستطيل محدد باستخدام سمات الصورة المحددة.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) للتعداد. |
| destRect | Rectangle | بنية [`Rectangle`](../../rectangle/) التي تحدد موقع وحجم الملف المرسوم. |
| callback | EnumerateMetafileProc | المندوب [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) الذي يحدد الطريقة التي تُرسل إليها سجلات ملف الميتا. |
| callbackData | IntPtr | مؤشر داخلي مطلوب، لكنه مُهمل. يمكنك تمرير الصفر لهذا المعامل. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) التي تحدد معلومات سمات الصورة للصور المرسومة. |

### انظر أيضًا

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


