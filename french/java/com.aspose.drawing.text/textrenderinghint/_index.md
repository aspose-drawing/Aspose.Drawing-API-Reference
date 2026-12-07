---
title: "TextRenderingHint"
second_title: "Référence de l'API Aspose.Drawing for Java"
description: "Spécifie la qualité du rendu du texte."
type: docs
weight: 14
url: /fr/java/com.aspose.drawing.text/textrenderinghint/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class TextRenderingHint extends System.Enum
```

Spécifie la qualité du rendu du texte.
## Champs

| Champ | Description |
| --- | --- |
| [SystemDefault](#SystemDefault) | Chaque caractère est dessiné en utilisant son bitmap de glyphe, avec l'indice de rendu par défaut du système. |
| [SingleBitPerPixelGridFit](#SingleBitPerPixelGridFit) | Chaque caractère est dessiné en utilisant son bitmap de glyphe. |
| [SingleBitPerPixel](#SingleBitPerPixel) | Chaque caractère est dessiné en utilisant son bitmap de glyphe. |
| [AntiAliasGridFit](#AntiAliasGridFit) | Chaque caractère est dessiné en utilisant son bitmap de glyphe antialiasé avec l'optimisation. |
| [AntiAlias](#AntiAlias) | Chaque caractère est dessiné en utilisant son bitmap de glyphe antialiasé sans optimisation. |
| [ClearTypeGridFit](#ClearTypeGridFit) | Chaque caractère est dessiné en utilisant son bitmap de glyphe ClearType avec l'optimisation. |
### SystemDefault {#SystemDefault}
```
public static final int SystemDefault
```


Chaque caractère est dessiné en utilisant son bitmap de glyphe, avec l'indice de rendu par défaut du système. Le texte sera dessiné en utilisant les paramètres de lissage des polices que l'utilisateur a sélectionnés pour le système.

### SingleBitPerPixelGridFit {#SingleBitPerPixelGridFit}
```
public static final int SingleBitPerPixelGridFit
```


Chaque caractère est dessiné en utilisant son bitmap de glyphe. L'optimisation est utilisée pour améliorer l'apparence des caractères sur les traits et les courbes.

### SingleBitPerPixel {#SingleBitPerPixel}
```
public static final int SingleBitPerPixel
```


Chaque caractère est dessiné en utilisant son bitmap de glyphe. L'optimisation n'est pas utilisée.

### AntiAliasGridFit {#AntiAliasGridFit}
```
public static final int AntiAliasGridFit
```


Chaque caractère est dessiné en utilisant son bitmap de glyphe antialiasé avec l'optimisation. Qualité bien meilleure grâce à l'antialiasing, mais à un coût de performance plus élevé.

### AntiAlias {#AntiAlias}
```
public static final int AntiAlias
```


Chaque caractère est dessiné en utilisant son bitmap de glyphe antialiasé sans optimisation. Qualité supérieure grâce à l'antialiasing. Les différences de largeur des traits peuvent être perceptibles car l'optimisation est désactivée.

### ClearTypeGridFit {#ClearTypeGridFit}
```
public static final int ClearTypeGridFit
```


Chaque caractère est dessiné en utilisant son bitmap de glyphe ClearType avec l'optimisation. Le réglage de la plus haute qualité. Utilisé pour tirer parti des fonctionnalités de police ClearType.

