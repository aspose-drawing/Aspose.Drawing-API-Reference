---
title: "GraphicsPathIterator.NextPathType"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Méthode GraphicsPathIterator. Obtient l'index de début et l'index de fin du groupe suivant de points de données qui ont tous le même type."
type: docs
weight: 90
url: /fr/net/aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/
---
## GraphicsPathIterator.NextPathType method

Obtient l'index de départ et l'index de fin du groupe suivant de points de données qui ont tous le même type.

```csharp
public int NextPathType(out byte pathType, out int startIndex, out int endIndex)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| pathType | Byte& | [out] Reçoit le type de point partagé par tous les points du groupe. Les types possibles peuvent être récupérés à partir de l'énumération PathPointType. |
| startIndex | Int32& | [out] Reçoit l'index de début du groupe de points. |
| endIndex | Int32& | [out] Reçoit l'index de fin du groupe de points. |

### Valeur de retour

Cette méthode renvoie le nombre de points de données dans le groupe. S'il n'y a plus de groupes dans le chemin, cette méthode renvoie 0.

### Voir aussi

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


