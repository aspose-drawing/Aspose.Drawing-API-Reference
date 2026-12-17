---
title: "Délégué Graphics.DrawImageAbort"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Fournit une méthode de rappel pour décider quand la méthode DrawImage doit annuler prématurément l'exécution et arrêter le dessin d'une image"
type: docs
weight: 510
url: /fr/net/aspose.drawing/graphics.drawimageabort/
---
## Graphics.DrawImageAbort delegate

Fournit une méthode de rappel pour décider quand la méthode [`DrawImage`](../graphics/drawimage/) doit annuler prématurément l'exécution et arrêter le dessin d'une image.

```csharp
public delegate bool DrawImageAbort(IntPtr callbackdata);
```

| Paramètre | Type | Description |
| --- | --- | --- |
| callbackdata | IntPtr | Pointeur interne qui spécifie les données pour la méthode de rappel. Ce paramètre n'est pas transmis par toutes les surcharges de [`DrawImage`](../graphics/drawimage/). Vous pouvez vérifier son absence en testant la valeur Zero. |

### Valeur de retour

Cette méthode renvoie true si elle décide que la méthode [`DrawImage`](../graphics/drawimage/) doit arrêter prématurément l'exécution. Sinon elle renvoie false pour indiquer que la méthode [`DrawImage`](../graphics/drawimage/) doit poursuivre l'exécution.

### Voir aussi

* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


