---
title: "Classe Metafile"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Classe Aspose.Drawing.Imaging.Metafile. Définit un métafichier graphique. Un métafichier contient des enregistrements qui décrivent une séquence d'opérations graphiques qui peuvent être enregistrées, construites et lues ou affichées. Cette classe n'est pas héritable."
type: docs
weight: 770
url: /fr/net/aspose.drawing.imaging/metafile/
---
## Metafile class

Définit un métafile graphique. Un métafile contient des enregistrements qui décrivent une séquence d'opérations graphiques pouvant être enregistrées (construites) et rejouées (affichées). Cette classe n'est pas héritable.

```csharp
public sealed class Metafile : Image
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Metafile](metafile/#constructor_2)(Stream) | Initialise une nouvelle instance de la classe `Metafile` à partir du flux de données spécifié. |
| [Metafile](metafile/#constructor_6)(string) | Initialise une nouvelle instance de la classe `Metafile` à partir du nom de fichier spécifié. |
| [Metafile](metafile/#constructor_1)(IntPtr, bool) | Initialise une nouvelle instance de la classe `Metafile` à partir du handle spécifié. |
| [Metafile](metafile/#constructor)(IntPtr, EmfType) | Initialise une nouvelle instance de la classe `Metafile` à partir du handle spécifié d'un contexte de périphérique et d'une énumération EmfType qui spécifie le format du métafichier. |
| [Metafile](metafile/#constructor_3)(Stream, IntPtr) | Initialise une nouvelle instance de la classe `Metafile` à partir du flux de données spécifié et d'un handle Windows vers un contexte de périphérique. /&gt;. |
| [Metafile](metafile/#constructor_7)(string, IntPtr) | Initialise une nouvelle instance de la classe `Metafile` à partir du nom de fichier spécifié. |
| [Metafile](metafile/#constructor_4)(Stream, IntPtr, EmfType) | Initialise une nouvelle instance de la classe `Metafile` à partir du flux de données spécifié, d'un handle Windows vers un contexte de périphérique, et d'une énumération EmfType qui spécifie le format du métafichier. |
| [Metafile](metafile/#constructor_5)(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) | Initialise une nouvelle instance de la classe `Metafile` à partir du flux de données spécifié, d'un handle Windows vers un contexte de périphérique, et d'une énumération EmfType qui spécifie le format du métafichier. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Obtient l'entier représentant une combinaison binaire de [`ImageFlags`](../imageflags/) pour cette Image. |
| override [FrameDimensionsList](../../aspose.drawing.imaging/metafile/framedimensionslist/) { get; } | Obtient un tableau de GUID qui représente les dimensions des images dans cette Image. |
| override [Height](../../aspose.drawing.imaging/metafile/height/) { get; } | Obtient la hauteur, en pixels, de ce Metafile. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Obtient la résolution horizontale, en pixels par pouce, de cette Image. |
| override [Palette](../../aspose.drawing.imaging/metafile/palette/) { get; set; } | Obtient ou définit la palette de couleurs utilisée pour cette Image. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Obtient la largeur et la hauteur de cette image. |
| override [PixelFormat](../../aspose.drawing.imaging/metafile/pixelformat/) { get; } | Obtient le format de pixel pour cette Image. |
| override [PropertyIdList](../../aspose.drawing.imaging/metafile/propertyidlist/) { get; } | Obtient les ID des éléments de propriété stockés dans cette Image. |
| override [PropertyItems](../../aspose.drawing.imaging/metafile/propertyitems/) { get; } | Obtient tous les éléments de propriété (éléments de métadonnées) stockés dans cette Image. |
| override [RawFormat](../../aspose.drawing.imaging/metafile/rawformat/) { get; } | Obtient le format de fichier de cette Image. |
| [Size](../../aspose.drawing/image/size/) { get; } | Obtient la largeur et la hauteur, en pixels, de cette image. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Obtient ou définit un objet qui fournit des données supplémentaires sur l'image. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Obtient la résolution verticale, en pixels par pouce, de cette Image. |
| override [Width](../../aspose.drawing.imaging/metafile/width/) { get; } | Obtient la largeur, en pixels, de ce Metafile. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | Crée une copie exacte de cette Image. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Libère toutes les ressources utilisées par cette Image. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Obtient les limites de l'image dans l'unité spécifiée. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Renvoie le nombre de trames de la dimension spécifiée. |
| [GetHenhmetafile](../../aspose.drawing.imaging/metafile/gethenhmetafile/)() | Renvoie un handle Windows vers un Metafile amélioré. |
| [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/)() | Renvoie le MetafileHeader associé à ce Metafile. |
| override [GetPropertyItem](../../aspose.drawing.imaging/metafile/getpropertyitem/)(int) | Obtient l'élément de propriété spécifié de cette Image. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Renvoie une miniature pour cette Image. |
| [PlayRecord](../../aspose.drawing.imaging/metafile/playrecord/)(EmfPlusRecordType, int, int, byte[]) | Lit un enregistrement de metafile individuel. |
| override [RemovePropertyItem](../../aspose.drawing.imaging/metafile/removepropertyitem/)(int) | Supprime l'élément de propriété spécifié de cette Image. |
| override [RotateFlip](../../aspose.drawing.imaging/metafile/rotateflip/)(RotateFlipType) | Cette méthode fait pivoter, retourne, ou fait pivoter et retourne l'Image. |
| [Save](../../aspose.drawing/image/save/)(string) | Enregistre cette Image dans le fichier ou le flux spécifié. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | Enregistre cette image dans le flux spécifié au format spécifié. |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | Enregistre cette Image dans le fichier spécifié au format spécifié. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Enregistre cette image dans le flux spécifié, avec l'encodeur spécifié et les paramètres de l'encodeur d'image. |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Enregistre cette Image dans le fichier spécifié, avec l'encodeur spécifié et les paramètres de l'encodeur d'image. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | Ajoute une trame au fichier ou au flux spécifié lors d'un appel précédent à l'une des méthodes Image.Save(...). Utilisez cette méthode pour enregistrer des trames sélectionnées d'une image à plusieurs trames vers une autre image à plusieurs trames. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | Ajoute une trame au fichier ou au flux spécifié lors d'un appel précédent à l'une des méthodes Image.Save(...). |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Sélectionne la trame spécifiée par la dimension et l'index. |
| override [SetPropertyItem](../../aspose.drawing.imaging/metafile/setpropertyitem/)(PropertyItem) | Stocke un élément de propriété (métadonnée) dans cette Image. |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader)(Stream) | Renvoie le MetafileHeader associé au Metafile spécifié. |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader_1)(string) | Renvoie le MetafileHeader associé au Metafile spécifié. |

### Voir aussi

* class [Image](../../aspose.drawing/image/)
* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


