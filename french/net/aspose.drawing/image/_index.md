---
title: "Classe Image"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Classe Aspose.Drawing.Image. Une classe de base abstraite qui fournit des fonctionnalités pour les classes dérivées Bitmap et Metafile"
type: docs
weight: 550
url: /fr/net/aspose.drawing/image/
---
## Image class

Une classe de base abstraite qui fournit des fonctionnalités pour les classes dérivées Bitmap et Metafile.

```csharp
public abstract class Image : IDisposable
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Image](image/)() | Initialise une nouvelle instance de la classe `Image`. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Obtient l'entier représentant une combinaison bit à bit de [`ImageFlags`](../../aspose.drawing.imaging/imageflags/) pour cette Image. |
| abstract [FrameDimensionsList](../../aspose.drawing/image/framedimensionslist/) { get; } | Obtient un tableau de GUID qui représente les dimensions des images dans cette Image. |
| abstract [Height](../../aspose.drawing/image/height/) { get; } | Obtient la hauteur, en pixels, de cette Image. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Obtient la résolution horizontale, en pixels par pouce, de cette Image. |
| abstract [Palette](../../aspose.drawing/image/palette/) { get; set; } | Obtient ou définit la palette de couleurs utilisée pour cette Image. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Obtient la largeur et la hauteur de cette image. |
| abstract [PixelFormat](../../aspose.drawing/image/pixelformat/) { get; } | Obtient le format de pixel pour cette Image. |
| abstract [PropertyIdList](../../aspose.drawing/image/propertyidlist/) { get; } | Obtient les ID des éléments de propriété stockés dans cette Image. |
| abstract [PropertyItems](../../aspose.drawing/image/propertyitems/) { get; } | Obtient tous les éléments de propriété (éléments de métadonnées) stockés dans cette Image. |
| abstract [RawFormat](../../aspose.drawing/image/rawformat/) { get; } | Obtient le format de fichier de cette Image. |
| [Size](../../aspose.drawing/image/size/) { get; } | Obtient la largeur et la hauteur, en pixels, de cette image. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Obtient ou définit un objet qui fournit des données supplémentaires sur l'image. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Obtient la résolution verticale, en pixels par pouce, de cette Image. |
| abstract [Width](../../aspose.drawing/image/width/) { get; } | Obtient la largeur, en pixels, de cette Image. |

## Méthodes

| Nom | Description |
| --- | --- |
| static [FromFile](../../aspose.drawing/image/fromfile/)(string) | Crée une Image à partir du fichier spécifié. |
| static [FromStream](../../aspose.drawing/image/fromstream/#fromstream)(Stream) | Crée une Image à partir du flux de données spécifié. |
| static [FromStream](../../aspose.drawing/image/fromstream/#fromstream_1)(Stream, bool) | Crée une Image à partir du flux de données spécifié, en utilisant éventuellement les informations de gestion des couleurs intégrées dans ce flux. |
| [Clone](../../aspose.drawing/image/clone/)() | Crée une copie exacte de cette Image. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Libère toutes les ressources utilisées par cette Image. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Obtient les limites de l'image dans l'unité spécifiée. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Renvoie le nombre de trames de la dimension spécifiée. |
| abstract [GetPropertyItem](../../aspose.drawing/image/getpropertyitem/)(int) | Obtient l'élément de propriété spécifié de cette Image. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Renvoie une miniature pour cette Image. |
| abstract [RemovePropertyItem](../../aspose.drawing/image/removepropertyitem/)(int) | Supprime l'élément de propriété spécifié de cette Image. |
| abstract [RotateFlip](../../aspose.drawing/image/rotateflip/)(RotateFlipType) | Cette méthode fait pivoter, retourne, ou fait pivoter et retourne l'Image. |
| [Save](../../aspose.drawing/image/save/#save_2)(string) | Enregistre cette Image dans le fichier ou le flux spécifié. |
| [Save](../../aspose.drawing/image/save/#save_1)(Stream, ImageFormat) | Enregistre cette image dans le flux spécifié au format spécifié. |
| [Save](../../aspose.drawing/image/save/#save_4)(string, ImageFormat) | Enregistre cette Image dans le fichier spécifié au format spécifié. |
| [Save](../../aspose.drawing/image/save/#save)(Stream, ImageCodecInfo, EncoderParameters) | Enregistre cette image dans le flux spécifié, avec l'encodeur spécifié et les paramètres de l'encodeur d'image. |
| [Save](../../aspose.drawing/image/save/#save_3)(string, ImageCodecInfo, EncoderParameters) | Enregistre cette Image dans le fichier spécifié, avec l'encodeur spécifié et les paramètres de l'encodeur d'image. |
| [SaveAdd](../../aspose.drawing/image/saveadd/#saveadd_1)(EncoderParameters) | Ajoute une trame au fichier ou au flux spécifié lors d'un appel précédent à l'une des méthodes Image.Save(...). Utilisez cette méthode pour enregistrer des trames sélectionnées d'une image à plusieurs trames vers une autre image à plusieurs trames. |
| [SaveAdd](../../aspose.drawing/image/saveadd/#saveadd)(Image, EncoderParameters) | Ajoute une trame au fichier ou au flux spécifié lors d'un appel précédent à l'une des méthodes Image.Save(...). |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Sélectionne la trame spécifiée par la dimension et l'index. |
| abstract [SetPropertyItem](../../aspose.drawing/image/setpropertyitem/)(PropertyItem) | Stocke un élément de propriété (métadonnée) dans cette Image. |
| static [FromHbitmap](../../aspose.drawing/image/fromhbitmap/)(IntPtr) | Crée un Bitmap à partir d'une poignée vers un bitmap GDI. |
| static [GetPixelFormatSize](../../aspose.drawing/image/getpixelformatsize/)(PixelFormat) | Renvoie la profondeur de couleur, en nombre de bits par pixel, du format de pixel spécifié. |
| static [IsAlphaPixelFormat](../../aspose.drawing/image/isalphapixelformat/)(PixelFormat) | Renvoie une valeur indiquant si le format de pixel de cette Image contient des informations alpha. |

## Autres membres

| Nom | Description |
| --- | --- |
| delegate [GetThumbnailImageAbort](../../aspose.drawing/image.getthumbnailimageabort) | Fournit une méthode de rappel pour déterminer quand la méthode [`GetThumbnailImage`](./getthumbnailimage/) doit annuler prématurément l'exécution. |

### Voir aussi

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


