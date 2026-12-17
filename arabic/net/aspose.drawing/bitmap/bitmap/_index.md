---
title: "Bitmap.Bitmap"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "منشئ Bitmap. يهيئ نسخة جديدة من فئة Bitmap بالحجم المحدد"
type: docs
weight: 10
url: /ar/net/aspose.drawing/bitmap/bitmap/
---
## Bitmap(int, int) {#constructor_3}

يهيئ نسخة جديدة من فئة [`Bitmap`](../) بالحجم المحدد.

```csharp
public Bitmap(int width, int height)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| العرض | Int32 | العرض، بوحدات البكسل، للـ Bitmap الجديد. |
| الارتفاع | Int32 | ارتفاع الصورة الجديدة، بوحدات البكسل، للـ Bitmap. |

## ملاحظات

الصيغة الداخلية الوحيدة المدعومة للـ bitmap في الوقت الحالي تعادل `PixelFormat.Format32bppPArgb`.

### انظر أيضًا

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string) {#constructor_8}

ينشئ مثيلاً جديداً من الفئة [`Bitmap`](../) من الملف المحدد.

```csharp
public Bitmap(string filename)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| اسم الملف | String | اسم ملف الـ bitmap. |

### انظر أيضًا

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string, bool) {#constructor_9}

ينشئ مثيلاً جديداً من الفئة [`Bitmap`](../) من الملف المحدد.

```csharp
public Bitmap(string filename, bool useIcm)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| اسم الملف | String | اسم ملف الـ bitmap. |
| useIcm | Boolean | `true` لاستخدام تصحيح اللون لهذا الـ Bitmap؛ وإلا `false`. |

### انظر أيضًا

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream) {#constructor_6}

ينشئ مثيلاً جديداً من الفئة [`Bitmap`](../) من تدفق البيانات المحدد.

```csharp
public Bitmap(Stream stream)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| stream | Stream | تدفق البيانات المستخدم لتحميل الصورة. |

### انظر أيضًا

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream, bool) {#constructor_7}

ينشئ مثيلاً جديداً من الفئة [`Bitmap`](../) من تدفق البيانات المحدد.

```csharp
public Bitmap(Stream stream, bool useIcm)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| stream | Stream | تدفق البيانات المستخدم لتحميل الصورة. |
| useIcm | Boolean | `true` لاستخدام تصحيح اللون لهذا الـ Bitmap؛ وإلا `false`. |

### انظر أيضًا

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, PixelFormat) {#constructor_4}

ينشئ مثيلاً جديداً من الفئة [`Bitmap`](../) بالحجم والصيغة المحددين.

```csharp
public Bitmap(int width, int height, PixelFormat format)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| العرض | Int32 | العرض، بوحدات البكسل، للـ Bitmap الجديد. |
| الارتفاع | Int32 | ارتفاع الصورة الجديدة، بوحدات البكسل، للـ Bitmap. |
| تنسيق | PixelFormat | تعداد PixelFormat للـ Bitmap الجديد. |

### انظر أيضًا

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, int, PixelFormat, int[]) {#constructor_5}

ينشئ مثيلاً جديداً من الفئة [`Bitmap`](../) بالحجم وبيانات البكسل المحددة.

```csharp
public Bitmap(int width, int height, int stride, PixelFormat format, int[] data)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| العرض | Int32 | العرض، بوحدات البكسل، للـ Bitmap الجديد. |
| الارتفاع | Int32 | ارتفاع الصورة الجديدة، بوحدات البكسل، للـ Bitmap. |
| stride | Int32 | الإزاحة بالبايت بين بداية سطر مسح وآخر، يجب أن تكون من مضاعفات الأربعة. |
| تنسيق | PixelFormat | تعداد PixelFormat للـ Bitmap الجديد. |
| البيانات | Int32[] | بيانات البكسل. |

### انظر أيضًا

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image) {#constructor}

ينشئ مثيلاً جديداً من الفئة [`Bitmap`](../) من الصورة الموجودة المحددة.

```csharp
public Bitmap(Image original)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| original | Image | الصورة التي سيتم إنشاء الـ Bitmap الجديد منها. |

### انظر أيضًا

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, Size) {#constructor_1}

ينشئ مثيلاً جديداً من الفئة [`Bitmap`](../) من الصورة الموجودة المحددة، مع تعديل الحجم إلى الحجم المحدد.

```csharp
public Bitmap(Image original, Size newSize)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| original | Image | الصورة التي سيتم إنشاء الـ Bitmap الجديد منها |
| newSize | Size | هيكل Size الذي يمثل حجم الـ Bitmap الجديد. |

### انظر أيضًا

* class [Image](../../image/)
* struct [Size](../../size/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, int, int) {#constructor_2}

ينشئ مثيلاً جديداً من الفئة [`Bitmap`](../) من الصورة الموجودة المحددة، مع تعديل الحجم إلى الحجم المحدد.

```csharp
public Bitmap(Image original, int width, int height)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| original | Image | الصورة التي سيتم إنشاء الـ Bitmap الجديد منها. |
| العرض | Int32 | العرض، بوحدات البكسل، للـ Bitmap الجديد. |
| الارتفاع | Int32 | ارتفاع الصورة الجديدة، بوحدات البكسل، للـ Bitmap. |

### انظر أيضًا

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


