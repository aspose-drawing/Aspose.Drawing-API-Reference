---
title: "Color.FromArgb"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "طريقة Color. ينشئ هيكل Color من قيمة ARGB 32 بت"
type: docs
weight: 1430
url: /ar/net/aspose.drawing/color/fromargb/
---
## FromArgb(int) {#fromargb}

ينشئ هيكل Color من قيمة ARGB 32-بت.

```csharp
public static Color FromArgb(int argb)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| argb | Int32 | قيمة تحدد قيمة ARGB ذات 32 بت. |

### قيمة الإرجاع

بنية Color التي ينشئها هذه الطريقة.

### انظر أيضًا

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, Color) {#fromargb_1}

ينشئ هيكل Color من هيكل Color المحدد، ولكن مع قيمة ألفا الجديدة المحددة. على الرغم من أن هذه الطريقة تسمح بتمرير قيمة 32-بت لقيمة ألفا، فإن القيمة محدودة بـ 8 بت.

```csharp
public static Color FromArgb(int alpha, Color baseColor)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| alpha | Int32 | قيمة alpha للون الجديد. القيم الصالحة هي من 0 إلى 255. |
| baseColor | Color | الـ Color الذي يُنشأ منه اللون الجديد. |

### قيمة الإرجاع

الـ Color الذي تنشئه هذه الطريقة.

### انظر أيضًا

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int) {#fromargb_2}

ينشئ هيكل Color من قيم الألوان 8-بت المحددة (الأحمر، الأخضر، والأزرق). قيمة ألفا هي ضمنيًا 255 (معتمة تمامًا). على الرغم من أن هذه الطريقة تسمح بتمرير قيمة 32-بت لكل مكوّن لون، فإن قيمة كل مكوّن محدودة بـ 8 بت.

```csharp
public static Color FromArgb(int red, int green, int blue)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| red | Int32 | قيمة المكوّن الأحمر للون الجديد. القيم الصالحة هي من 0 إلى 255. |
| green | Int32 | قيمة المكوّن الأخضر للون الجديد. القيم الصالحة هي من 0 إلى 255. |
| blue | Int32 | قيمة المكوّن الأزرق للون الجديد. القيم الصالحة هي من 0 إلى 255. |

### قيمة الإرجاع

الـ Color الذي تنشئه هذه الطريقة.

### انظر أيضًا

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int, int) {#fromargb_3}

ينشئ هيكل Color من القيم الأربعة لمكوّنات ARGB (ألفا، أحمر، أخضر، وأزرق). على الرغم من أن هذه الطريقة تسمح بتمرير قيمة 32-بت لكل مكوّن، فإن قيمة كل مكوّن محدودة بـ 8 بت.

```csharp
public static Color FromArgb(int alpha, int red, int green, int blue)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| alpha | Int32 | المكوّن alpha. القيم الصالحة هي من 0 إلى 255. |
| red | Int32 | المكوّن الأحمر. القيم الصالحة هي من 0 إلى 255. |
| green | Int32 | المكوّن الأخضر. القيم الصالحة هي من 0 إلى 255. |
| blue | Int32 | المكوّن الأزرق. القيم الصالحة هي من 0 إلى 255. |

### قيمة الإرجاع

الـ Color الذي تنشئه هذه الطريقة.

### انظر أيضًا

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)


