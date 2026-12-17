---
title: "GraphicsPathIterator.CopyData"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Méthode GraphicsPathIterator. Copie les tableaux des propriétés GraphicsPath.PathPoints et GraphicsPath.PathTypes du GraphicsPath associé dans les deux tableaux spécifiés."
type: docs
weight: 40
url: /fr/net/aspose.drawing.drawing2d/graphicspathiterator/copydata/
---
## GraphicsPathIterator.CopyData method

Copie les tableaux des propriétés GraphicsPath.PathPoints et GraphicsPath.PathTypes du [`GraphicsPath`](../../graphicspath/) associé dans les deux tableaux spécifiés.

```csharp
public int CopyData(ref PointF[] points, ref byte[] types, int startIndex, int endIndex)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| points | PointF[]& | À la sortie, contient un tableau de structures System.Drawing.PointF qui représente les points du chemin. |
| types | Byte[]& | À la sortie, contient un tableau d’octets qui représente les types de points du chemin. |
| startIndex | Int32 | Spécifie l’index de départ des tableaux. |
| endIndex | Int32 | Spécifie l’index de fin des tableaux. |

### Valeur de retour

Le nombre de points copiés.

### Voir aussi

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


