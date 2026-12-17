---
title: "Aspose.Drawing.Imaging"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: 
type: docs
weight: 3
url: /fr/net/aspose.drawing.imaging/
---


## Classes

| Classe | Description |
| --- | --- |
| [BitmapData](./bitmapdata/) | Spécifie les attributs d'une image bitmap. La classe BitmapData est utilisée par les méthodes LockBits et UnlockBits de la classe Bitmap. Non héritable. |
| [ColorMap](./colormap/) | Définit une table de correspondance pour la conversion des couleurs. Plusieurs méthodes de la classe ImageAttributes ajustent les couleurs de l'image en utilisant une table de remappage des couleurs, qui est un tableau de structures ColorMap. Non héritable. |
| [ColorMatrix](./colormatrix/) | Définit une matrice 5 x 5 qui contient les coordonnées de l'espace RGBA. Plusieurs méthodes de la classe ImageAttributes ajustent les couleurs de l'image en utilisant une matrice de couleurs. Cette classe ne peut pas être héritée. |
| [ColorPalette](./colorpalette/) | Définit un tableau de couleurs qui composent une palette de couleurs. Les couleurs sont des couleurs ARGB 32 bits. Non héritable. |
| [Encoder](./encoder/) | Un objet Encoder encapsule un identifiant global unique (GUID) qui identifie la catégorie d'un paramètre d'encodeur d'image. |
| [EncoderParameter](./encoderparameter/) | Utilisé pour transmettre une valeur, ou un tableau de valeurs, à un encodeur d'image. |
| [EncoderParameters](./encoderparameters/) | Encapsule un tableau d'objets EncoderParameter. |
| [FrameDimension](./framedimension/) | Fournit des propriétés qui obtiennent les dimensions de trame d'une image. Non héritable. |
| [ImageAttributes](./imageattributes/) | Contient des informations sur la façon dont les couleurs des bitmap et des métafichiers sont manipulées lors du rendu. |
| [ImageCodecInfo](./imagecodecinfo/) | La classe ImageCodecInfo fournit les membres de stockage nécessaires et les méthodes pour récupérer toutes les informations pertinentes sur les encodeurs et décodeurs d'image installés (appelés codecs). Non héritable. |
| [ImageFormat](./imageformat/) | Spécifie le format de fichier de l'image. Non héritable. |
| [Metafile](./metafile/) | Définit un métafile graphique. Un métafile contient des enregistrements qui décrivent une séquence d'opérations graphiques pouvant être enregistrées (construites) et rejouées (affichées). Cette classe n'est pas héritable. |
| [MetafileHeader](./metafileheader/) | Contient les attributs d'un Metafile associé. Non héritable. |
| [MetaHeader](./metaheader/) | Contient des informations sur un métafile au format Windows (WMF). |
| [PlayRecordCallback](./playrecordcallback/) | Ce délégué n'est pas utilisé. Pour un exemple d'énumération des enregistrements d'un métafile, voir [`EnumerateMetafile`](../aspose.drawing/graphics/enumeratemetafile/). |
| [PropertyItem](./propertyitem/) | Encapsule une propriété de métadonnées à inclure dans un fichier image. Non héritable. |
| [WmfPlaceableFileHeader](./wmfplaceablefileheader/) | Définit un métafile placable. Non héritable. |
## Énumération

| Énumération | Description |
| --- | --- |
| [ColorAdjustType](./coloradjusttype/) | Spécifie quels objets GDI+ utilisent les informations d'ajustement des couleurs. |
| [ColorChannelFlag](./colorchannelflag/) | Spécifie les canaux individuels dans l'espace colorimétrique CMYK (cyan, magenta, jaune, noir). Cette énumération est utilisée par les méthodes [`SetOutputChannel`](../aspose.drawing.imaging/imageattributes/setoutputchannel/). |
| [ColorMatrixFlag](./colormatrixflag/) | Spécifie les types d'images et de couleurs qui seront affectés par les paramètres d'ajustement des couleurs et du niveau de gris d'un ImageAttributes. |
| [EmfPlusRecordType](./emfplusrecordtype/) | Spécifie les méthodes disponibles pour l'utilisation avec un métafile afin de lire et d'écrire des commandes graphiques. |
| [EmfType](./emftype/) | Spécifie la nature des enregistrements qui sont placés dans un fichier Metafile amélioré (EMF). Cette énumération est utilisée par plusieurs constructeurs de la classe Metafile. |
| [EncoderValue](./encodervalue/) | Utilisé pour spécifier la valeur du paramètre transmise à un encodeur d'image JPEG ou TIFF lors de l'utilisation des méthodes EncoderParameters) ou EncoderParameters). |
| [ImageFlags](./imageflags/) | Spécifie les attributs des données de pixel contenues dans un objet [`Image`](../aspose.drawing/image/). La propriété Flags renvoie un membre de cette énumération. Cette énumération possède un attribut FlagsAttribute qui permet une combinaison bit à bit de ses valeurs membres. |
| [ImageLockMode](./imagelockmode/) | Spécifie les indicateurs qui sont transmis au paramètre flags de la méthode [`LockBits`](../aspose.drawing/bitmap/lockbits/). La méthode [`LockBits`](../aspose.drawing/bitmap/lockbits/) verrouille une partie d'une image afin que vous puissiez lire ou écrire les données de pixel. |
| [MetafileFrameUnit](./metafileframeunit/) | Spécifie l'unité de mesure du rectangle utilisé pour dimensionner et positionner un métafichier. Cela est spécifié lors de la création de l'objet Metafile. |
| [MetafileType](./metafiletype/) | Spécifie les types de métafichiers. |
| [PixelFormat](./pixelformat/) | Spécifie le format des données de couleur pour chaque pixel de l'image. |


