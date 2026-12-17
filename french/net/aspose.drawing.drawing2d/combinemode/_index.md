---
title: "Énumération CombineMode"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Énumération Aspose.Drawing.Drawing2D.CombineMode. Spécifie comment différentes régions de découpage peuvent être combinées."
type: docs
weight: 130
url: /fr/net/aspose.drawing.drawing2d/combinemode/
---
## CombineMode enumeration

Spécifie comment différentes régions de découpage peuvent être combinées.

```csharp
public enum CombineMode
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| Replace | `0` | Une région de découpage est remplacée par une autre. |
| Intersect | `1` | Deux régions de découpage sont combinées en prenant leur intersection. |
| Union | `2` | Deux régions de découpage sont combinées en prenant l’union des deux. |
| Xor | `3` | Deux régions de découpage sont combinées en ne conservant que les zones enfermées par l’une ou l’autre région, mais pas les deux. |
| Exclude | `4` | Spécifie que la région existante est remplacée par le résultat de la soustraction de la nouvelle région à la région existante. Autrement dit, la nouvelle région est exclue de la région existante. |
| Complement | `5` | Spécifie que la région existante est remplacée par le résultat de la soustraction de la région existante à la nouvelle région. Autrement dit, la région existante est exclue de la nouvelle région. |

### Voir aussi

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


