---
title: "Graphics.EnumerateMetafile"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Graphics-methode. Stuur de records in de opgegeven Metafile één voor één naar een callback‑methode voor weergave op een opgegeven punt met behulp van opgegeven afbeeldingsattributen."
type: docs
weight: 460
url: /nl/net/aspose.drawing/graphics/enumeratemetafile/
---
## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_11}

Verzendt de records in het opgegeven [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave op een opgegeven punt met behulp van opgegeven afbeeldingseigenschappen.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoint | PointF | [`PointF`](../../pointf/) structuur die de locatie van de linkerbovenhoek van de getekende metafile specificeert. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) die afbeeldingsattribuutinformatie specificeert voor de getekende afbeelding. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_10}

Verzendt de records in het opgegeven [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave op een opgegeven punt.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoint | PointF | [`PointF`](../../pointf/) structuur die de locatie van de linkerbovenhoek van de getekende metafile specificeert. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc) {#enumeratemetafile_15}

Verzendt de records in het opgegeven [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven parallellogram.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoints | PointF[] | Array van drie [`PointF`](../../pointf/) structuren die een parallellogram definiëren dat de grootte en locatie van de getekende metafile bepaalt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc) {#enumeratemetafile_3}

Verzendt de records in het opgegeven [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave op een opgegeven punt.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoint | Point | [`Point`](../../point/) structuur die de locatie van de linkerbovenhoek van de getekende metafile specificeert. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_4}

Verzendt de records in het opgegeven [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave op een opgegeven punt.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoint | Point | [`Point`](../../point/) structuur die de locatie van de linkerbovenhoek van de getekende metafile specificeert. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_5}

Verzendt de records in het opgegeven [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave op een opgegeven punt met behulp van opgegeven afbeeldingseigenschappen.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoint | Point | [`Point`](../../point/) structuur die de locatie van de linkerbovenhoek van de getekende metafile specificeert. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) die afbeeldingsattribuutinformatie specificeert voor de getekende afbeelding. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc) {#enumeratemetafile_33}

Verzendt de records van het opgegeven [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven rechthoek.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destRect | RectangleF | `[RectangleF]` structuur die de locatie en grootte van het getekende metafile specificeert. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_34}

Verzendt de records van het opgegeven [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven rechthoek.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destRect | RectangleF | `[RectangleF]` structuur die de locatie en grootte van het getekende metafile specificeert. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_35}

Verzendt de records van het opgegeven [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven rechthoek met behulp van opgegeven afbeeldingseigenschappen.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destRect | RectangleF | `[RectangleF]` structuur die de locatie en grootte van het getekende metafile specificeert. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) die afbeeldingsattribuutinformatie specificeert voor de getekende afbeelding. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc) {#enumeratemetafile_27}

Verzendt de records van het opgegeven [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven rechthoek.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, EnumerateMetafileProc callback)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destRect | Rectangle | `[Rectangle]` structuur die de locatie en grootte van het getekende metafile specificeert. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc) {#enumeratemetafile_9}

Verzendt de records in het opgegeven [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave op een opgegeven punt.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoint | PointF | [`PointF`](../../pointf/) structuur die de locatie van de linkerbovenhoek van de getekende metafile specificeert. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_16}

Verzendt de records in het opgegeven [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven parallellogram.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoints | PointF[] | Array van drie [`PointF`](../../pointf/) structuren die een parallellogram definiëren dat de grootte en locatie van de getekende metafile bepaalt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_22}

Verzendt de records in het opgegeven [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven parallellogram.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoints | Point[] | Array van drie [`Point`](../../point/) structuren die een parallellogram definiëren dat de grootte en locatie van het getekende metafile bepaalt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc) {#enumeratemetafile_21}

Verzendt de records in het opgegeven [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven parallellogram.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, EnumerateMetafileProc callback)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoints | Point[] | Array van drie [`Point`](../../point/) structuren die een parallellogram definiëren dat de grootte en locatie van het getekende metafile bepaalt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_20}

Verzendt de records in een geselecteerde rechthoek van een [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven parallellogram met behulp van opgegeven afbeeldingseigenschappen.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoints | Point[] | Array van drie [`Point`](../../point/) structuren die een parallellogram definiëren dat de grootte en locatie van het getekende metafile bepaalt. |
| srcRect | Rectangle | `[Rectangle]` structuur die het gedeelte van het metafile specificeert, relatief ten opzichte van de linkerbovenhoek, dat getekend moet worden. |
| unit | GraphicsUnit | Lid van de[`GraphicsUnit`](../../graphicsunit/) enumeratie die de meeteenheid specificeert die wordt gebruikt om het gedeelte van het metafile te bepalen dat de rechthoek gespecificeerd door de *srcRect*-parameter bevat. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) die afbeeldingsattribuutinformatie specificeert voor de getekende afbeelding. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_19}

Verzendt de records in een geselecteerde rechthoek van een [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven parallellogram.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoints | Point[] | Array van drie [`Point`](../../point/) structuren die een parallellogram definiëren dat de grootte en locatie van het getekende metafile bepaalt. |
| srcRect | Rectangle | `[Rectangle]` structuur die het gedeelte van het metafile specificeert, relatief ten opzichte van de linkerbovenhoek, dat getekend moet worden. |
| srcUnit | GraphicsUnit | Lid van de[`GraphicsUnit`](../../graphicsunit/) enumeratie die de meeteenheid specificeert die wordt gebruikt om het gedeelte van het metafile te bepalen dat de rechthoek gespecificeerd door de *srcRect*-parameter bevat. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_18}

Verzendt de records in een geselecteerde rechthoek van een [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven parallellogram.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoints | Point[] | Array van drie [`Point`](../../point/) structuren die een parallellogram definiëren dat de grootte en locatie van het getekende metafile bepaalt. |
| srcRect | Rectangle | `[Rectangle]` structuur die het gedeelte van het metafile specificeert, relatief ten opzichte van de linkerbovenhoek, dat getekend moet worden. |
| srcUnit | GraphicsUnit | Lid van de[`GraphicsUnit`](../../graphicsunit/) enumeratie die de meeteenheid specificeert die wordt gebruikt om het gedeelte van het metafile te bepalen dat de rechthoek gespecificeerd door de *srcRect*-parameter bevat. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_14}

Verzendt de records in een geselecteerde rechthoek van een [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven parallellogram met behulp van opgegeven afbeeldingseigenschappen.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoints | PointF[] | Array van drie [`PointF`](../../pointf/) structuren die een parallellogram definiëren dat de grootte en locatie van de getekende metafile bepaalt. |
| srcRect | RectangleF | `[RectangleF]` structuur die het gedeelte van het metafile specificeert, relatief ten opzichte van de linkerbovenhoek, dat getekend moet worden. |
| unit | GraphicsUnit | Lid van de[`GraphicsUnit`](../../graphicsunit/) enumeratie die de meeteenheid specificeert die wordt gebruikt om het gedeelte van het metafile te bepalen dat de rechthoek gespecificeerd door de *srcRect*-parameter bevat. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) die afbeeldingsattribuutinformatie specificeert voor de getekende afbeelding. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_13}

Verzendt de records in een geselecteerde rechthoek van een [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven parallellogram.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoints | PointF[] | Array van drie [`PointF`](../../pointf/) structuren die een parallellogram definiëren dat de grootte en locatie van de getekende metafile bepaalt. |
| srcRect | RectangleF | `[RectangleF]` structuur die het gedeelte van het metafile specificeert, relatief ten opzichte van de linkerbovenhoek, dat getekend moet worden. |
| srcUnit | GraphicsUnit | Lid van de[`GraphicsUnit`](../../graphicsunit/) enumeratie die de meeteenheid specificeert die wordt gebruikt om het gedeelte van het metafile te bepalen dat de rechthoek gespecificeerd door de *srcRect*-parameter bevat. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_12}

Verzendt de records in een geselecteerde rechthoek van een S[`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven parallellogram.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoints | PointF[] | Array van drie [`PointF`](../../pointf/) structuren die een parallellogram definiëren dat de grootte en locatie van de getekende metafile bepaalt. |
| srcRect | RectangleF | `[RectangleF]` structuur die het gedeelte van het metafile specificeert, relatief ten opzichte van de linkerbovenhoek, dat getekend moet worden. |
| srcUnit | GraphicsUnit | Lid van de[`GraphicsUnit`](../../graphicsunit/) enumeratie die de meeteenheid specificeert die wordt gebruikt om het gedeelte van het metafile te bepalen dat de rechthoek gespecificeerd door de *srcRect*-parameter bevat. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_26}

Verzendt de records van een geselecteerde rechthoek van een [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven rechthoek met behulp van opgegeven afbeeldingseigenschappen.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destRect | Rectangle | `[Rectangle]` structuur die de locatie en grootte van het getekende metafile specificeert. |
| srcRect | Rectangle | `[Rectangle]` structuur die het gedeelte van het metafile specificeert, relatief ten opzichte van de linkerbovenhoek, dat getekend moet worden. |
| unit | GraphicsUnit | Lid van de[`GraphicsUnit`](../../graphicsunit/) enumeratie die de meeteenheid specificeert die wordt gebruikt om het gedeelte van het metafile te bepalen dat de rechthoek gespecificeerd door de *srcRect*-parameter bevat. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) die afbeeldingsattribuutinformatie specificeert voor de getekende afbeelding. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_25}

Verzendt de records van een geselecteerde rechthoek van een [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven rechthoek.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destRect | Rectangle | `[Rectangle]` structuur die de locatie en grootte van het getekende metafile specificeert. |
| srcRect | Rectangle | `[Rectangle]` structuur die het gedeelte van het metafile specificeert, relatief ten opzichte van de linkerbovenhoek, dat getekend moet worden. |
| srcUnit | GraphicsUnit | Lid van de[`GraphicsUnit`](../../graphicsunit/) enumeratie die de meeteenheid specificeert die wordt gebruikt om het gedeelte van het metafile te bepalen dat de rechthoek gespecificeerd door de *srcRect*-parameter bevat. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_24}

Verzendt de records van een geselecteerde rechthoek van een [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven rechthoek.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destRect | Rectangle | `[Rectangle]` structuur die de locatie en grootte van het getekende metafile specificeert. |
| srcRect | Rectangle | `[Rectangle]` structuur die het gedeelte van het metafile specificeert, relatief ten opzichte van de linkerbovenhoek, dat getekend moet worden. |
| srcUnit | GraphicsUnit | Lid van de[`GraphicsUnit`](../../graphicsunit/) enumeratie die de meeteenheid specificeert die wordt gebruikt om het gedeelte van het metafile te bepalen dat de rechthoek gespecificeerd door de *srcRect*-parameter bevat. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_17}

Verzendt de records in het opgegeven [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven parallellogram met behulp van opgegeven afbeeldingseigenschappen.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoints | PointF[] | Array van drie [`PointF`](../../pointf/) structuren die een parallellogram definiëren dat de grootte en locatie van de getekende metafile bepaalt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) die afbeeldingsattribuutinformatie specificeert voor de getekende afbeelding. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_32}

Verzendt de records van een geselecteerde rechthoek van een [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven rechthoek met behulp van opgegeven afbeeldingseigenschappen.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destRect | RectangleF | `[RectangleF]` structuur die de locatie en grootte van het getekende metafile specificeert. |
| srcRect | RectangleF | `[RectangleF]` structuur die het gedeelte van het metafile specificeert, relatief ten opzichte van de linkerbovenhoek, dat getekend moet worden. |
| unit | GraphicsUnit | Lid van de[`GraphicsUnit`](../../graphicsunit/) enumeratie die de meeteenheid specificeert die wordt gebruikt om het gedeelte van het metafile te bepalen dat de rechthoek gespecificeerd door de *srcRect*-parameter bevat. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) die afbeeldingsattribuutinformatie specificeert voor de getekende afbeelding. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_30}

Verzendt de records van een geselecteerde rechthoek van een [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven rechthoek.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destRect | RectangleF | `[RectangleF]` structuur die de locatie en grootte van het getekende metafile specificeert. |
| srcRect | RectangleF | `[RectangleF]` structuur die het gedeelte van het metafile specificeert, relatief ten opzichte van de linkerbovenhoek, dat getekend moet worden. |
| srcUnit | GraphicsUnit | Lid van de[`GraphicsUnit`](../../graphicsunit/) enumeratie die de meeteenheid specificeert die wordt gebruikt om het gedeelte van het metafile te bepalen dat de rechthoek gespecificeerd door de *srcRect*-parameter bevat. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_2}

Verzendt de records in een geselecteerde rechthoek van een [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave op een opgegeven punt met behulp van opgegeven afbeeldingseigenschappen.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoint | Point | [`Point`](../../point/) structuur die de locatie van de linkerbovenhoek van de getekende metafile specificeert. |
| srcRect | Rectangle | `[Rectangle]` structuur die het gedeelte van het metafile specificeert, relatief ten opzichte van de linkerbovenhoek, dat getekend moet worden. |
| unit | GraphicsUnit | Lid van de[`GraphicsUnit`](../../graphicsunit/) enumeratie die de meeteenheid specificeert die wordt gebruikt om het gedeelte van het metafile te bepalen dat de rechthoek gespecificeerd door de *srcRect*-parameter bevat. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) die afbeeldingsattribuutinformatie specificeert voor de getekende afbeelding. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_1}

Verzendt de records in een geselecteerde rechthoek van een [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave op een opgegeven punt.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoint | Point | [`Point`](../../point/) structuur die de locatie van de linkerbovenhoek van de getekende metafile specificeert. |
| srcRect | Rectangle | `[Rectangle]` structuur die het gedeelte van het metafile specificeert, relatief ten opzichte van de linkerbovenhoek, dat getekend moet worden. |
| srcUnit | GraphicsUnit | Lid van de[`GraphicsUnit`](../../graphicsunit/) enumeratie die de meeteenheid specificeert die wordt gebruikt om het gedeelte van het metafile te bepalen dat de rechthoek gespecificeerd door de *srcRect*-parameter bevat. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile}

Verzendt de records in een geselecteerde rechthoek van een [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave op een opgegeven punt.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoint | Point | [`Point`](../../point/) structuur die de locatie van de linkerbovenhoek van de getekende metafile specificeert. |
| srcRect | Rectangle | `[Rectangle]` structuur die het gedeelte van het metafile specificeert, relatief ten opzichte van de linkerbovenhoek, dat getekend moet worden. |
| srcUnit | GraphicsUnit | Lid van de[`GraphicsUnit`](../../graphicsunit/) enumeratie die de meeteenheid specificeert die wordt gebruikt om het gedeelte van het metafile te bepalen dat de rechthoek gespecificeerd door de *srcRect*-parameter bevat. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_28}

Verzendt de records van het opgegeven [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven rechthoek.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destRect | Rectangle | `[RectangleF]` structuur die de locatie en grootte van het getekende metafile specificeert. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_8}

Verzendt de records in een geselecteerde rechthoek van een [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave op een opgegeven punt met behulp van opgegeven afbeeldingseigenschappen.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoint | PointF | [`PointF`](../../pointf/) structuur die de locatie van de linkerbovenhoek van de getekende metafile specificeert. |
| srcRect | RectangleF | `[RectangleF]` structuur die het gedeelte van het metafile specificeert, relatief ten opzichte van de linkerbovenhoek, dat getekend moet worden. |
| unit | GraphicsUnit | Lid van de[`GraphicsUnit`](../../graphicsunit/) enumeratie die de meeteenheid specificeert die wordt gebruikt om het gedeelte van het metafile te bepalen dat de rechthoek gespecificeerd door de *srcRect*-parameter bevat. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) die afbeeldingsattribuutinformatie specificeert voor de getekende afbeelding. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_7}

Verzendt de records in een geselecteerde rechthoek van een [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave op een opgegeven punt.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoint | PointF | [`PointF`](../../pointf/) structuur die de locatie van de linkerbovenhoek van de getekende metafile specificeert. |
| srcRect | RectangleF | `[RectangleF]` structuur die het gedeelte van het metafile specificeert, relatief ten opzichte van de linkerbovenhoek, dat getekend moet worden. |
| srcUnit | GraphicsUnit | Lid van de[`GraphicsUnit`](../../graphicsunit/) enumeratie die de meeteenheid specificeert die wordt gebruikt om het gedeelte van het metafile te bepalen dat de rechthoek gespecificeerd door de *srcRect*-parameter bevat. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_6}

Verzendt de records in een geselecteerde rechthoek van een [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave op een opgegeven punt.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoint | PointF | [`PointF`](../../pointf/) structuur die de locatie van de linkerbovenhoek van de getekende metafile specificeert. |
| srcRect | RectangleF | System.Drawing.RectangleF structuur die het gedeelte van het metafile specificeert, relatief ten opzichte van de linkerbovenhoek, dat getekend moet worden. |
| srcUnit | GraphicsUnit | Lid van de[`GraphicsUnit`](../../graphicsunit/) enumeratie die de meeteenheid specificeert die wordt gebruikt om het gedeelte van het metafile te bepalen dat de rechthoek gespecificeerd door de *srcRect*-parameter bevat. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_23}

Verzendt de records in het opgegeven [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven parallellogram met behulp van opgegeven afbeeldingseigenschappen.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destPoints | Point[] | Array van drie [`Point`](../../point/) structuren die een parallellogram definiëren dat de grootte en locatie van het getekende metafile bepaalt. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) die afbeeldingsattribuutinformatie specificeert voor de getekende afbeelding. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_31}

Verzendt de records van een geselecteerde rechthoek van een [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven rechthoek.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destRect | RectangleF | `[RectangleF]` structuur die de locatie en grootte van het getekende metafile specificeert. |
| srcRect | RectangleF | `[RectangleF]` structuur die het gedeelte van het metafile specificeert, relatief ten opzichte van de linkerbovenhoek, dat getekend moet worden. |
| srcUnit | GraphicsUnit | Lid van de [`GraphicsUnit`](../../graphicsunit/) enumeratie die de meeteenheid specificeert die wordt gebruikt om het gedeelte van het metafile te bepalen dat de rechthoek gespecificeerd door de *srcRect*-parameter bevat. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_29}

Verzendt de records van het opgegeven [`Metafile`](../../../aspose.drawing.imaging/metafile/), één voor één, naar een callback‑methode voor weergave in een opgegeven rechthoek met behulp van opgegeven afbeeldingseigenschappen.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) om te enumereren. |
| destRect | Rectangle | `[Rectangle]` structuur die de locatie en grootte van het getekende metafile specificeert. |
| callback | EnumerateMetafileProc | [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) delegate die de methode specificeert waarnaar de metafile‑records worden gestuurd. |
| callbackData | IntPtr | Interne pointer die vereist is, maar wordt genegeerd. U kunt Zero doorgeven voor deze parameter. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) die afbeeldingsattribuutinformatie specificeert voor de getekende afbeelding. |

### Zie ook

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


