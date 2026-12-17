---
title: "GraphicsPath.Warp"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Méthode GraphicsPath. Applique une transformation de déformation définie par un rectangle et un parallélogramme à ce GraphicsPath."
type: docs
weight: 350
url: /fr/net/aspose.drawing.drawing2d/graphicspath/warp/
---
## Warp(PointF[], RectangleF) {#warp}

Applique une transformation de déformation, définie par un rectangle et un parallélogramme, à ce [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| destPoints | PointF[] | Un tableau de structures PointF qui définit un parallélogramme vers lequel le rectangle défini par *srcRect* est transformé. Le tableau peut contenir trois ou quatre éléments. Si le tableau contient trois éléments, le coin inférieur droit du parallélogramme est implicite à partir des trois premiers points. |
| srcRect | RectangleF | Un RectangleF qui représente le rectangle qui est transformé en parallélogramme défini par *destPoints*. |

### Voir aussi

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix) {#warp_1}

Applique une transformation de déformation, définie par un rectangle et un parallélogramme, à ce [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| destPoints | PointF[] | Un tableau de structures PointF qui définit un parallélogramme vers lequel le rectangle défini par *srcRect* est transformé. Le tableau peut contenir trois ou quatre éléments. Si le tableau contient trois éléments, le coin inférieur droit du parallélogramme est implicite à partir des trois premiers points. |
| srcRect | RectangleF | Un RectangleF qui représente le rectangle qui est transformé en parallélogramme défini par *destPoints*. |
| matrix | Matrix | Un [`Matrix`](../../matrix/) qui spécifie une transformation géométrique à appliquer au chemin. |

### Voir aussi

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode) {#warp_2}

Applique une transformation de déformation, définie par un rectangle et un parallélogramme, à ce [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| destPoints | PointF[] | Un tableau de structures PointF qui définit un parallélogramme vers lequel le rectangle défini par *srcRect* est transformé. Le tableau peut contenir trois ou quatre éléments. Si le tableau contient trois éléments, le coin inférieur droit du parallélogramme est implicite à partir des trois premiers points. |
| srcRect | RectangleF | Un RectangleF qui représente le rectangle qui est transformé en parallélogramme défini par *destPoints*. |
| matrix | Matrix | Un [`Matrix`](../../matrix/) qui spécifie une transformation géométrique à appliquer au chemin. |
| warpMode | WarpMode | Une énumération [`WarpMode`](../../warpmode/) qui spécifie si cette opération de déformation utilise le mode perspective ou bilinéaire. |

### Voir aussi

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Warp(PointF[], RectangleF, Matrix, WarpMode, float) {#warp_3}

Applique une transformation de déformation, définie par un rectangle et un parallélogramme, à ce [`GraphicsPath`](../).

```csharp
public void Warp(PointF[] destPoints, RectangleF srcRect, Matrix matrix, WarpMode warpMode, 
    float flatness)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| destPoints | PointF[] | Un tableau de structures PointF qui définit un parallélogramme vers lequel le rectangle défini par *srcRect* est transformé. Le tableau peut contenir trois ou quatre éléments. Si le tableau contient trois éléments, le coin inférieur droit du parallélogramme est implicite à partir des trois premiers points. |
| srcRect | RectangleF | Un RectangleF qui représente le rectangle qui est transformé en parallélogramme défini par *destPoints*. |
| matrix | Matrix | Un [`Matrix`](../../matrix/) qui spécifie une transformation géométrique à appliquer au chemin. |
| warpMode | WarpMode | Une énumération [`WarpMode`](../../warpmode/) qui spécifie si cette opération de déformation utilise le mode perspective ou bilinéaire. |
| flatness | Single | Une valeur comprise entre 0 et 1 qui spécifie le degré d'aplatissement du chemin résultant. Pour plus d'informations, consultez les méthodes Flatten. |

### Voir aussi

* struct [PointF](../../../aspose.drawing/pointf/)
* struct [RectangleF](../../../aspose.drawing/rectanglef/)
* class [Matrix](../../matrix/)
* enum [WarpMode](../../warpmode/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


