---
title: "Graphics.CopyFromScreen"
second_title: "مرجع API لـ Aspose.Drawing لـ .NET"
description: "طريقة Graphics. تقوم بنقل كتلة بتية من بيانات اللون المقابلة لمستطيل من البكسلات من الشاشة إلى سطح الرسم الخاص بـ Graphics"
type: docs
weight: 240
url: /ar/net/aspose.drawing/graphics/copyfromscreen/
---
## CopyFromScreen(Point, Point, Size) {#copyfromscreen}

يؤدي نقل كتلة بت من بيانات اللون، المقابلة لمستطيل من البكسلات، من الشاشة إلى سطح رسم الـGraphics.

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| upperLeftSource | Point | النقطة في الزاوية العلوية اليسرى للمستطيل المصدر. |
| upperLeftDestination | Point | النقطة في الزاوية العلوية اليسرى للمستطيل الوجهة. |
| blockRegionSize | Size | حجم المنطقة التي سيتم نقلها. |

### انظر أيضًا

* struct [Point](../../point/)
* struct [Size](../../size/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(int, int, int, int, Size, CopyPixelOperation) {#copyfromscreen_2}

يؤدي نقل كتلة بت لبيانات اللون، المقابلة لمستطيل من البكسلات، من الشاشة إلى سطح رسم الـGraphics.

```csharp
public void CopyFromScreen(int sourceX, int sourceY, int destinationX, int destinationY, 
    Size blockRegionSize, CopyPixelOperation copyPixelOperation)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| sourceX | Int32 | الإحداثي X للنقطة في الزاوية العلوية اليسرى للمستطيل المصدر. |
| sourceY | Int32 | الإحداثي Y للنقطة في الزاوية العلوية اليسرى للمستطيل المصدر. |
| destinationX | Int32 | الإحداثي X للنقطة في الزاوية العلوية اليسرى للمستطيل الوجهة. |
| destinationY | Int32 | الإحداثي Y للنقطة في الزاوية العلوية اليسرى للمستطيل الوجهة. |
| blockRegionSize | Size | حجم المنطقة التي سيتم نقلها. |
| copyPixelOperation | CopyPixelOperation | واحد من القيم في [`CopyPixelOperation`](../../copypixeloperation/). |

### انظر أيضًا

* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(Point, Point, Size, CopyPixelOperation) {#copyfromscreen_1}

يؤدي نقل كتلة بت من بيانات اللون، المقابلة لمستطيل من البكسلات، من الشاشة إلى سطح رسم الـGraphics.

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize, 
    CopyPixelOperation copyPixelOperation)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| upperLeftSource | Point | النقطة في الزاوية العلوية اليسرى للمستطيل المصدر. |
| upperLeftDestination | Point | النقطة في الزاوية العلوية اليسرى للمستطيل الوجهة. |
| blockRegionSize | Size | حجم المنطقة التي سيتم نقلها.. |
| copyPixelOperation | CopyPixelOperation | واحد من القيم في [`CopyPixelOperation`](../../copypixeloperation/). |

### انظر أيضًا

* struct [Point](../../point/)
* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


