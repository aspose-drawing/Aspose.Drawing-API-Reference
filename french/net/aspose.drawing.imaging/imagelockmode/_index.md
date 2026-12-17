---
title: "Enum ImageLockMode"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Aspose.Drawing.Imaging.ImageLockMode enum. Spécifie les indicateurs qui sont transmis au paramètre flags de la méthode LockBits. La méthode LockBits verrouille une partie d'une image afin que vous puissiez lire ou écrire les données de pixel."
type: docs
weight: 750
url: /fr/net/aspose.drawing.imaging/imagelockmode/
---
## ImageLockMode enumeration

Spécifie les indicateurs qui sont transmis au paramètre flags de la méthode [`LockBits`](../../aspose.drawing/bitmap/lockbits/). La méthode [`LockBits`](../../aspose.drawing/bitmap/lockbits/) verrouille une partie d'une image afin que vous puissiez lire ou écrire les données de pixel.

```csharp
public enum ImageLockMode
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| ReadOnly | `1` | Spécifie qu'une partie de l'image est verrouillée en lecture. |
| WriteOnly | `2` | Spécifie qu'une partie de l'image est verrouillée en écriture. |
| ReadWrite | `3` | Spécifie qu'une partie de l'image est verrouillée en lecture ou en écriture. |
| UserInputBuffer | `4` | Spécifie que le tampon utilisé pour lire ou écrire les données de pixel est alloué par l'utilisateur. Si ce drapeau est activé, le paramètre *flags* de la méthode [`LockBits`](../../aspose.drawing/bitmap/lockbits/) sert de paramètre d'entrée (et éventuellement de paramètre de sortie). Si ce drapeau est désactivé, alors le paramètre *flags* sert uniquement de paramètre de sortie. |

### Voir aussi

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


