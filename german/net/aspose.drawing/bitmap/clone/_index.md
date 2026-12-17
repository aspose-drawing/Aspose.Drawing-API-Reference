---
title: "Bitmap.Clone"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Bitmap‑Methode. Erstellt eine Kopie des Abschnitts dieses Bitmaps, der durch die Rectangle‑Struktur definiert ist, und mit einer angegebenen PixelFormat‑Aufzählung."
type: docs
weight: 100
url: /de/net/aspose.drawing/bitmap/clone/
---
## Clone(Rectangle, PixelFormat) {#clone}

Erstellt eine Kopie des Abschnitts dieses Bitmaps, definiert durch die Rectangle-Struktur und mit einer angegebenen PixelFormat-Aufzählung.

```csharp
public Bitmap Clone(Rectangle rect, PixelFormat format)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| rect | Rectangle | Definiert den zu kopierenden Teil dieses Bitmaps. Koordinaten sind relativ zu diesem Bitmap. |
| Format | PixelFormat | Gibt die PixelFormat‑Aufzählung für das Ziel‑Bitmap an. |

### Rückgabewert

Das neue Bitmap, das diese Methode erstellt.

### Siehe auch

* struct [Rectangle](../../rectangle/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Clone(RectangleF, PixelFormat) {#clone_1}

Erstellt eine Kopie des Abschnitts dieses Bitmaps, definiert mit einer angegebenen PixelFormat-Aufzählung.

```csharp
public Bitmap Clone(RectangleF rect, PixelFormat format)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| rect | RectangleF | Definiert den Teil dieses Bitmaps, der kopiert werden soll. |
| Format | PixelFormat | Gibt die PixelFormat‑Aufzählung für das Ziel‑Bitmap an. |

### Rückgabewert

Das Bitmap, das diese Methode erstellt.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| OutOfMemoryException | *rect* liegt außerhalb der Quell-Bitmap-Grenzen. |
| ArgumentException | Die Höhe oder Breite von *rect* ist 0. |

### Siehe auch

* struct [RectangleF](../../rectanglef/)
* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


