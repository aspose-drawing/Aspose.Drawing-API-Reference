---
title: "Color.FromArgb"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Méthode Color. Crée une structure Color à partir d'une valeur ARGB 32 bits"
type: docs
weight: 1430
url: /fr/net/aspose.drawing/color/fromargb/
---
## FromArgb(int) {#fromargb}

Crée une structure Color à partir d'une valeur ARGB de 32 bits.

```csharp
public static Color FromArgb(int argb)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| argb | Int32 | Une valeur spécifiant la valeur ARGB 32 bits. |

### Valeur de retour

La structure Color que cette méthode crée.

### Voir aussi

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, Color) {#fromargb_1}

Crée une structure Color à partir de la structure Color spécifiée, mais avec la nouvelle valeur alpha spécifiée. Bien que cette méthode permette de passer une valeur de 32 bits pour le composant alpha, la valeur est limitée à 8 bits.

```csharp
public static Color FromArgb(int alpha, Color baseColor)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| alpha | Int32 | La valeur alpha pour la nouvelle Color. Les valeurs valides sont de 0 à 255. |
| baseColor | Color | La Color à partir de laquelle créer la nouvelle Color. |

### Valeur de retour

La Color que cette méthode crée.

### Voir aussi

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int) {#fromargb_2}

Crée une structure Color à partir des valeurs de couleur de 8 bits spécifiées (rouge, vert et bleu). La valeur alpha est implicitement 255 (pleinement opaque). Bien que cette méthode permette de passer une valeur de 32 bits pour chaque composant couleur, la valeur de chaque composant est limitée à 8 bits.

```csharp
public static Color FromArgb(int red, int green, int blue)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| red | Int32 | La valeur du composant rouge pour la nouvelle Color. Les valeurs valides sont de 0 à 255. |
| green | Int32 | La valeur du composant vert pour la nouvelle Color. Les valeurs valides sont de 0 à 255. |
| blue | Int32 | La valeur du composant bleu pour la nouvelle Color. Les valeurs valides sont de 0 à 255. |

### Valeur de retour

La Color que cette méthode crée.

### Voir aussi

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int, int) {#fromargb_3}

Crée une structure Color à partir des quatre valeurs de composant ARGB (alpha, rouge, vert et bleu). Bien que cette méthode permette de passer une valeur de 32 bits pour chaque composant, la valeur de chaque composant est limitée à 8 bits.

```csharp
public static Color FromArgb(int alpha, int red, int green, int blue)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| alpha | Int32 | Le composant alpha. Les valeurs valides sont de 0 à 255. |
| red | Int32 | Le composant rouge. Les valeurs valides sont de 0 à 255. |
| green | Int32 | Le composant vert. Les valeurs valides sont de 0 à 255. |
| blue | Int32 | Le composant bleu. Les valeurs valides sont de 0 à 255. |

### Valeur de retour

La Color que cette méthode crée.

### Voir aussi

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)


