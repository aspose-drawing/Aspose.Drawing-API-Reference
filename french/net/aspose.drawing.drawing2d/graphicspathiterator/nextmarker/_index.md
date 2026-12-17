---
title: "GraphicsPathIterator.NextMarker"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Méthode GraphicsPathIterator. Incrémente le GraphicsPathIterator vers le marqueur suivant dans le chemin et renvoie les index de début et de fin via les paramètres out."
type: docs
weight: 80
url: /fr/net/aspose.drawing.drawing2d/graphicspathiterator/nextmarker/
---
## NextMarker(out int, out int) {#nextmarker_1}

Incrémente le [`GraphicsPathIterator`](../) vers le marqueur suivant dans le chemin et renvoie les index de début et de fin via les paramètres [out].

```csharp
public int NextMarker(out int startIndex, out int endIndex)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| startIndex | Int32& | [out] La référence entière fournie à ce paramètre reçoit l’index du point qui démarre un sous‑chemin. |
| endIndex | Int32& | [out] La référence entière fournie à ce paramètre reçoit l’index du point qui termine le sous‑chemin auquel pointe startIndex. |

### Valeur de retour

Le nombre de points entre ce marqueur et le suivant.

### Voir aussi

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextMarker(GraphicsPath) {#nextmarker}

Cet objet [`GraphicsPathIterator`](../) possède un objet [`GraphicsPath`](../../graphicspath/) qui lui est associé. Cette méthode incrémente le [`GraphicsPath`](../../graphicspath/) associé vers le marqueur suivant dans son chemin et copie tous les points compris entre le marqueur actuel et le marqueur suivant (ou la fin du chemin) dans un second objet [`GraphicsPath`](../../graphicspath/) passé en paramètre.

```csharp
public int NextMarker(GraphicsPath path)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| path | GraphicsPath | L’objet [`GraphicsPath`](../../graphicspath/) vers lequel les points seront copiés. |

### Valeur de retour

Le nombre de points entre ce marqueur et le suivant.

### Voir aussi

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


