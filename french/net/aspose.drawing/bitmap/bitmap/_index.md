---
title: "Bitmap.Bitmap"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Constructeur Bitmap. Initialise une nouvelle instance de la classe Bitmap avec la taille spécifiée"
type: docs
weight: 10
url: /fr/net/aspose.drawing/bitmap/bitmap/
---
## Bitmap(int, int) {#constructor_3}

Initialise une nouvelle instance de la classe [`Bitmap`](../) avec la taille spécifiée.

```csharp
public Bitmap(int width, int height)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| width | Int32 | La largeur, en pixels, du nouveau Bitmap. |
| height | Int32 | La hauteur, en pixels, du nouveau Bitmap. |

## Remarques

Le seul format interne de bitmap pris en charge pour le moment est équivalent à `PixelFormat.Format32bppPArgb`.

### Voir aussi

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string) {#constructor_8}

Initialise une nouvelle instance de la classe [`Bitmap`](../) à partir du fichier spécifié.

```csharp
public Bitmap(string filename)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| filename | String | Le nom du fichier bitmap. |

### Voir aussi

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(string, bool) {#constructor_9}

Initialise une nouvelle instance de la classe [`Bitmap`](../) à partir du fichier spécifié.

```csharp
public Bitmap(string filename, bool useIcm)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| filename | String | Le nom du fichier bitmap. |
| useIcm | Boolean | true pour utiliser la correction des couleurs pour ce Bitmap ; sinon, false. |

### Voir aussi

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream) {#constructor_6}

Initialise une nouvelle instance de la classe [`Bitmap`](../) à partir du flux de données spécifié.

```csharp
public Bitmap(Stream stream)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| flux | Flux | Le flux de données utilisé pour charger l'image. |

### Voir aussi

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Stream, bool) {#constructor_7}

Initialise une nouvelle instance de la classe [`Bitmap`](../) à partir du flux de données spécifié.

```csharp
public Bitmap(Stream stream, bool useIcm)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| flux | Flux | Le flux de données utilisé pour charger l'image. |
| useIcm | Boolean | `true` pour utiliser la correction des couleurs pour ce Bitmap ; sinon, `false`. |

### Voir aussi

* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, PixelFormat) {#constructor_4}

Initialise une nouvelle instance de la classe [`Bitmap`](../) avec la taille et le format spécifiés.

```csharp
public Bitmap(int width, int height, PixelFormat format)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| width | Int32 | La largeur, en pixels, du nouveau Bitmap. |
| height | Int32 | La hauteur, en pixels, du nouveau Bitmap. |
| format | PixelFormat | L'énumération PixelFormat du nouveau Bitmap. |

### Voir aussi

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(int, int, int, PixelFormat, int[]) {#constructor_5}

Initialise une nouvelle instance de la classe [`Bitmap`](../) avec la taille et les données de pixels spécifiées.

```csharp
public Bitmap(int width, int height, int stride, PixelFormat format, int[] data)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| width | Int32 | La largeur, en pixels, du nouveau Bitmap. |
| height | Int32 | La hauteur, en pixels, du nouveau Bitmap. |
| stride | Int32 | Le décalage en octets entre le début d'une ligne de numérisation et la suivante, doit être un multiple de quatre. |
| format | PixelFormat | L'énumération PixelFormat du nouveau Bitmap. |
| données | Int32[] | Les données de pixels. |

### Voir aussi

* enum [PixelFormat](../../../aspose.drawing.imaging/pixelformat/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image) {#constructor}

Initialise une nouvelle instance de la classe [`Bitmap`](../) à partir de l'image existante spécifiée.

```csharp
public Bitmap(Image original)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| original | Image | L'Image à partir de laquelle créer le nouveau Bitmap. |

### Voir aussi

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, Size) {#constructor_1}

Initialise une nouvelle instance de la classe [`Bitmap`](../) à partir de l'image existante spécifiée, redimensionnée à la taille spécifiée.

```csharp
public Bitmap(Image original, Size newSize)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| original | Image | L'Image à partir de laquelle créer le nouveau Bitmap |
| newSize | Size | La structure Size qui représente la taille du nouveau Bitmap. |

### Voir aussi

* class [Image](../../image/)
* struct [Size](../../size/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Bitmap(Image, int, int) {#constructor_2}

Initialise une nouvelle instance de la classe [`Bitmap`](../) à partir de l'image existante spécifiée, redimensionnée à la taille spécifiée.

```csharp
public Bitmap(Image original, int width, int height)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| original | Image | L'Image à partir de laquelle créer le nouveau Bitmap. |
| width | Int32 | La largeur, en pixels, du nouveau Bitmap. |
| height | Int32 | La hauteur, en pixels, du nouveau Bitmap. |

### Voir aussi

* class [Image](../../image/)
* class [Bitmap](../)
* namespace [Aspose.Drawing](../../bitmap/)
* assembly [Aspose.Drawing.Common](../../../)


