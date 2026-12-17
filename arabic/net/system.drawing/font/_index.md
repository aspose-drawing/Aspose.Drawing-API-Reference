---
title: "الفئة Font"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "الفئة System.Drawing.Font. تعرف تنسيقًا معينًا للنص بما في ذلك نوع الخط وحجمه وسماته. لا يمكن وراثة هذه الفئة"
type: docs
weight: 490
url: /ar/net/system.drawing/font/
---
## Font class

يُعرّف تنسيقًا معينًا للنص، بما في ذلك نوع الخط، الحجم، وسمات النمط. لا يمكن وراثة هذه الفئة.

```csharp
public sealed class Font : IDisposable
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [Font](font/#constructor)(Font, FontStyle) | يُنشئ مثيلًا جديدًا من الفئة `Font` يستخدم الخط الموجود المحدد وتعداد FontStyle. |
| [Font](font/#constructor_1)(FontFamily, float) | يُنشئ مثيلًا جديدًا من الفئة `Font`. |
| [Font](font/#constructor_7)(string, float) | يُنشئ مثيلًا جديدًا من الفئة `Font` باستخدام حجم محدد. |
| [Font](font/#constructor_2)(FontFamily, float, FontStyle) | يُنشئ مثيلًا جديدًا من الفئة `Font` باستخدام حجم ونمط محددين. |
| [Font](font/#constructor_6)(FontFamily, float, GraphicsUnit) | يُنشئ مثيلًا جديدًا من الفئة `Font` باستخدام حجم ووحدة محددين. يضبط النمط إلى Regular. |
| [Font](font/#constructor_8)(string, float, FontStyle) | يُنشئ مثيلًا جديدًا من الفئة `Font` باستخدام حجم ونمط محددين. |
| [Font](font/#constructor_12)(string, float, GraphicsUnit) | يُنشئ مثيلًا جديدًا من الفئة `Font` باستخدام حجم ووحدة محددين. النمط مضبوط على Regular. |
| [Font](font/#constructor_3)(FontFamily, float, FontStyle, GraphicsUnit) | يُنشئ مثيلًا جديدًا من الفئة `Font` باستخدام حجم، نمط، ووحدة محددين. |
| [Font](font/#constructor_9)(string, float, FontStyle, GraphicsUnit) | يُنشئ مثيلًا جديدًا من الفئة `Font` باستخدام حجم، نمط، ووحدة محددين. |
| [Font](font/#constructor_4)(FontFamily, float, FontStyle, GraphicsUnit, byte) | يُنشئ مثيلًا جديدًا من الفئة `Font` باستخدام حجم، نمط، وحدة، ومجموعة أحرف محددة. |
| [Font](font/#constructor_10)(string, float, FontStyle, GraphicsUnit, byte) | يُنشئ مثيلًا جديدًا من الفئة `Font` باستخدام حجم، نمط، وحدة، ومجموعة أحرف محددة. |
| [Font](font/#constructor_5)(FontFamily, float, FontStyle, GraphicsUnit, byte, bool) | يُنشئ مثيلًا جديدًا من الفئة `Font` باستخدام حجم، نمط، وحدة، ومجموعة أحرف محددة. |
| [Font](font/#constructor_11)(string, float, FontStyle, GraphicsUnit, byte, bool) | يُنشئ مثيلًا جديدًا من الفئة `Font` باستخدام الحجم، النمط، الوحدة، ومجموعة الأحرف المحددة. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Bold](../../system.drawing/font/bold/) { get; } | يحصل على قيمة تشير إلى ما إذا كان هذا Font غامقًا. |
| [FontFamily](../../system.drawing/font/fontfamily/) { get; } | يحصل على FontFamily المرتبط بهذا Font. |
| [GdiCharSet](../../system.drawing/font/gdicharset/) { get; } | يحصل على قيمة بايت تحدد مجموعة أحرف GDI التي يستخدمها هذا Font. |
| [GdiVerticalFont](../../system.drawing/font/gdiverticalfont/) { get; } | يحصل على قيمة تشير إلى ما إذا كان هذا Font مشتقًا من خط عمودي GDI. |
| [Height](../../system.drawing/font/height/) { get; } | يحصل على تباعد الأسطر لهذا font. |
| [IsSystemFont](../../system.drawing/font/issystemfont/) { get; } | يحصل على قيمة تشير إلى ما إذا كان الخط عضوًا في SystemFonts. |
| [Italic](../../system.drawing/font/italic/) { get; } | يحصل على قيمة تشير إلى ما إذا كان هذا Font مائلًا. |
| [Name](../../system.drawing/font/name/) { get; } | يحصل على اسم الوجه لهذا Font. |
| [OriginalFontName](../../system.drawing/font/originalfontname/) { get; } | يحصل على اسم الخط المحدد أصلاً. |
| [Size](../../system.drawing/font/size/) { get; } | يحصل على حجم الـ em لهذا Font مقاسًا بالوحدات المحددة بواسطة خاصية Unit. |
| [SizeInPoints](../../system.drawing/font/sizeinpoints/) { get; } | يحصل على حجم الـ em، بالنقاط، لهذا Font. |
| [Strikeout](../../system.drawing/font/strikeout/) { get; } | يحصل على قيمة تشير إلى ما إذا كان هذا Font يحدد خطًا أفقيًا عبر الخط. |
| [Style](../../system.drawing/font/style/) { get; } | يحصل على معلومات النمط لهذا Font. |
| [SystemFontName](../../system.drawing/font/systemfontname/) { get; } | يحصل على اسم الخط النظامي إذا كانت خاصية IsSystemFont تُعيد true. |
| [Underline](../../system.drawing/font/underline/) { get; } | يحصل على قيمة تشير إلى ما إذا كان هذا Font مُسطّرًا. |
| [Unit](../../system.drawing/font/unit/) { get; } | يحصل على وحدة القياس لهذا Font. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [Clone](../../system.drawing/font/clone/)() | ينشئ نسخة مطابقة من هذا Font. |
| [Dispose](../../system.drawing/font/dispose/)() | يطلق جميع الموارد المستخدمة بواسطة هذا Font. |
| override [Equals](../../system.drawing/font/equals/)(object) | يشير إلى ما إذا كان الكائن المحدد هو Font ويملك نفس قيم الخصائص FontFamily و GdiVerticalFont و GdiCharSet و Style و Size و Unit مثل هذا Font. |
| override [GetHashCode](../../system.drawing/font/gethashcode/)() | يحصل على رمز التجزئة لهذا Font. |
| [GetHeight](../../system.drawing/font/getheight/#getheight)() | يعيد تباعد الأسطر، بالبكسل، لهذا font. |
| [GetHeight](../../system.drawing/font/getheight/#getheight_1)(float) | يعيد الارتفاع، بالبكسل، لهذا Font عند رسمه على جهاز بالدقة العمودية المحددة. |
| [GetHeight](../../system.drawing/font/getheight/#getheight_2)(Graphics) | يعيد تباعد الأسطر، بالوحدة الحالية لرسومات Graphics المحددة، لهذا font. |
| override [ToString](../../system.drawing/font/tostring/)() | يعيد تمثيلًا نصيًا قابلًا للقراءة البشرية لهذا Font. |

### انظر أيضًا

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


