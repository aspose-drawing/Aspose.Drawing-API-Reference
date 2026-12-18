---
title: "Bitmap.Clone"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Bitmap‑methode. Maakt een kopie van het gedeelte van deze Bitmap dat wordt gedefinieerd door de Rectangle‑structuur en met een opgegeven PixelFormat‑enumeratie."
type: docs
weight: 100
url: /nl/net/aspose.drawing/bitmap/clone/
---
## Clone(Rectangle, PixelFormat) {#clone}

Maakt een kopie van het gedeelte van deze Bitmap gedefinieerd door de Rectangle-structuur en met een opgegeven PixelFormat-enumeratie.

```csharp
public Bitmap Clone(Rectangle rect, PixelFormat format)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| rect | Rectangle | Definieert het gedeelte van deze Bitmap dat gekopieerd moet worden. Coördinaten zijn relatief ten opzichte van deze Bitmap. |
| format | PixelFormat | Specificeert de PixelFormat‑enumeratie voor de bestemmings‑Bitmap. |

### Retourwaarde

De nieuwe Bitmap die deze methode maakt.

### Zie ook

* struct [Rectangle](../../rectangle/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Clone(RectangleF, PixelFormat) {#clone_1}

Maakt een kopie van het gedeelte van deze Bitmap gedefinieerd met een opgegeven PixelFormat-enumeratie.

```csharp
public Bitmap Clone(RectangleF rect, PixelFormat format)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| rect | RectangleF | Definieert het gedeelte van deze Bitmap dat gekopieerd moet worden. |
| format | PixelFormat | Specificeert de PixelFormat‑enumeratie voor de bestemmings‑Bitmap. |

### Retourwaarde

De Bitmap die deze methode maakt.

### Uitzonderingen

| exceptie | conditie |
| --- | --- |
| OutOfMemoryException | *rect* bevindt zich buiten de grenzen van de bronbitmap. |
| ArgumentException | De hoogte of breedte van *rect* is 0. |

### Zie ook

* struct [RectangleF](../../rectanglef/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


