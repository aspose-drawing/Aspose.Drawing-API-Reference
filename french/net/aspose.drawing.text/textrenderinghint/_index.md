---
title: "Enum TextRenderingHint"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Aspose.Drawing.Text.TextRenderingHint enum. Spécifie la qualité du rendu du texte"
type: docs
weight: 1200
url: /fr/net/aspose.drawing.text/textrenderinghint/
---
## TextRenderingHint enumeration

Spécifie la qualité du rendu du texte.

```csharp
public enum TextRenderingHint
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| SystemDefault | `0` | Chaque caractère est dessiné à l'aide de son bitmap de glyphe, avec l'indice de rendu par défaut du système. Le texte sera dessiné en utilisant les paramètres de lissage des polices que l'utilisateur a sélectionnés pour le système. |
| SingleBitPerPixelGridFit | `1` | Chaque caractère est dessiné à l'aide de son bitmap de glyphe. Hinting est utilisé pour améliorer l'apparence des caractères sur les tiges et les courbures. |
| SingleBitPerPixel | `2` | Chaque caractère est dessiné à l'aide de son bitmap de glyphe. Hinting n'est pas utilisé. |
| AntiAliasGridFit | `3` | Chaque caractère est dessiné à l'aide de son bitmap de glyphe antialiasé avec hinting. Une bien meilleure qualité grâce à l'antialiasing, mais à un coût de performance plus élevé. |
| AntiAlias | `4` | Chaque caractère est dessiné à l'aide de son bitmap de glyphe antialiasé sans hinting. Une meilleure qualité grâce à l'antialiasing. Les différences de largeur des traits peuvent être perceptibles parce que le hinting est désactivé. |
| ClearTypeGridFit | `5` | Chaque caractère est dessiné à l'aide de son bitmap de glyphe ClearType avec hinting. Le réglage de la plus haute qualité. Utilisé pour tirer parti des fonctionnalités de police ClearType. |

### Voir aussi

* namespace [Aspose.Drawing.Text](../../aspose.drawing.text/)
* assembly [Aspose.Drawing.Common](../../)


