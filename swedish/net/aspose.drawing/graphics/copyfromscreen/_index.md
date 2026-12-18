---
title: "Graphics.CopyFromScreen"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Graphics-metod. Utför en bitblocköverföring av färgdata som motsvarar en rektangel med pixlar från skärmen till ritytan för Graphics."
type: docs
weight: 240
url: /sv/net/aspose.drawing/graphics/copyfromscreen/
---
## CopyFromScreen(Point, Point, Size) {#copyfromscreen}

Utför en bitblocköverföring av färgdata, motsvarande en rektangel av pixlar, från skärmen till ritytan för Graphics.

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| upperLeftSource | Point | Punkten i det övre vänstra hörnet av källrektangeln. |
| upperLeftDestination | Point | Punkten i det övre vänstra hörnet av destinationsrektangeln. |
| blockRegionSize | Size | Storleken på området som ska överföras. |

### Se även

* struct [Point](../../point/)
* struct [Size](../../size/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(int, int, int, int, Size, CopyPixelOperation) {#copyfromscreen_2}

Utför en bitblocköverföring av färgdata, motsvarande en rektangel av pixlar, från skärmen till ritytan för Graphics.

```csharp
public void CopyFromScreen(int sourceX, int sourceY, int destinationX, int destinationY, 
    Size blockRegionSize, CopyPixelOperation copyPixelOperation)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sourceX | Int32 | X-koordinaten för punkten i det övre vänstra hörnet av källrektangeln. |
| sourceY | Int32 | Y-koordinaten för punkten i det övre vänstra hörnet av källrektangeln. |
| destinationX | Int32 | X-koordinaten för punkten i det övre vänstra hörnet av destinationsrektangeln. |
| destinationY | Int32 | Y-koordinaten för punkten i det övre vänstra hörnet av destinationsrektangeln. |
| blockRegionSize | Size | Storleken på området som ska överföras. |
| copyPixelOperation | CopyPixelOperation | En av [`CopyPixelOperation`](../../copypixeloperation/) värdena. |

### Se även

* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(Point, Point, Size, CopyPixelOperation) {#copyfromscreen_1}

Utför en bitblocköverföring av färgdata, motsvarande en rektangel av pixlar, från skärmen till ritytan för Graphics.

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize, 
    CopyPixelOperation copyPixelOperation)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| upperLeftSource | Point | Punkten i det övre vänstra hörnet av källrektangeln. |
| upperLeftDestination | Point | Punkten i det övre vänstra hörnet av destinationsrektangeln. |
| blockRegionSize | Size | Storleken på området som ska överföras.. |
| copyPixelOperation | CopyPixelOperation | En av [`CopyPixelOperation`](../../copypixeloperation/) värdena. |

### Se även

* struct [Point](../../point/)
* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


