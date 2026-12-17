---
title: "Classe Bitmap"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Classe Aspose.Drawing.Bitmap. Encapsule un bitmap qui consiste en les données de pixels d'une image graphique et ses attributs. Un Bitmap est un objet utilisé pour travailler avec des images définies par des données de pixels"
type: docs
weight: 10
url: /fr/net/aspose.drawing/bitmap/
---
## Bitmap class

Encapsule un bitmap, qui consiste en les données de pixels d'une image graphique et ses attributs. Un `Bitmap` est un objet utilisé pour travailler avec des images définies par des données de pixels.

```csharp
public class Bitmap : Image
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [Bitmap](bitmap/#constructor)(Image) | Initialise une nouvelle instance de la classe `Bitmap` à partir de l'image existante spécifiée. |
| [Bitmap](bitmap/#constructor_6)(Stream) | Initialise une nouvelle instance de la classe `Bitmap` à partir du flux de données spécifié. |
| [Bitmap](bitmap/#constructor_8)(string) | Initialise une nouvelle instance de la classe `Bitmap` à partir du fichier spécifié. |
| [Bitmap](bitmap/#constructor_1)(Image, Size) | Initialise une nouvelle instance de la classe `Bitmap` à partir de l'image existante spécifiée, redimensionnée à la taille spécifiée. |
| [Bitmap](bitmap/#constructor_3)(int, int) | Initialise une nouvelle instance de la classe `Bitmap` avec la taille spécifiée. |
| [Bitmap](bitmap/#constructor_7)(Stream, bool) | Initialise une nouvelle instance de la classe `Bitmap` à partir du flux de données spécifié. |
| [Bitmap](bitmap/#constructor_9)(string, bool) | Initialise une nouvelle instance de la classe `Bitmap` à partir du fichier spécifié. |
| [Bitmap](bitmap/#constructor_2)(Image, int, int) | Initialise une nouvelle instance de la classe `Bitmap` à partir de l'image existante spécifiée, redimensionnée à la taille spécifiée. |
| [Bitmap](bitmap/#constructor_4)(int, int, PixelFormat) | Initialise une nouvelle instance de la classe `Bitmap` avec la taille et le format spécifiés. |
| [Bitmap](bitmap/#constructor_5)(int, int, int, PixelFormat, int[]) | Initialise une nouvelle instance de la classe `Bitmap` avec la taille et les données de pixels spécifiées. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Obtient l'entier représentant une combinaison bit à bit de [`ImageFlags`](../../aspose.drawing.imaging/imageflags/) pour cette Image. |
| override [FrameDimensionsList](../../aspose.drawing/bitmap/framedimensionslist/) { get; } | Obtient un tableau de GUID qui représente les dimensions des images dans cette Image. |
| override [Height](../../aspose.drawing/bitmap/height/) { get; } | Obtient la hauteur, en pixels, de ce Bitmap. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Obtient la résolution horizontale, en pixels par pouce, de cette Image. |
| override [Palette](../../aspose.drawing/bitmap/palette/) { get; set; } | Obtient ou définit la palette de couleurs utilisée pour cette Image. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Obtient la largeur et la hauteur de cette image. |
| override [PixelFormat](../../aspose.drawing/bitmap/pixelformat/) { get; } | Obtient le format de pixel pour cette Image. |
| override [PropertyIdList](../../aspose.drawing/bitmap/propertyidlist/) { get; } | Obtient les ID des éléments de propriété stockés dans cette Image. |
| override [PropertyItems](../../aspose.drawing/bitmap/propertyitems/) { get; } | Obtient tous les éléments de propriété (éléments de métadonnées) stockés dans cette Image. |
| override [RawFormat](../../aspose.drawing/bitmap/rawformat/) { get; } | Obtient le format de fichier de cette Image. |
| [Size](../../aspose.drawing/image/size/) { get; } | Obtient la largeur et la hauteur, en pixels, de cette image. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Obtient ou définit un objet qui fournit des données supplémentaires sur l'image. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Obtient la résolution verticale, en pixels par pouce, de cette Image. |
| override [Width](../../aspose.drawing/bitmap/width/) { get; } | Obtient la largeur, en pixels, de ce Bitmap. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | Crée une copie exacte de cette Image. |
| [Clone](../../aspose.drawing/bitmap/clone/#clone)(Rectangle, PixelFormat) | Crée une copie de la section de ce Bitmap définie par la structure Rectangle et avec une énumération PixelFormat spécifiée. |
| [Clone](../../aspose.drawing/bitmap/clone/#clone_1)(RectangleF, PixelFormat) | Crée une copie de la section de ce Bitmap définie avec une énumération PixelFormat spécifiée. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Libère toutes les ressources utilisées par cette Image. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Obtient les limites de l'image dans l'unité spécifiée. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Renvoie le nombre de trames de la dimension spécifiée. |
| [GetPixel](../../aspose.drawing/bitmap/getpixel/)(int, int) | Obtient la couleur du pixel spécifié dans ce Bitmap. |
| override [GetPropertyItem](../../aspose.drawing/bitmap/getpropertyitem/)(int) | Obtient l'élément de propriété spécifié de cette Image. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Renvoie une miniature pour cette Image. |
| [LockBits](../../aspose.drawing/bitmap/lockbits/)(Rectangle, ImageLockMode, PixelFormat) | Verrouille un Bitmap dans la mémoire système. |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent)() | Rend la couleur spécifiée transparente pour ce Bitmap. |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent_1)(Color) | Rend la couleur spécifiée transparente pour ce Bitmap. |
| [ReadArgb32Pixels](../../aspose.drawing/bitmap/readargb32pixels/)(int[]) | Lit les pixels du bitmap au format ARGB32 dans le tableau fourni. |
| override [RemovePropertyItem](../../aspose.drawing/bitmap/removepropertyitem/)(int) | Supprime l'élément de propriété spécifié de cette Image. |
| override [RotateFlip](../../aspose.drawing/bitmap/rotateflip/)(RotateFlipType) | Cette méthode fait pivoter, retourne, ou fait pivoter et retourne l'Image. |
| [Save](../../aspose.drawing/image/save/)(string) | Enregistre cette Image dans le fichier ou le flux spécifié. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | Enregistre cette image dans le flux spécifié au format spécifié. |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | Enregistre cette Image dans le fichier spécifié au format spécifié. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Enregistre cette image dans le flux spécifié, avec l'encodeur spécifié et les paramètres de l'encodeur d'image. |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Enregistre cette Image dans le fichier spécifié, avec l'encodeur spécifié et les paramètres de l'encodeur d'image. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | Ajoute une trame au fichier ou au flux spécifié lors d'un appel précédent à l'une des méthodes Image.Save(...). Utilisez cette méthode pour enregistrer des trames sélectionnées d'une image à plusieurs trames vers une autre image à plusieurs trames. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | Ajoute une trame au fichier ou au flux spécifié lors d'un appel précédent à l'une des méthodes Image.Save(...). |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Sélectionne la trame spécifiée par la dimension et l'index. |
| [SetPixel](../../aspose.drawing/bitmap/setpixel/)(int, int, Color) | Définit la couleur du pixel spécifié dans ce Bitmap. |
| override [SetPropertyItem](../../aspose.drawing/bitmap/setpropertyitem/)(PropertyItem) | Stocke un élément de propriété (métadonnée) dans cette Image. |
| [SetResolution](../../aspose.drawing/bitmap/setresolution/)(float, float) | Définit la résolution de ce Bitmap. |
| [UnlockBits](../../aspose.drawing/bitmap/unlockbits/)(BitmapData) | Déverrouille ce Bitmap de la mémoire système. |
| [WriteArgb32Pixels](../../aspose.drawing/bitmap/writeargb32pixels/)(int[]) | Écrit des pixels dans le bitmap. |

### Voir aussi

* class [Image](../image/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


