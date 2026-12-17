---
title: "Enum CopyPixelOperation"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Aspose.Drawing.CopyPixelOperation enum. Détermine comment la couleur source dans une opération de copie de pixel est combinée avec la couleur de destination pour obtenir une couleur finale."
type: docs
weight: 90
url: /fr/net/aspose.drawing/copypixeloperation/
---
## CopyPixelOperation enumeration

Détermine comment la couleur source dans une opération de copie de pixel est combinée avec la couleur de destination pour obtenir une couleur finale.

```csharp
public enum CopyPixelOperation
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| NoMirrorBitmap | `-2147483648` | Le bitmap n’est pas reflété. |
| Blackness | `66` | La zone de destination est remplie en utilisant la couleur associée à l’index 0 de la palette physique. (Cette couleur est noire pour la palette physique par défaut.) |
| NotSourceErase | `1114278` | Les couleurs source et destination sont combinées à l’aide de l’opérateur booléen `OR`, puis la couleur résultante est inversée. |
| NotSourceCopy | `3342344` | La zone source inversée est copiée vers la destination. |
| SourceErase | `4457256` | Les couleurs inversées de la zone de destination sont combinées avec les couleurs de la zone source à l’aide de l’opérateur booléen `AND`. |
| DestinationInvert | `5570569` | La zone de destination est inversée. |
| PatInvert | `5898313` | Les couleurs du pinceau actuellement sélectionné dans le contexte de dispositif de destination sont combinées avec les couleurs de la destination en utilisant l’opérateur booléen `XOR`. |
| SourceInvert | `6684742` | Les couleurs des zones source et destination sont combinées à l’aide de l’opérateur booléen `XOR`. |
| SourceAnd | `8913094` | Les couleurs des zones source et destination sont combinées à l’aide de l’opérateur booléen `AND`. |
| MergePaint | `12255782` | Les couleurs de la zone source inversée sont fusionnées avec les couleurs de la zone de destination en utilisant l’opérateur booléen `OR`. |
| MergeCopy | `12583114` | Les couleurs de la zone source sont fusionnées avec les couleurs du pinceau sélectionné du contexte de périphérique de destination en utilisant l'opérateur booléen `AND`. |
| SourceCopy | `13369376` | La zone source est copiée directement vers la zone de destination. |
| SourcePaint | `15597702` | Les couleurs des zones source et destination sont combinées en utilisant l'opérateur booléen `OR`. |
| PatCopy | `15728673` | Le pinceau actuellement sélectionné dans le contexte de périphérique de destination est copié dans le bitmap de destination. |
| PatPaint | `16452105` | Les couleurs du pinceau actuellement sélectionné dans le contexte de périphérique de destination sont combinées avec les couleurs de la zone source inversée en utilisant l'opérateur booléen `OR`. Le résultat de cette opération est combiné avec les couleurs de la zone de destination en utilisant l'opérateur booléen `OR`. |
| Whiteness | `16711778` | La zone de destination est remplie en utilisant la couleur associée à l'index 1 dans la palette physique. (Cette couleur est blanche pour la palette physique par défaut.) |
| CaptureBlt | `1073741824` | Les fenêtres superposées au-dessus de votre fenêtre sont incluses dans l'image résultante. Par défaut, l'image ne contient que votre fenêtre. Notez que cela ne peut généralement pas être utilisé pour les contextes de périphérique d'impression. |

### Voir aussi

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


