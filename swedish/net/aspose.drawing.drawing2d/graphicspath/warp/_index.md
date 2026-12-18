---
title: "GraphicsPath.Warp"
second_title: "Aspose.Drawing för .NET API-referens"
description: "GraphicsPath‑metod. Tillämpar en warp‑transformering definierad av en rektangel och ett parallellogram på denna GraphicsPath."
type: docs
weight: 350
url: /sv/net/aspose.drawing.drawing2d/graphicspath/warp/
---
## Warp(PointF[], RectangleF) {#warp}

Tillämpar en warp‑transformering, definierad av en rektangel och ett parallellogram, på denna [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| destPoints | PointF[] | En array av PointF‑strukturer som definierar ett parallellogram som den rektangel som definieras av *srcRect* transformeras till. Arrayen kan innehålla antingen tre eller fyra element. Om arrayen innehåller tre element, underförstås det nedre högra hörnet av parallellogrammet av de första tre punkterna. |
| srcRect | RectangleF | En RectangleF som representerar rektangeln som transformeras till parallellogrammet som definieras av *destPoints*. |

### Se även

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix) {#warp_1}

Tillämpar en warp‑transformering, definierad av en rektangel och ett parallellogram, på denna [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| destPoints | PointF[] | En array av PointF‑strukturer som definierar ett parallellogram som den rektangel som definieras av *srcRect* transformeras till. Arrayen kan innehålla antingen tre eller fyra element. Om arrayen innehåller tre element, underförstås det nedre högra hörnet av parallellogrammet av de första tre punkterna. |
| srcRect | RectangleF | En RectangleF som representerar rektangeln som transformeras till parallellogrammet som definieras av *destPoints*. |
| matrix | Matrix | En [`Matrix`](../../matrix/) som specificerar en geometrisk transformation att tillämpa på sökvägen. |

### Se även

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode) {#warp_2}

Tillämpar en warp‑transformering, definierad av en rektangel och ett parallellogram, på denna [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| destPoints | PointF[] | En array av PointF‑strukturer som definierar ett parallellogram till vilket rektangeln som definieras av *srcRect* transformeras. Arrayen kan innehålla antingen tre eller fyra element. Om arrayen innehåller tre element antas det nedre högra hörnet av parallellogrammet av de första tre punkterna. |
| srcRect | RectangleF | En RectangleF som representerar rektangeln som transformeras till parallellogrammet som definieras av *destPoints*. |
| matrix | Matrix | En [`Matrix`](../../matrix/) som specificerar en geometrisk transformation att tillämpa på sökvägen. |
| warpMode | WarpMode | En [`WarpMode`](../../warpmode/)‑enumeration som specificerar om denna warp‑operation använder perspektiv‑ eller bilineärt läge. |

### Se även

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode, float) {#warp_3}

Tillämpar en warp‑transformering, definierad av en rektangel och ett parallellogram, på denna [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode, 
    float flatness)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| destPoints | PointF[] | En array av PointF‑strukturer som definierar ett parallellogram som den rektangel som definieras av *srcRect* transformeras till. Arrayen kan innehålla antingen tre eller fyra element. Om arrayen innehåller tre element, underförstås det nedre högra hörnet av parallellogrammet av de första tre punkterna. |
| srcRect | RectangleF | En RectangleF som representerar rektangeln som transformeras till parallellogrammet som definieras av *destPoints*. |
| matrix | Matrix | En [`Matrix`](../../matrix/) som specificerar en geometrisk transformation att tillämpa på sökvägen. |
| warpMode | WarpMode | En [`WarpMode`](../../warpmode/)‑enumeration som specificerar om denna warp‑operation använder perspektiv‑ eller bilineärt läge. |
| flatness | Single | Ett värde från 0 till 1 som anger hur platt den resulterande banan är. För mer information, se metoderna Flatten. |

### Se även

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


