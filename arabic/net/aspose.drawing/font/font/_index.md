---
title: "Font.Font"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "منشئ Font. يُنشئ نسخة جديدة من الفئة Font باستخدام Font الموجود المحدد وتعداد FontStyle"
type: docs
weight: 10
url: /ar/net/aspose.drawing/font/font/
---
## Font(Font, FontStyle) {#constructor}

يُنشئ نسخة جديدة من الفئة [`Font`](../) باستخدام Font الموجود المحدد وتعداد FontStyle..

```csharp
public Font(Font prototype, FontStyle newStyle)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| prototype | Font | الـ Font الموجود الذي سيتم إنشاء الـ Font الجديد منه. |
| newStyle | FontStyle | الـ FontStyle لتطبيقه على الـ Font الجديد. يمكن دمج قيم متعددة من تعداد FontStyle باستخدام عامل OR. |

### انظر أيضًا

* enum [FontStyle](../../fontstyle/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float) {#constructor_1}

يُنشئ نسخة جديدة من الفئة [`Font`](../).

```csharp
public Font(FontFamily family, float emSize)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| family | FontFamily | الـ FontFamily للـ Font الجديد. |
| emSize | Single | حجم em، بالنقاط، للخط الجديد. |

### انظر أيضًا

* class [FontFamily](../../fontfamily/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle) {#constructor_2}

يُنشئ نسخة جديدة من الفئة [`Font`](../) باستخدام حجم ونمط محددين..

```csharp
public Font(FontFamily family, float emSize, FontStyle style)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| family | FontFamily | الـ FontFamily للـ Font الجديد. |
| emSize | Single | حجم em، بالنقاط، للخط الجديد. |
| نمط | FontStyle | الـ FontStyle للخط الجديد. |

### انظر أيضًا

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle, GraphicsUnit) {#constructor_3}

يُنشئ نسخة جديدة من الفئة [`Font`](../) باستخدام حجم ونمط ووحدة محددين.

```csharp
public Font(FontFamily family, float emSize, FontStyle style, GraphicsUnit unit)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| family | FontFamily | الـ FontFamily للـ Font الجديد. |
| emSize | Single | حجم الـ em للخط الجديد بالوحدات المحددة بواسطة معامل *unit*. |
| نمط | FontStyle | الـ FontStyle للخط الجديد. |
| unit | GraphicsUnit | وحدة GraphicsUnit للخط الجديد. |

### انظر أيضًا

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle, GraphicsUnit, byte) {#constructor_4}

ينشئ مثيلاً جديداً من الفئة [`Font`](../) باستخدام حجم، نمط، وحدة، ومجموعة أحرف محددة..

```csharp
public Font(FontFamily family, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| family | FontFamily | الـ FontFamily للـ Font الجديد. |
| emSize | Single | حجم الـ em للخط الجديد بالوحدات المحددة بواسطة معامل *unit*. |
| نمط | FontStyle | الـ FontStyle للخط الجديد. |
| unit | GraphicsUnit | وحدة GraphicsUnit للخط الجديد. |
| gdiCharSet | Byte | مجموعة أحرف GDI لاستخدامها مع الخط الجديد. |

### انظر أيضًا

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, FontStyle, GraphicsUnit, byte, bool) {#constructor_5}

ينشئ مثيلاً جديداً من الفئة [`Font`](../) باستخدام حجم، نمط، وحدة، ومجموعة أحرف محددة..

```csharp
public Font(FontFamily family, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet, 
    bool gdiVerticalFont)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| family | FontFamily | الـ FontFamily للـ Font الجديد. |
| emSize | Single | حجم الـ em للخط الجديد بالوحدات المحددة بواسطة معامل *unit*. |
| نمط | FontStyle | الـ FontStyle للخط الجديد. |
| unit | GraphicsUnit | وحدة GraphicsUnit للخط الجديد. |
| gdiCharSet | Byte | مجموعة أحرف GDI لاستخدامها مع الخط الجديد. |
| gdiVerticalFont | Boolean | قيمة منطقية تشير إلى ما إذا كان الخط الجديد مشتقاً من خط عمودي GDI. |

### انظر أيضًا

* class [FontFamily](../../fontfamily/)
* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(FontFamily, float, GraphicsUnit) {#constructor_6}

ينشئ مثيلاً جديداً من الفئة [`Font`](../) باستخدام حجم ووحدة محددين. يضبط النمط إلى Regular.

```csharp
public Font(FontFamily family, float emSize, GraphicsUnit unit)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| family | FontFamily | الـ FontFamily للـ Font الجديد. |
| emSize | Single | حجم الـ em للخط الجديد بالوحدات المحددة بواسطة معامل *unit*. |
| unit | GraphicsUnit | وحدة GraphicsUnit للخط الجديد. |

### انظر أيضًا

* class [FontFamily](../../fontfamily/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float) {#constructor_7}

ينشئ مثيلاً جديداً من الفئة [`Font`](../) باستخدام حجم محدد.

```csharp
public Font(string familyName, float emSize)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| familyName | String | تمثيل نصي لـ FontFamily للخط الجديد. |
| emSize | Single | حجم em، بالنقاط، للخط الجديد. |

### انظر أيضًا

* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle) {#constructor_8}

ينشئ مثيلاً جديداً من الفئة [`Font`](../) باستخدام حجم ونمط محددين.

```csharp
public Font(string familyName, float emSize, FontStyle style)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| familyName | String | تمثيل نصي لـ FontFamily للخط الجديد. |
| emSize | Single | حجم em، بالنقاط، للخط الجديد. |
| نمط | FontStyle | الـ FontStyle للخط الجديد. |

### انظر أيضًا

* enum [FontStyle](../../fontstyle/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle, GraphicsUnit) {#constructor_9}

يُنشئ نسخة جديدة من الفئة [`Font`](../) باستخدام حجم ونمط ووحدة محددين.

```csharp
public Font(string familyName, float emSize, FontStyle style, GraphicsUnit unit)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| familyName | String | تمثيل نصي لـ FontFamily للخط الجديد. |
| emSize | Single | حجم الـ em للخط الجديد بالوحدات المحددة بواسطة معامل *unit*. |
| نمط | FontStyle | الـ FontStyle للخط الجديد. |
| unit | GraphicsUnit | وحدة GraphicsUnit للخط الجديد. |

### انظر أيضًا

* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle, GraphicsUnit, byte) {#constructor_10}

ينشئ مثيلاً جديداً من الفئة [`Font`](../) باستخدام حجم، نمط، وحدة، ومجموعة أحرف محددة.

```csharp
public Font(string familyName, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| familyName | String | تمثيل نصي لـ FontFamily للخط الجديد. |
| emSize | Single | حجم الـ em للخط الجديد بالوحدات المحددة بواسطة معامل *unit*. |
| نمط | FontStyle | الـ FontStyle للخط الجديد. |
| unit | GraphicsUnit | وحدة GraphicsUnit للخط الجديد. |
| gdiCharSet | Byte | بايت يحدد مجموعة أحرف GDI لاستخدامها مع هذا الخط. |

### انظر أيضًا

* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, FontStyle, GraphicsUnit, byte, bool) {#constructor_11}

ينشئ مثيلاً جديداً من الفئة [`Font`](../) باستخدام الحجم، النمط، الوحدة، ومجموعة الأحرف المحددة.

```csharp
public Font(string familyName, float emSize, FontStyle style, GraphicsUnit unit, byte gdiCharSet, 
    bool gdiVerticalFont)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| familyName | String | تمثيل نصي لـ FontFamily للخط الجديد. |
| emSize | Single | حجم الـ em للخط الجديد بالوحدات المحددة بواسطة معامل *unit*. |
| نمط | FontStyle | الـ FontStyle للخط الجديد. |
| unit | GraphicsUnit | وحدة GraphicsUnit للخط الجديد. |
| gdiCharSet | Byte | بايت يحدد مجموعة أحرف GDI لاستخدامها مع هذا الخط. |
| gdiVerticalFont | Boolean | قيمة منطقية تشير إلى ما إذا كان الخط الجديد مشتقاً من خط عمودي GDI. |

### انظر أيضًا

* enum [FontStyle](../../fontstyle/)
* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Font(string, float, GraphicsUnit) {#constructor_12}

ينشئ مثيلاً جديداً من الفئة [`Font`](../) باستخدام حجم ووحدة محددين. النمط مضبوط إلى Regular.

```csharp
public Font(string familyName, float emSize, GraphicsUnit unit)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| familyName | String | تمثيل نصي لـ FontFamily للخط الجديد. |
| emSize | Single | حجم الـ em للخط الجديد بالوحدات المحددة بواسطة معامل *unit*. |
| unit | GraphicsUnit | وحدة GraphicsUnit للخط الجديد. |

### انظر أيضًا

* enum [GraphicsUnit](../../graphicsunit/)
* class [Font](../)
* namespace [Aspose.Drawing](../../font/)
* assembly [Aspose.Drawing.Common](../../../)


