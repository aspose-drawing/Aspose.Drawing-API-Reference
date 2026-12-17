---
title: "Énumération InterpolationMode"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Énumération Aspose.Drawing.Drawing2D.InterpolationMode. L'énumération InterpolationMode spécifie l'algorithme utilisé lorsque les images sont redimensionnées ou pivotées."
type: docs
weight: 280
url: /fr/net/aspose.drawing.drawing2d/interpolationmode/
---
## InterpolationMode enumeration

L'énumération InterpolationMode spécifie l'algorithme utilisé lorsque les images sont redimensionnées ou pivotées.

```csharp
public enum InterpolationMode
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| Invalid | `-1` | Équivalent à l'élément Invalid de l'énumération QualityMode. |
| Default | `0` | Spécifie le mode par défaut. |
| Low | `1` | Spécifie une interpolation de basse qualité. |
| High | `2` | Spécifie une interpolation de haute qualité. |
| Bilinear | `3` | Spécifie une interpolation bilinéaire. Aucun préfiltrage n'est effectué. Ce mode n'est pas adapté à la réduction d'une image en dessous de 50 % de sa taille originale. |
| Bicubic | `4` | Spécifie une interpolation bicubique. Aucun préfiltrage n'est effectué. Ce mode n'est pas adapté à la réduction d'une image en dessous de 25 % de sa taille originale. |
| NearestNeighbor | `5` | Spécifie une interpolation du plus proche voisin. |
| HighQualityBilinear | `6` | Spécifie une interpolation bilinéaire de haute qualité. Un préfiltrage est effectué pour garantir une réduction de haute qualité. |
| HighQualityBicubic | `7` | Spécifie une interpolation bicubique de haute qualité. Un préfiltrage est effectué pour garantir une réduction de haute qualité. Ce mode produit les images transformées de la plus haute qualité. |

### Voir aussi

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


