---
title: "Graphics.TransformPoints"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "طريقة Graphics. تحول مصفوفة من النقاط من مساحة إحداثيات إلى أخرى باستخدام التحويلات الحالية للعالم والصفحة لهذا Graphics"
type: docs
weight: 720
url: /ar/net/system.drawing/graphics/transformpoints/
---
## TransformPoints(CoordinateSpace, CoordinateSpace, PointF[]) {#transformpoints}

يحوّل مصفوفة من النقاط من مساحة إحداثيات إلى أخرى باستخدام التحويلات العالمية والصفحية الحالية لهذا Graphics.

```csharp
public void TransformPoints(CoordinateSpace destSpace, CoordinateSpace srcSpace, PointF[] pts)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| destSpace | CoordinateSpace | عضو من تعداد [`CoordinateSpace`](../../../system.drawing.drawing2d/coordinatespace/) الذي يحدد مساحة الإحداثيات الوجهة. |
| srcSpace | CoordinateSpace | عضو من تعداد [`CoordinateSpace`](../../../system.drawing.drawing2d/coordinatespace/) الذي يحدد مساحة الإحداثيات المصدر. |
| pts | PointF[] | مصفوفة من هياكل PointF التي تمثل النقاط المراد تحويلها. |

### انظر أيضًا

* enum [CoordinateSpace](../../../system.drawing.drawing2d/coordinatespace/)
* struct [PointF](../../pointf/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## TransformPoints(CoordinateSpace, CoordinateSpace, Point[]) {#transformpoints_1}

يحوّل مصفوفة من النقاط من مساحة إحداثيات إلى أخرى باستخدام التحويلات العالمية والصفحية الحالية لهذا Graphics.

```csharp
public void TransformPoints(CoordinateSpace destSpace, CoordinateSpace srcSpace, Point[] pts)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| destSpace | CoordinateSpace | عضو من تعداد [`CoordinateSpace`](../../../system.drawing.drawing2d/coordinatespace/) الذي يحدد مساحة الإحداثيات الوجهة. |
| srcSpace | CoordinateSpace | عضو من تعداد [`CoordinateSpace`](../../../system.drawing.drawing2d/coordinatespace/) الذي يحدد مساحة الإحداثيات المصدر. |
| pts | Point[] | مصفوفة من هياكل Point التي تمثل النقاط المراد تحويلها. |

### انظر أيضًا

* enum [CoordinateSpace](../../../system.drawing.drawing2d/coordinatespace/)
* struct [Point](../../point/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)


