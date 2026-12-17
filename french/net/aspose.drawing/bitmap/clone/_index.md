---
title: "Bitmap.Clone"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Méthode Bitmap. Crée une copie de la partie de ce Bitmap définie par la structure Rectangle et avec une énumération PixelFormat spécifiée"
type: docs
weight: 100
url: /fr/net/aspose.drawing/bitmap/clone/
---
## Clone(Rectangle, PixelFormat) {#clone}

Crée une copie de la section de ce Bitmap définie par la structure Rectangle et avec une énumération PixelFormat spécifiée.

```csharp
public Bitmap Clone(Rectangle rect, PixelFormat format)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| rect | Rectangle | Définit la portion de ce Bitmap à copier. Les coordonnées sont relatives à ce Bitmap. |
| format | PixelFormat | Spécifie l'énumération PixelFormat pour le Bitmap de destination. |

### Valeur de retour

Le nouveau Bitmap que cette méthode crée.

### Voir aussi

* struct [Rectangle](../../rectangle/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Clone(RectangleF, PixelFormat) {#clone_1}

Crée une copie de la section de ce Bitmap définie avec une énumération PixelFormat spécifiée.

```csharp
public Bitmap Clone(RectangleF rect, PixelFormat format)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| rect | RectangleF | Définit la portion de ce Bitmap à copier. |
| format | PixelFormat | Spécifie l'énumération PixelFormat pour le Bitmap de destination. |

### Valeur de retour

Le Bitmap que cette méthode crée.

### Exceptions

| exception | condition |
| --- | --- |
| OutOfMemoryException | *rect* est en dehors des limites du bitmap source. |
| ArgumentException | La hauteur ou la largeur de *rect* est 0. |

### Voir aussi

* struct [RectangleF](../../rectanglef/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


