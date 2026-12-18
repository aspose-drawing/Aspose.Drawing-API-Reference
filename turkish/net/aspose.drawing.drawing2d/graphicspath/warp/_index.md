---
title: "GraphicsPath.Warp"
second_title: "Aspose.Drawing .NET API Referansı"
description: "GraphicsPath yöntemi. Bir dikdörtgen ve paralelkenar tarafından tanımlanan bir bükülme dönüşümünü bu GraphicsPath'e uygular"
type: docs
weight: 350
url: /tr/net/aspose.drawing.drawing2d/graphicspath/warp/
---
## Warp(PointF[], RectangleF) {#warp}

Bir dikdörtgen ve paralelkenar tarafından tanımlanan bir bükülme dönüşümünü bu [`GraphicsPath`](../) öğesine uygular.

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| destPoints | PointF[] | srcRect tarafından tanımlanan dikdörtgenin dönüştürüleceği bir paralelkenarı tanımlayan PointF yapıların bir dizisi. Dizi üç ya da dört öğe içerebilir. Dizi üç öğe içeriyorsa, paralelkenarın sağ‑alt köşesi ilk üç nokta ile ima edilir. |
| srcRect | RectangleF | destPoints tarafından tanımlanan paralelkenara dönüştürülen dikdörtgeni temsil eden bir RectangleF. |

### Ayrıca Bakınız

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix) {#warp_1}

Bir dikdörtgen ve paralelkenar tarafından tanımlanan bir bükülme dönüşümünü bu [`GraphicsPath`](../) öğesine uygular.

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| destPoints | PointF[] | srcRect tarafından tanımlanan dikdörtgenin dönüştürüleceği bir paralelkenarı tanımlayan PointF yapıların bir dizisi. Dizi üç ya da dört öğe içerebilir. Dizi üç öğe içeriyorsa, paralelkenarın sağ‑alt köşesi ilk üç nokta ile ima edilir. |
| srcRect | RectangleF | destPoints tarafından tanımlanan paralelkenara dönüştürülen dikdörtgeni temsil eden bir RectangleF. |
| matrix | Matrix | Yola uygulanacak geometrik bir dönüşümü belirten bir [`Matrix`](../../matrix/). |

### Ayrıca Bakınız

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode) {#warp_2}

Bir dikdörtgen ve paralelkenar tarafından tanımlanan bir bükülme dönüşümünü bu [`GraphicsPath`](../) öğesine uygular.

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| destPoints | PointF[] | srcRect tarafından tanımlanan dikdörtgenin dönüştürüleceği bir paralelkenarı tanımlayan PointF yapıların bir dizisi. Dizi üç ya da dört öğe içerebilir. Dizi üç öğe içeriyorsa, paralelkenarın sağ‑alt köşesi ilk üç nokta ile ima edilir. |
| srcRect | RectangleF | destPoints tarafından tanımlanan paralelkenara dönüştürülen dikdörtgeni temsil eden bir RectangleF. |
| matrix | Matrix | Yola uygulanacak geometrik bir dönüşümü belirten bir [`Matrix`](../../matrix/). |
| warpMode | WarpMode | Bu bükülme işleminin perspektif mi yoksa bilinear mod mu kullandığını belirten bir [`WarpMode`](../../warpmode/) enumarasyonu. |

### Ayrıca Bakınız

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode, float) {#warp_3}

Bir dikdörtgen ve paralelkenar tarafından tanımlanan bir bükülme dönüşümünü bu [`GraphicsPath`](../) öğesine uygular.

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode, 
    float flatness)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| destPoints | PointF[] | srcRect tarafından tanımlanan dikdörtgenin dönüştürüleceği bir paralelkenarı tanımlayan PointF yapıların bir dizisi. Dizi üç ya da dört öğe içerebilir. Dizi üç öğe içeriyorsa, paralelkenarın sağ‑alt köşesi ilk üç nokta ile ima edilir. |
| srcRect | RectangleF | destPoints tarafından tanımlanan paralelkenara dönüştürülen dikdörtgeni temsil eden bir RectangleF. |
| matrix | Matrix | Yola uygulanacak geometrik bir dönüşümü belirten bir [`Matrix`](../../matrix/). |
| warpMode | WarpMode | Bu bükülme işleminin perspektif mi yoksa bilinear mod mu kullandığını belirten bir [`WarpMode`](../../warpmode/) enumarasyonu. |
| düzlük | Single | 0 ile 1 arasında bir değer olup, ortaya çıkan yolun ne kadar düz olduğunu belirtir. Daha fazla bilgi için Flatten yöntemlerine bakın. |

### Ayrıca Bakınız

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


