---
title: "GraphicsPathIterator.NextSubpath"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Méthode GraphicsPathIterator. Déplace le GraphicsPathIterator vers le sous‑chemin suivant dans le chemin. L’index de début et l’index de fin du sous‑chemin suivant sont contenus dans les paramètres de sortie"
type: docs
weight: 100
url: /fr/net/aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/
---
## NextSubpath(out int, out int, out bool) {#nextsubpath_1}

Déplace le [`GraphicsPathIterator`](../) vers le sous‑chemin suivant dans le chemin. L’index de début et l’index de fin du sous‑chemin suivant sont contenus dans les paramètres [out].

```csharp
public int NextSubpath(out int startIndex, out int endIndex, out bool isClosed)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| startIndex | Int32& | [out] Reçoit l’index de départ du sous‑chemin suivant. |
| endIndex | Int32& | [out] Reçoit l’index de fin du sous‑chemin suivant. |
| isClosed | Boolean& | [out] Indique si le sous‑chemin est fermé. |

### Valeur de retour

Le nombre de points de données dans la figure récupérée (sous‑chemin). S’il n’y a plus de figures à récupérer, zéro est renvoyé.

### Voir aussi

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextSubpath(GraphicsPath, out bool) {#nextsubpath}

Récupère la figure suivante (sous‑chemin) à partir du chemin associé de cet [`GraphicsPathIterator`](../).

```csharp
public int NextSubpath(GraphicsPath path, out bool isClosed)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| path | GraphicsPath | Un [`GraphicsPath`](../../graphicspath/) dont les points de données doivent être définis pour correspondre aux points de données de la figure (sous‑chemin) récupérée pour cet itérateur. |
| isClosed | Boolean& | [out] Indique si le sous‑chemin actuel est fermé. C’est vrai si la figure est fermée, sinon c’est faux. |

### Valeur de retour

Le nombre de points de données dans la figure récupérée (sous‑chemin). S’il n’y a plus de figures à récupérer, zéro est renvoyé.

### Voir aussi

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


