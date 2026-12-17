---
title: "ImageAttributes.SetWrapMode"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "طريقة ImageAttributes. تحدد وضع الالتفاف المستخدم لتحديد كيفية تجانب نسيج عبر شكل أو على حدود الشكل. يتم تجانب النسيج عبر الشكل لملئه عندما يكون النسيج أصغر من الشكل الذي يملأه"
type: docs
weight: 240
url: /ar/net/aspose.drawing.imaging/imageattributes/setwrapmode/
---
## SetWrapMode(WrapMode) {#setwrapmode}

يضبط وضع الالتفاف المستخدم لتحديد كيفية تكرار النسيج عبر شكل، أو عند حدود الشكل. يتم تكرار النسيج عبر الشكل لملئه عندما يكون النسيج أصغر من الشكل الذي يتم ملئه.

```csharp
public void SetWrapMode(WrapMode mode)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| وضع | WrapMode | عنصر من WrapMode يحدد كيفية استخدام النسخ المتكررة من الصورة لتجميع منطقة. |

### انظر أيضًا

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color) {#setwrapmode_1}

يضبط وضع الالتفاف واللون المستخدم لتحديد كيفية تغطية القوام على شكل، أو عند حدود الشكل. يتم تغطية القوام على الشكل لملئه عندما يكون القوام أصغر من الشكل الذي يتم تعبئته.

```csharp
public void SetWrapMode(WrapMode mode, Color color)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| وضع | WrapMode | عنصر من WrapMode يحدد كيفية استخدام النسخ المتكررة من الصورة لتجميع منطقة. |
| color | Color | كائن Color يحدد لون البكسلات خارج الصورة المرسومة. يكون هذا اللون مرئيًا إذا تم تعيين معامل الوضع إلى Clamp وكان المستطيل المصدر الممرّر إلى [`DrawImage`](../../../aspose.drawing/graphics/drawimage/) أكبر من الصورة نفسها. |

### انظر أيضًا

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color, bool) {#setwrapmode_2}

يضبط وضع الالتفاف واللون المستخدم لتحديد كيفية تغطية القوام على شكل، أو عند حدود الشكل. يتم تغطية القوام على الشكل لملئه عندما يكون القوام أصغر من الشكل الذي يتم تعبئته.

```csharp
public void SetWrapMode(WrapMode mode, Color color, bool clamp)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| وضع | WrapMode | عنصر من WrapMode يحدد كيفية استخدام النسخ المتكررة من الصورة لتجميع منطقة. |
| color | Color | كائن لون يحدد لون البكسلات خارج الصورة المرسومة. يكون هذا اللون مرئيًا إذا تم تعيين معامل الوضع إلى Clamp وكان المستطيل المصدر الممرّر إلى [`DrawImage`](../../../aspose.drawing/graphics/drawimage/) أكبر من الصورة نفسها. |
| قابض | Boolean | هذا المعامل لا يؤثر. اضبطه على false. |

### انظر أيضًا

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)


