---
title: "Énumération EncoderValue"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Énumération Aspose.Drawing.Imaging.EncoderValue. Utilisée pour spécifier la valeur du paramètre transmise à un encodeur d'image JPEG ou TIFF lors de l'utilisation des méthodes EncoderParameters ou EncoderParameters."
type: docs
weight: 690
url: /fr/net/aspose.drawing.imaging/encodervalue/
---
## EncoderValue enumeration

Utilisé pour spécifier la valeur du paramètre transmise à un encodeur d'image JPEG ou TIFF lors de l'utilisation des méthodes EncoderParameters) ou EncoderParameters).

```csharp
public enum EncoderValue
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| ColorTypeCMYK | `0` | Non utilisé dans la version 1.0 de GDI+. |
| ColorTypeYCCK | `1` | Non utilisé dans la version 1.0 de GDI+. |
| CompressionLZW | `2` | Spécifie le schéma de compression LZW. Peut être transmis à l'encodeur TIFF comme paramètre appartenant à la catégorie Compression. |
| CompressionCCITT3 | `3` | Spécifie le schéma de compression CCITT3. Peut être transmis à l'encodeur TIFF comme paramètre appartenant à la catégorie compression. |
| CompressionCCITT4 | `4` | Spécifie le schéma de compression CCITT4. Peut être transmis à l'encodeur TIFF comme paramètre appartenant à la catégorie compression. |
| CompressionRle | `5` | Spécifie le schéma de compression RLE. Peut être transmis à l'encodeur TIFF comme paramètre appartenant à la catégorie compression. |
| CompressionNone | `6` | Spécifie aucune compression. Peut être transmis à l'encodeur TIFF comme paramètre appartenant à la catégorie compression. |
| ScanMethodInterlaced | `7` | Non utilisé dans la version 1.0 de GDI+. |
| ScanMethodNonInterlaced | `8` | Non utilisé dans la version 1.0 de GDI+. |
| VersionGif87 | `9` | Non utilisé dans la version 1.0 de GDI+. |
| VersionGif89 | `10` | Non utilisé dans la version 1.0 de GDI+. |
| RenderProgressive | `11` | Non utilisé dans la version 1.0 de GDI+. |
| RenderNonProgressive | `12` | Non utilisé dans la version 1.0 de GDI+. |
| TransformRotate90 | `13` | Spécifie que l'image doit être pivotée de 90 degrés dans le sens des aiguilles d'une montre autour de son centre. Peut être transmis à l'encodeur JPEG comme paramètre appartenant à la catégorie transformation. |
| TransformRotate180 | `14` | Spécifie que l'image doit être pivotée de 180 degrés autour de son centre. Peut être transmis à l'encodeur JPEG comme paramètre appartenant à la catégorie transformation. |
| TransformRotate270 | `15` | Spécifie que l'image doit être pivotée de 270 degrés dans le sens des aiguilles d'une montre autour de son centre. Peut être transmis à l'encodeur JPEG comme paramètre appartenant à la catégorie transformation. |
| TransformFlipHorizontal | `16` | Spécifie que l'image doit être retournée horizontalement (par rapport à l'axe vertical). Peut être transmis à l'encodeur JPEG comme paramètre appartenant à la catégorie transformation. |
| TransformFlipVertical | `17` | Spécifie que l'image doit être retournée verticalement (par rapport à l'axe horizontal). Peut être transmis à l'encodeur JPEG comme paramètre appartenant à la catégorie transformation. |
| MultiFrame | `18` | Spécifie que l'image possède plus d'une trame (page). Peut être transmis à l'encodeur TIFF comme paramètre appartenant à la catégorie save flag. |
| LastFrame | `19` | Spécifie la dernière trame d'une image multi-trames. Peut être transmis à l'encodeur TIFF comme paramètre appartenant à la catégorie save flag. |
| Flush | `20` | Spécifie qu'un fichier ou flux multi-trames doit être fermé. Peut être transmis à l'encodeur TIFF comme paramètre appartenant à la catégorie save flag. |
| FrameDimensionTime | `21` | Non utilisé dans la version 1.0 de GDI+. |
| FrameDimensionResolution | `22` | Non utilisé dans la version 1.0 de GDI+. |
| FrameDimensionPage | `23` | Spécifie qu'une trame doit être ajoutée à la dimension de page d'une image. Peut être transmis à l'encodeur TIFF comme paramètre appartenant à la catégorie save flag. |

### Voir aussi

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


