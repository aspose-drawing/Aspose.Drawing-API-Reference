---
title: "Class GraphicsPathIterator"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Aspose.Drawing.Drawing2D.GraphicsPathIterator class. Fournit la capacité d'itérer à travers les sous‑chemins d'un GraphicsPath et de tester les types de formes contenues dans chaque sous‑chemin. Cette classe ne peut pas être héritée."
type: docs
weight: 240
url: /fr/net/aspose.drawing.drawing2d/graphicspathiterator/
---
## GraphicsPathIterator class

Fournit la capacité d'itérer à travers les sous‑chemins d'un GraphicsPath et de tester les types de formes contenues dans chaque sous‑chemin. Cette classe ne peut pas être héritée.

```csharp
public sealed class GraphicsPathIterator : IDisposable
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [GraphicsPathIterator](graphicspathiterator/)(GraphicsPath) | Initialise une nouvelle instance de la classe `GraphicsPathIterator`. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Count](../../aspose.drawing.drawing2d/graphicspathiterator/count/) { get; } | Obtient le nombre de points dans le chemin. |
| [SubpathCount](../../aspose.drawing.drawing2d/graphicspathiterator/subpathcount/) { get; } | Obtient le nombre de sous‑chemins dans le chemin. |

## Méthodes

| Nom | Description |
| --- | --- |
| [CopyData](../../aspose.drawing.drawing2d/graphicspathiterator/copydata/)(ref PointF[], ref byte[], int, int) | Copie les tableaux des propriétés GraphicsPath.PathPoints et GraphicsPath.PathTypes du [`GraphicsPath`](../graphicspath/) associé dans les deux tableaux spécifiés. |
| [Dispose](../../aspose.drawing.drawing2d/graphicspathiterator/dispose/)() | Effectue les tâches définies par l'application associées à la libération, la remise ou la réinitialisation des ressources non gérées. |
| [Enumerate](../../aspose.drawing.drawing2d/graphicspathiterator/enumerate/)(ref PointF[], ref byte[]) | Copie les tableaux des propriétés GraphicsPath.PathPoints et GraphicsPath.PathTypes du [`GraphicsPath`](../graphicspath/) associé dans les deux tableaux spécifiés. |
| [HasCurve](../../aspose.drawing.drawing2d/graphicspathiterator/hascurve/)() | Indique si le chemin associé à ce `GraphicsPathIterator` contient une courbe. |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker)(GraphicsPath) | Cet objet `GraphicsPathIterator` possède un objet [`GraphicsPath`](../graphicspath/) qui lui est associé. Cette méthode avance le [`GraphicsPath`](../graphicspath/) associé jusqu'au marqueur suivant dans son chemin et copie tous les points compris entre le marqueur actuel et le marqueur suivant (ou la fin du chemin) dans un second objet [`GraphicsPath`](../graphicspath/) passé en paramètre. |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker_1)(out int, out int) | Avance le `GraphicsPathIterator` jusqu'au marqueur suivant dans le chemin et renvoie les index de début et de fin via les paramètres [out]. |
| [NextPathType](../../aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/)(out byte, out int, out int) | Obtient l'index de départ et l'index de fin du groupe suivant de points de données qui ont tous le même type. |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath)(GraphicsPath, out bool) | Obtient la figure suivante (sous-chemin) du chemin associé à ce `GraphicsPathIterator`. |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath_1)(out int, out int, out bool) | Déplace le `GraphicsPathIterator` vers le sous-chemin suivant dans le chemin. L'index de début et l'index de fin du sous-chemin suivant sont fournis dans les paramètres [out]. |
| [Rewind](../../aspose.drawing.drawing2d/graphicspathiterator/rewind/)() | Ramène ce `GraphicsPathIterator` au début de son chemin associé. |

### Voir aussi

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


