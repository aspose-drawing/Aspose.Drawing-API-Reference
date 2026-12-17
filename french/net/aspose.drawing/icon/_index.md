---
title: "Classe Icon"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Classe Aspose.Drawing.Icon. Représente une icône Windows qui est une petite image bitmap utilisée pour représenter un objet. Les icônes peuvent être considérées comme des bitmaps transparents bien que leur taille soit déterminée par le système"
type: docs
weight: 540
url: /fr/net/aspose.drawing/icon/
---
## Icon class

Représente une icône Windows, qui est une petite image bitmap utilisée pour représenter un objet. Les icônes peuvent être considérées comme des bitmaps transparents, bien que leur taille soit déterminée par le système.

```csharp
public sealed class Icon : ICloneable, IDisposable, ISerializable
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Icon](icon/#constructor_2)(Stream) | Initialise une nouvelle instance de la classe `Icon` à partir du flux de données spécifié. |
| [Icon](icon/#constructor_5)(string) | Initialise une nouvelle instance de la classe `Icon` à partir du nom de fichier spécifié. |
| [Icon](icon/#constructor)(Icon, Size) | Initialise une nouvelle instance de la classe `Icon` et tente de trouver une version de l'icône correspondant à la taille demandée. |
| [Icon](icon/#constructor_3)(Stream, Size) | Initialise une nouvelle instance de la classe `Icon` de la taille spécifiée à partir du flux spécifié. |
| [Icon](icon/#constructor_6)(string, Size) | Initialise une nouvelle instance de la classe `Icon` de la taille spécifiée à partir du fichier spécifié. |
| [Icon](icon/#constructor_8)(Type, string) | Initialise une nouvelle instance de la classe `Icon` à partir d'une ressource dans l'assembly spécifié. |
| [Icon](icon/#constructor_1)(Icon, int, int) | Initialise une nouvelle instance de la classe `Icon` et tente de trouver une version de l'icône correspondant à la taille demandée.. |
| [Icon](icon/#constructor_4)(Stream, int, int) | Initialise une nouvelle instance de la classe `Icon` à partir du flux de données spécifié et avec la largeur et la hauteur spécifiées. |
| [Icon](icon/#constructor_7)(string, int, int) | Initialise une nouvelle instance de la classe `Icon` avec la largeur et la hauteur spécifiées à partir du fichier spécifié. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Handle](../../aspose.drawing/icon/handle/) { get; } | Obtient le handle de cet `Icon`. Ce n'est pas une copie du handle; ne le libérez pas. |
| [Height](../../aspose.drawing/icon/height/) { get; } | Obtient la hauteur de cet `Icon`. |
| [Size](../../aspose.drawing/icon/size/) { get; } | Obtient la taille de cet `Icon`. |
| [Width](../../aspose.drawing/icon/width/) { get; } | Obtient la largeur de cet `Icon`. |

## Méthodes

| Nom | Description |
| --- | --- |
| static [ExtractAssociatedIcon](../../aspose.drawing/icon/extractassociatedicon/)(string) | Renvoie une représentation sous forme d'icône d'une image contenue dans le fichier spécifié. |
| static [FromHandle](../../aspose.drawing/icon/fromhandle/)(IntPtr) | Crée un GDI+ `Icon` à partir du handle Windows spécifié vers une icône (HICON). |
| [Clone](../../aspose.drawing/icon/clone/)() | Clone le `Icon`, créant une image dupliquée. |
| [Dispose](../../aspose.drawing/icon/dispose/)() | Effectue les tâches définies par l'application associées à la libération, la remise ou la réinitialisation des ressources non gérées. |
| [Save](../../aspose.drawing/icon/save/)(Stream) | Enregistre ce `Icon` dans le flux de sortie spécifié. |
| [ToBitmap](../../aspose.drawing/icon/tobitmap/)() | Convertit ce `Icon` en un GDI+ Bitmap. |
| override [ToString](../../aspose.drawing/icon/tostring/)() | Obtient une chaîne lisible par l'homme qui décrit le `Icon`. |

### Voir aussi

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


