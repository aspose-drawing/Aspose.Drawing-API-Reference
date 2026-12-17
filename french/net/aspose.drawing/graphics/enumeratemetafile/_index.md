---
title: "Graphics.EnumerateMetafile"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Méthode Graphics. Envoie les enregistrements du Metafile spécifié un par un à une méthode de rappel pour affichage à un point spécifié en utilisant les attributs d'image spécifiés."
type: docs
weight: 460
url: /fr/net/aspose.drawing/graphics/enumeratemetafile/
---
## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_11}

Envoie les enregistrements du [`Metafile`](../../../aspose.drawing.imaging/metafile/), un par un, à une méthode de rappel pour affichage à un point spécifié en utilisant les attributs d'image spécifiés.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoint | PointF | Structure [`PointF`](../../pointf/) qui spécifie l'emplacement du coin supérieur gauche du metafile dessiné. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) qui spécifie les informations d'attributs d'image pour l'image dessinée. |

### Voir aussi

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_10}

Envoie les enregistrements du [`Metafile`](../../../aspose.drawing.imaging/metafile/), un par un, à une méthode de rappel pour affichage à un point spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoint | PointF | Structure [`PointF`](../../pointf/) qui spécifie l'emplacement du coin supérieur gauche du metafile dessiné. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |

### Voir aussi

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc) {#enumeratemetafile_15}

Envoie les enregistrements du [`Metafile`](../../../aspose.drawing.imaging/metafile/), un par un, à une méthode de rappel pour affichage dans un parallélogramme spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoints | PointF[] | Tableau de trois structures [`PointF`](../../pointf/) qui définissent un parallélogramme déterminant la taille et l'emplacement du metafile dessiné. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |

### Voir aussi

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc) {#enumeratemetafile_3}

Envoie les enregistrements du [`Metafile`](../../../aspose.drawing.imaging/metafile/), un par un, à une méthode de rappel pour affichage à un point spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoint | Point | Structure [`Point`](../../point/) qui spécifie l'emplacement du coin supérieur gauche du metafile dessiné. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |

### Voir aussi

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_4}

Envoie les enregistrements du [`Metafile`](../../../aspose.drawing.imaging/metafile/), un par un, à une méthode de rappel pour affichage à un point spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoint | Point | Structure [`Point`](../../point/) qui spécifie l'emplacement du coin supérieur gauche du metafile dessiné. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |

### Voir aussi

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_5}

Envoie les enregistrements du [`Metafile`](../../../aspose.drawing.imaging/metafile/), un par un, à une méthode de rappel pour affichage à un point spécifié en utilisant les attributs d'image spécifiés.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, EnumerateMetafileProc callback, 
    IntPtr callbackData, ImageAttributes imageAttr)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoint | Point | Structure [`Point`](../../point/) qui spécifie l'emplacement du coin supérieur gauche du metafile dessiné. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) qui spécifie les informations d'attributs d'image pour l'image dessinée. |

### Voir aussi

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc) {#enumeratemetafile_33}

Envoie les enregistrements du [`Metafile`](../../../aspose.drawing.imaging/metafile/), un par un, à une méthode de rappel pour affichage dans un rectangle spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destRect | RectangleF | Structure [`RectangleF`](../../rectanglef/) qui spécifie l'emplacement et la taille du metafile dessiné. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |

### Voir aussi

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_34}

Envoie les enregistrements du [`Metafile`](../../../aspose.drawing.imaging/metafile/), un par un, à une méthode de rappel pour affichage dans un rectangle spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destRect | RectangleF | Structure [`RectangleF`](../../rectanglef/) qui spécifie l'emplacement et la taille du metafile dessiné. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |

### Voir aussi

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_35}

Envoie les enregistrements du [`Metafile`](../../../aspose.drawing.imaging/metafile/), un par un, à une méthode de rappel pour affichage dans un rectangle spécifié en utilisant les attributs d'image spécifiés.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destRect | RectangleF | Structure [`RectangleF`](../../rectanglef/) qui spécifie l'emplacement et la taille du metafile dessiné. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) qui spécifie les informations d'attributs d'image pour l'image dessinée. |

### Voir aussi

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc) {#enumeratemetafile_27}

Envoie les enregistrements du [`Metafile`](../../../aspose.drawing.imaging/metafile/), un par un, à une méthode de rappel pour affichage dans un rectangle spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, EnumerateMetafileProc callback)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destRect | Rectangle | Structure [`Rectangle`](../../rectangle/) qui spécifie l'emplacement et la taille du metafile dessiné. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |

### Voir aussi

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, EnumerateMetafileProc) {#enumeratemetafile_9}

Envoie les enregistrements du [`Metafile`](../../../aspose.drawing.imaging/metafile/), un par un, à une méthode de rappel pour affichage à un point spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, EnumerateMetafileProc callback)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoint | PointF | Structure [`PointF`](../../pointf/) qui spécifie l'emplacement du coin supérieur gauche du metafile dessiné. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |

### Voir aussi

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_16}

Envoie les enregistrements du [`Metafile`](../../../aspose.drawing.imaging/metafile/), un par un, à une méthode de rappel pour affichage dans un parallélogramme spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoints | PointF[] | Tableau de trois structures [`PointF`](../../pointf/) qui définissent un parallélogramme déterminant la taille et l'emplacement du metafile dessiné. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |

### Voir aussi

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc, IntPtr) {#enumeratemetafile_22}

Envoie les enregistrements du [`Metafile`](../../../aspose.drawing.imaging/metafile/), un par un, à une méthode de rappel pour affichage dans un parallélogramme spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoints | Point[] | Tableau de trois structures [`Point`](../../point/) qui définissent un parallélogramme déterminant la taille et l'emplacement du metafile dessiné. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |

### Voir aussi

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], EnumerateMetafileProc) {#enumeratemetafile_21}

Envoie les enregistrements du [`Metafile`](../../../aspose.drawing.imaging/metafile/), un par un, à une méthode de rappel pour affichage dans un parallélogramme spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, EnumerateMetafileProc callback)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoints | Point[] | Tableau de trois structures [`Point`](../../point/) qui définissent un parallélogramme déterminant la taille et l'emplacement du metafile dessiné. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |

### Voir aussi

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point[], Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_20}

Envoie les enregistrements dans un rectangle sélectionné d'un [`Metafile`](../../../aspose.drawing.imaging/metafile/), un par un, à une méthode de rappel pour affichage dans un parallélogramme spécifié en utilisant les attributs d'image spécifiés.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoints | Point[] | Tableau de trois structures [`Point`](../../point/) qui définissent un parallélogramme déterminant la taille et l'emplacement du metafile dessiné. |
| srcRect | Rectangle | Structure [`Rectangle`](../../rectangle/) qui spécifie la portion du metafile, relative à son coin supérieur gauche, à dessiner. |
| unit | GraphicsUnit | Membre de l'énumération [`GraphicsUnit`](../../graphicsunit/) qui spécifie l'unité de mesure utilisée pour déterminer la portion du metafile que le rectangle spécifié par le paramètre *srcRect* contient. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) qui spécifie les informations d'attributs d'image pour l'image dessinée. |

### Voir aussi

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

Envoie les enregistrements dans un rectangle sélectionné d'un [`Metafile`](../../../aspose.drawing.imaging/metafile/), un par un, à une méthode de rappel pour affichage dans un parallélogramme spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoints | Point[] | Tableau de trois structures [`Point`](../../point/) qui définissent un parallélogramme déterminant la taille et l'emplacement du metafile dessiné. |
| srcRect | Rectangle | Structure [`Rectangle`](../../rectangle/) qui spécifie la portion du metafile, relative à son coin supérieur gauche, à dessiner. |
| srcUnit | GraphicsUnit | Membre de l'énumération [`GraphicsUnit`](../../graphicsunit/) qui spécifie l'unité de mesure utilisée pour déterminer la portion du metafile que le rectangle spécifié par le paramètre *srcRect* contient. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |

### Voir aussi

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

Envoie les enregistrements dans un rectangle sélectionné d'un [`Metafile`](../../../aspose.drawing.imaging/metafile/), un par un, à une méthode de rappel pour affichage dans un parallélogramme spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoints | Point[] | Tableau de trois structures [`Point`](../../point/) qui définissent un parallélogramme déterminant la taille et l'emplacement du metafile dessiné. |
| srcRect | Rectangle | Structure [`Rectangle`](../../rectangle/) qui spécifie la portion du metafile, relative à son coin supérieur gauche, à dessiner. |
| srcUnit | GraphicsUnit | Membre de l'énumération [`GraphicsUnit`](../../graphicsunit/) qui spécifie l'unité de mesure utilisée pour déterminer la portion du metafile que le rectangle spécifié par le paramètre *srcRect* contient. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |

### Voir aussi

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

Envoie les enregistrements dans un rectangle sélectionné d'un [`Metafile`](../../../aspose.drawing.imaging/metafile/), un par un, à une méthode de rappel pour affichage dans un parallélogramme spécifié en utilisant les attributs d'image spécifiés.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoints | PointF[] | Tableau de trois structures [`PointF`](../../pointf/) qui définissent un parallélogramme déterminant la taille et l'emplacement du metafile dessiné. |
| srcRect | RectangleF | Structure [`RectangleF`](../../rectanglef/) qui spécifie la portion du metafile, relative à son coin supérieur gauche, à dessiner. |
| unit | GraphicsUnit | Membre de l'énumération [`GraphicsUnit`](../../graphicsunit/) qui spécifie l'unité de mesure utilisée pour déterminer la portion du metafile que le rectangle spécifié par le paramètre *srcRect* contient. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) qui spécifie les informations d'attributs d'image pour l'image dessinée. |

### Voir aussi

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

Envoie les enregistrements dans un rectangle sélectionné d'un [`Metafile`](../../../aspose.drawing.imaging/metafile/), un par un, à une méthode de rappel pour affichage dans un parallélogramme spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoints | PointF[] | Tableau de trois structures [`PointF`](../../pointf/) qui définissent un parallélogramme déterminant la taille et l'emplacement du metafile dessiné. |
| srcRect | RectangleF | Structure [`RectangleF`](../../rectanglef/) qui spécifie la portion du metafile, relative à son coin supérieur gauche, à dessiner. |
| srcUnit | GraphicsUnit | Membre de l'énumération [`GraphicsUnit`](../../graphicsunit/) qui spécifie l'unité de mesure utilisée pour déterminer la portion du metafile que le rectangle spécifié par le paramètre *srcRect* contient. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |

### Voir aussi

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

Envoie les enregistrements dans un rectangle sélectionné à partir d'un S[`Metafile`](../../../aspose.drawing.imaging/metafile/), un à la fois, à une méthode de rappel pour affichage dans un parallélogramme spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoints | PointF[] | Tableau de trois structures [`PointF`](../../pointf/) qui définissent un parallélogramme déterminant la taille et l'emplacement du metafile dessiné. |
| srcRect | RectangleF | Structure [`RectangleF`](../../rectanglef/) qui spécifie la portion du metafile, relative à son coin supérieur gauche, à dessiner. |
| srcUnit | GraphicsUnit | Membre de l'énumération [`GraphicsUnit`](../../graphicsunit/) qui spécifie l'unité de mesure utilisée pour déterminer la portion du metafile que le rectangle spécifié par le paramètre *srcRect* contient. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |

### Voir aussi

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

Envoie les enregistrements d'un rectangle sélectionné à partir d'un [`Metafile`](../../../aspose.drawing.imaging/metafile/), un à la fois, à une méthode de rappel pour affichage dans un rectangle spécifié en utilisant les attributs d'image spécifiés.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destRect | Rectangle | Structure [`Rectangle`](../../rectangle/) qui spécifie l'emplacement et la taille du metafile dessiné. |
| srcRect | Rectangle | Structure [`Rectangle`](../../rectangle/) qui spécifie la portion du metafile, relative à son coin supérieur gauche, à dessiner. |
| unit | GraphicsUnit | Membre de l'énumération [`GraphicsUnit`](../../graphicsunit/) qui spécifie l'unité de mesure utilisée pour déterminer la portion du metafile que le rectangle spécifié par le paramètre *srcRect* contient. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) qui spécifie les informations d'attributs d'image pour l'image dessinée. |

### Voir aussi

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

Envoie les enregistrements d'un rectangle sélectionné à partir d'un [`Metafile`](../../../aspose.drawing.imaging/metafile/), un à la fois, à une méthode de rappel pour affichage dans un rectangle spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destRect | Rectangle | Structure [`Rectangle`](../../rectangle/) qui spécifie l'emplacement et la taille du metafile dessiné. |
| srcRect | Rectangle | Structure [`Rectangle`](../../rectangle/) qui spécifie la portion du metafile, relative à son coin supérieur gauche, à dessiner. |
| srcUnit | GraphicsUnit | Membre de l'énumération [`GraphicsUnit`](../../graphicsunit/) qui spécifie l'unité de mesure utilisée pour déterminer la portion du metafile que le rectangle spécifié par le paramètre *srcRect* contient. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |

### Voir aussi

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, Rectangle, GraphicsUnit, EnumerateMetafileProc) {#enumeratemetafile_24}

Envoie les enregistrements d'un rectangle sélectionné à partir d'un [`Metafile`](../../../aspose.drawing.imaging/metafile/), un à la fois, à une méthode de rappel pour affichage dans un rectangle spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destRect | Rectangle | Structure [`Rectangle`](../../rectangle/) qui spécifie l'emplacement et la taille du metafile dessiné. |
| srcRect | Rectangle | Structure [`Rectangle`](../../rectangle/) qui spécifie la portion du metafile, relative à son coin supérieur gauche, à dessiner. |
| srcUnit | GraphicsUnit | Membre de l'énumération [`GraphicsUnit`](../../graphicsunit/) qui spécifie l'unité de mesure utilisée pour déterminer la portion du metafile que le rectangle spécifié par le paramètre *srcRect* contient. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |

### Voir aussi

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF[], EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_17}

Envoie les enregistrements dans le [`Metafile`](../../../aspose.drawing.imaging/metafile/) spécifié, un à la fois, à une méthode de rappel pour affichage dans un parallélogramme spécifié en utilisant les attributs d'image spécifiés.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoints | PointF[] | Tableau de trois structures [`PointF`](../../pointf/) qui définissent un parallélogramme déterminant la taille et l'emplacement du metafile dessiné. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) qui spécifie les informations d'attributs d'image pour l'image dessinée. |

### Voir aussi

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [PointF](../../pointf/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_32}

Envoie les enregistrements d'un rectangle sélectionné à partir d'un [`Metafile`](../../../aspose.drawing.imaging/metafile/), un à la fois, à une méthode de rappel pour affichage dans un rectangle spécifié en utilisant les attributs d'image spécifiés.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destRect | RectangleF | Structure [`RectangleF`](../../rectanglef/) qui spécifie l'emplacement et la taille du metafile dessiné. |
| srcRect | RectangleF | Structure [`RectangleF`](../../rectanglef/) qui spécifie la portion du metafile, relative à son coin supérieur gauche, à dessiner. |
| unit | GraphicsUnit | Membre de l'énumération [`GraphicsUnit`](../../graphicsunit/) qui spécifie l'unité de mesure utilisée pour déterminer la portion du metafile que le rectangle spécifié par le paramètre *srcRect* contient. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) qui spécifie les informations d'attributs d'image pour l'image dessinée. |

### Voir aussi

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

Envoie les enregistrements d'un rectangle sélectionné à partir d'un [`Metafile`](../../../aspose.drawing.imaging/metafile/), un à la fois, à une méthode de rappel pour affichage dans un rectangle spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destRect | RectangleF | Structure [`RectangleF`](../../rectanglef/) qui spécifie l'emplacement et la taille du metafile dessiné. |
| srcRect | RectangleF | Structure [`RectangleF`](../../rectanglef/) qui spécifie la portion du metafile, relative à son coin supérieur gauche, à dessiner. |
| srcUnit | GraphicsUnit | Membre de l'énumération [`GraphicsUnit`](../../graphicsunit/) qui spécifie l'unité de mesure utilisée pour déterminer la portion du metafile que le rectangle spécifié par le paramètre *srcRect* contient. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |

### Voir aussi

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Point, Rectangle, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_2}

Envoie les enregistrements dans un rectangle sélectionné à partir d'un [`Metafile`](../../../aspose.drawing.imaging/metafile/), un à la fois, à une méthode de rappel pour affichage à un point spécifié en utilisant les attributs d'image spécifiés.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoint | Point | Structure [`Point`](../../point/) qui spécifie l'emplacement du coin supérieur gauche du metafile dessiné. |
| srcRect | Rectangle | Structure [`Rectangle`](../../rectangle/) qui spécifie la portion du metafile, relative à son coin supérieur gauche, à dessiner. |
| unit | GraphicsUnit | Membre de l'énumération [`GraphicsUnit`](../../graphicsunit/) qui spécifie l'unité de mesure utilisée pour déterminer la portion du metafile que le rectangle spécifié par le paramètre *srcRect* contient. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) qui spécifie les informations d'attributs d'image pour l'image dessinée. |

### Voir aussi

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

Envoie les enregistrements dans un rectangle sélectionné à partir d'un [`Metafile`](../../../aspose.drawing.imaging/metafile/), un à la fois, à une méthode de rappel pour affichage à un point spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoint | Point | Structure [`Point`](../../point/) qui spécifie l'emplacement du coin supérieur gauche du metafile dessiné. |
| srcRect | Rectangle | Structure [`Rectangle`](../../rectangle/) qui spécifie la portion du metafile, relative à son coin supérieur gauche, à dessiner. |
| srcUnit | GraphicsUnit | Membre de l'énumération [`GraphicsUnit`](../../graphicsunit/) qui spécifie l'unité de mesure utilisée pour déterminer la portion du metafile que le rectangle spécifié par le paramètre *srcRect* contient. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |

### Voir aussi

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

Envoie les enregistrements dans un rectangle sélectionné à partir d'un [`Metafile`](../../../aspose.drawing.imaging/metafile/), un à la fois, à une méthode de rappel pour affichage à un point spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, Point destPoint, Rectangle srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoint | Point | Structure [`Point`](../../point/) qui spécifie l'emplacement du coin supérieur gauche du metafile dessiné. |
| srcRect | Rectangle | Structure [`Rectangle`](../../rectangle/) qui spécifie la portion du metafile, relative à son coin supérieur gauche, à dessiner. |
| srcUnit | GraphicsUnit | Membre de l'énumération [`GraphicsUnit`](../../graphicsunit/) qui spécifie l'unité de mesure utilisée pour déterminer la portion du metafile que le rectangle spécifié par le paramètre *srcRect* contient. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |

### Voir aussi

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

Envoie les enregistrements du [`Metafile`](../../../aspose.drawing.imaging/metafile/), un par un, à une méthode de rappel pour affichage dans un rectangle spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destRect | Rectangle | Structure [`RectangleF`](../../rectanglef/) qui spécifie l'emplacement et la taille du metafile dessiné. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |

### Voir aussi

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, PointF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_8}

Envoie les enregistrements dans un rectangle sélectionné à partir d'un [`Metafile`](../../../aspose.drawing.imaging/metafile/), un à la fois, à une méthode de rappel pour affichage à un point spécifié en utilisant les attributs d'image spécifiés.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit unit, EnumerateMetafileProc callback, IntPtr callbackData, 
    ImageAttributes imageAttr)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoint | PointF | Structure [`PointF`](../../pointf/) qui spécifie l'emplacement du coin supérieur gauche du metafile dessiné. |
| srcRect | RectangleF | Structure [`RectangleF`](../../rectanglef/) qui spécifie la portion du metafile, relative à son coin supérieur gauche, à dessiner. |
| unit | GraphicsUnit | Membre de l'énumération [`GraphicsUnit`](../../graphicsunit/) qui spécifie l'unité de mesure utilisée pour déterminer la portion du metafile que le rectangle spécifié par le paramètre *srcRect* contient. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) qui spécifie les informations d'attributs d'image pour l'image dessinée. |

### Voir aussi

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

Envoie les enregistrements dans un rectangle sélectionné à partir d'un [`Metafile`](../../../aspose.drawing.imaging/metafile/), un à la fois, à une méthode de rappel pour affichage à un point spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoint | PointF | Structure [`PointF`](../../pointf/) qui spécifie l'emplacement du coin supérieur gauche du metafile dessiné. |
| srcRect | RectangleF | Structure [`RectangleF`](../../rectanglef/) qui spécifie la portion du metafile, relative à son coin supérieur gauche, à dessiner. |
| srcUnit | GraphicsUnit | Membre de l'énumération [`GraphicsUnit`](../../graphicsunit/) qui spécifie l'unité de mesure utilisée pour déterminer la portion du metafile que le rectangle spécifié par le paramètre *srcRect* contient. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |

### Voir aussi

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

Envoie les enregistrements dans un rectangle sélectionné à partir d'un [`Metafile`](../../../aspose.drawing.imaging/metafile/), un à la fois, à une méthode de rappel pour affichage à un point spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, PointF destPoint, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoint | PointF | Structure [`PointF`](../../pointf/) qui spécifie l'emplacement du coin supérieur gauche du metafile dessiné. |
| srcRect | RectangleF | Structure System.Drawing.RectangleF qui spécifie la partie du métafichier, relative à son coin supérieur gauche, à dessiner. |
| srcUnit | GraphicsUnit | Membre de l'énumération [`GraphicsUnit`](../../graphicsunit/) qui spécifie l'unité de mesure utilisée pour déterminer la portion du metafile que le rectangle spécifié par le paramètre *srcRect* contient. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |

### Voir aussi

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

Envoie les enregistrements dans le [`Metafile`](../../../aspose.drawing.imaging/metafile/) spécifié, un à la fois, à une méthode de rappel pour affichage dans un parallélogramme spécifié en utilisant les attributs d'image spécifiés.

```csharp
public void EnumerateMetafile(Metafile metafile, Point[] destPoints, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destPoints | Point[] | Tableau de trois structures [`Point`](../../point/) qui définissent un parallélogramme déterminant la taille et l'emplacement du metafile dessiné. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) qui spécifie les informations d'attributs d'image pour l'image dessinée. |

### Voir aussi

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Point](../../point/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, RectangleF, RectangleF, GraphicsUnit, EnumerateMetafileProc, IntPtr) {#enumeratemetafile_31}

Envoie les enregistrements d'un rectangle sélectionné à partir d'un [`Metafile`](../../../aspose.drawing.imaging/metafile/), un à la fois, à une méthode de rappel pour affichage dans un rectangle spécifié.

```csharp
public void EnumerateMetafile(Metafile metafile, RectangleF destRect, RectangleF srcRect, 
    GraphicsUnit srcUnit, EnumerateMetafileProc callback, IntPtr callbackData)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destRect | RectangleF | Structure [`RectangleF`](../../rectanglef/) qui spécifie l'emplacement et la taille du metafile dessiné. |
| srcRect | RectangleF | Structure [`RectangleF`](../../rectanglef/) qui spécifie la portion du metafile, relative à son coin supérieur gauche, à dessiner. |
| srcUnit | GraphicsUnit | Membre de l'énumération [`GraphicsUnit`](../../graphicsunit/) qui spécifie l'unité de mesure utilisée pour déterminer la partie du métafichier que le rectangle spécifié par le paramètre *srcRect* contient. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |

### Voir aussi

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [RectangleF](../../rectanglef/)
* enum [GraphicsUnit](../../graphicsunit/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## EnumerateMetafile(Metafile, Rectangle, EnumerateMetafileProc, IntPtr, ImageAttributes) {#enumeratemetafile_29}

Envoie les enregistrements du [`Metafile`](../../../aspose.drawing.imaging/metafile/), un par un, à une méthode de rappel pour affichage dans un rectangle spécifié en utilisant les attributs d'image spécifiés.

```csharp
public void EnumerateMetafile(Metafile metafile, Rectangle destRect, 
    EnumerateMetafileProc callback, IntPtr callbackData, ImageAttributes imageAttr)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| metafile | Metafile | [`Metafile`](../../../aspose.drawing.imaging/metafile/) à énumérer. |
| destRect | Rectangle | Structure [`Rectangle`](../../rectangle/) qui spécifie l'emplacement et la taille du metafile dessiné. |
| callback | EnumerateMetafileProc | Délégué [`EnumerateMetafileProc`](../../graphics.enumeratemetafileproc/) qui spécifie la méthode à laquelle les enregistrements du metafile sont envoyés. |
| callbackData | IntPtr | Pointeur interne requis, mais ignoré. Vous pouvez passer Zero pour ce paramètre. |
| imageAttr | ImageAttributes | [`ImageAttributes`](../../../aspose.drawing.imaging/imageattributes/) qui spécifie les informations d'attributs d'image pour l'image dessinée. |

### Voir aussi

* class [Metafile](../../../aspose.drawing.imaging/metafile/)
* struct [Rectangle](../../rectangle/)
* delegate [EnumerateMetafileProc](../../graphics.enumeratemetafileproc/)
* class [ImageAttributes](../../../aspose.drawing.imaging/imageattributes/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


