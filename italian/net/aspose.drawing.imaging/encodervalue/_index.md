---
title: "Enum EncoderValue"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Aspose.Drawing.Imaging.EncoderValue enum. Utilizzato per specificare il valore del parametro passato a un encoder di immagine JPEG o TIFF quando si usano i metodi EncoderParameters o EncoderParameters."
type: docs
weight: 690
url: /it/net/aspose.drawing.imaging/encodervalue/
---
## EncoderValue enumeration

Usato per specificare il valore del parametro passato a un codificatore di immagine JPEG o TIFF quando si usano i metodi EncoderParameters) o EncoderParameters).

```csharp
public enum EncoderValue
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| ColorTypeCMYK | `0` | Non utilizzato in GDI+ versione 1.0. |
| ColorTypeYCCK | `1` | Non utilizzato in GDI+ versione 1.0. |
| CompressionLZW | `2` | Specifica lo schema di compressione LZW. Può essere passato all'encoder TIFF come parametro appartenente alla categoria Compression. |
| CompressionCCITT3 | `3` | Specifica lo schema di compressione CCITT3. Può essere passato all'encoder TIFF come parametro appartenente alla categoria compression. |
| CompressionCCITT4 | `4` | Specifica lo schema di compressione CCITT4. Può essere passato all'encoder TIFF come parametro appartenente alla categoria compression. |
| CompressionRle | `5` | Specifica lo schema di compressione RLE. Può essere passato all'encoder TIFF come parametro appartenente alla categoria compression. |
| CompressionNone | `6` | Specifica nessuna compressione. Può essere passato all'encoder TIFF come parametro appartenente alla categoria compression. |
| ScanMethodInterlaced | `7` | Non utilizzato in GDI+ versione 1.0. |
| ScanMethodNonInterlaced | `8` | Non utilizzato in GDI+ versione 1.0. |
| VersionGif87 | `9` | Non utilizzato in GDI+ versione 1.0. |
| VersionGif89 | `10` | Non utilizzato in GDI+ versione 1.0. |
| RenderProgressive | `11` | Non utilizzato in GDI+ versione 1.0. |
| RenderNonProgressive | `12` | Non utilizzato in GDI+ versione 1.0. |
| TransformRotate90 | `13` | Specifica che l'immagine deve essere ruotata di 90 gradi in senso orario attorno al suo centro. Può essere passato all'encoder JPEG come parametro appartenente alla categoria transformation. |
| TransformRotate180 | `14` | Specifica che l'immagine deve essere ruotata di 180 gradi attorno al suo centro. Può essere passato all'encoder JPEG come parametro appartenente alla categoria transformation. |
| TransformRotate270 | `15` | Specifica che l'immagine deve essere ruotata di 270 gradi in senso orario attorno al suo centro. Può essere passato all'encoder JPEG come parametro appartenente alla categoria transformation. |
| TransformFlipHorizontal | `16` | Specifica che l'immagine deve essere capovolta orizzontalmente (rispetto all'asse verticale). Può essere passato all'encoder JPEG come parametro appartenente alla categoria transformation. |
| TransformFlipVertical | `17` | Specifica che l'immagine deve essere capovolta verticalmente (rispetto all'asse orizzontale). Può essere passato all'encoder JPEG come parametro appartenente alla categoria transformation. |
| MultiFrame | `18` | Specifica che l'immagine ha più di un fotogramma (pagina). Può essere passato all'encoder TIFF come parametro appartenente alla categoria save flag. |
| LastFrame | `19` | Specifica l'ultimo fotogramma in un'immagine a più fotogrammi. Può essere passato all'encoder TIFF come parametro appartenente alla categoria save flag. |
| Flush | `20` | Specifica che un file o stream a più fotogrammi deve essere chiuso. Può essere passato all'encoder TIFF come parametro appartenente alla categoria save flag. |
| FrameDimensionTime | `21` | Non utilizzato in GDI+ versione 1.0. |
| FrameDimensionResolution | `22` | Non utilizzato in GDI+ versione 1.0. |
| FrameDimensionPage | `23` | Specifica che un fotogramma deve essere aggiunto alla dimensione della pagina di un'immagine. Può essere passato all'encoder TIFF come parametro appartenente alla categoria save flag. |

### Vedi anche

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


