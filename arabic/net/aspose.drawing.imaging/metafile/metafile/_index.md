---
title: "Metafile.Metafile"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "منشئ Metafile. يهيئ مثيلاً جديداً لفئة Metafile من المقبض المحدد"
type: docs
weight: 10
url: /ar/net/aspose.drawing.imaging/metafile/metafile/
---
## Metafile(IntPtr, bool) {#constructor_1}

يهيئ مثيلاً جديداً لفئة [`Metafile`](../) من المقبض المحدد.

```csharp
public Metafile(IntPtr henhmetafile, bool deleteEmf)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| henhmetafile | IntPtr | مقبض إلى ملف ميتا محسّن. |
| deleteEmf | Boolean | true لحذف مقبض ملف الميتا المحسن عند حذف Metafile؛ وإلا false. |

### انظر أيضًا

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(IntPtr, EmfType) {#constructor}

يهيئ مثيلاً جديداً لفئة [`Metafile`](../) من المقبض المحدد لسياق الجهاز وتعداد EmfType الذي يحدد تنسيق Metafile.

```csharp
public Metafile(IntPtr referenceHdc, EmfType emfType)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| referenceHdc | IntPtr | المقبض إلى سياق جهاز. |
| emfType | EmfType | تعداد EmfType الذي يحدد تنسيق Metafile. |

### انظر أيضًا

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string) {#constructor_6}

يهيئ مثيلاً جديداً لفئة [`Metafile`](../) من اسم الملف المحدد.

```csharp
public Metafile(string filename)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| اسم الملف | String | سلسلة تمثل اسم الملف الذي يُنشأ منه Metafile الجديد. |

### انظر أيضًا

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(string, IntPtr) {#constructor_7}

يهيئ مثيلاً جديداً لفئة [`Metafile`](../) من اسم الملف المحدد.

```csharp
public Metafile(string filename, IntPtr referenceHdc)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| اسم الملف | String | سلسلة تمثل اسم الملف الذي يُنشأ منه Metafile الجديد. |
| referenceHdc | IntPtr | مقبض Windows إلى سياق جهاز. |

### انظر أيضًا

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream) {#constructor_2}

يهيئ مثيلاً جديداً لفئة [`Metafile`](../) من تدفق البيانات المحدد.

```csharp
public Metafile(Stream stream)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| stream | Stream | التدفق الذي يُنشأ منه Metafile الجديد. |

### انظر أيضًا

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr) {#constructor_3}

يهيئ مثيلاً جديداً لفئة [`Metafile`](../) من تدفق البيانات المحدد ومقبض Windows إلى سياق جهاز. /&gt;.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| stream | Stream | تدفق يحتوي على البيانات لهذا Metafile. |
| referenceHdc | IntPtr | مقبض Windows إلى سياق جهاز لكائن Metafile. |

### انظر أيضًا

* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, EmfType) {#constructor_4}

يهيئ مثيلاً جديداً لفئة [`Metafile`](../) من تدفق البيانات المحدد، ومقبض Windows إلى سياق جهاز، وتعداد EmfType الذي يحدد تنسيق Metafile.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, EmfType type)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| stream | Stream | تدفق يحتوي على البيانات لهذا Metafile. |
| referenceHdc | IntPtr | مقبض Windows إلى سياق جهاز. |
| نوع | EmfType | تعداد EmfType الذي يحدد تنسيق Metafile. |

### انظر أيضًا

* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Metafile(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) {#constructor_5}

يهيئ مثيلاً جديداً لفئة [`Metafile`](../) من تدفق البيانات المحدد، ومقبض Windows إلى سياق جهاز، وتعداد EmfType الذي يحدد تنسيق Metafile.

```csharp
public Metafile(Stream stream, IntPtr referenceHdc, RectangleF frameRect, 
    MetafileFrameUnit frameUnit, EmfType type)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| stream | Stream | تدفق يحتوي على البيانات لهذا Metafile. |
| referenceHdc | IntPtr | مقبض Windows إلى سياق جهاز. |
| frameRect | RectangleF | مستطيل يمثل المستطيل الذي يحد الـ Metafile الجديد. |
| frameUnit | MetafileFrameUnit | MetafileFrameUnit يحدد وحدة القياس لـ frameRect. |
| نوع | EmfType | تعداد EmfType الذي يحدد تنسيق Metafile. |

### انظر أيضًا

* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* enum [MetafileFrameUnit](../../metafileframeunit/)
* enum [EmfType](../../emftype/)
* class [Metafile](../)
* namespace [Aspose.Drawing.Imaging](../../metafile/)
* assembly [Aspose.Drawing.Common](../../../)


