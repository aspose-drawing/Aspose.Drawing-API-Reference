---
title: "Classe Image"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Aspose.Drawing.Image class. Una classe base astratta che fornisce funzionalità per le classi derivate Bitmap e Metafile"
type: docs
weight: 550
url: /it/net/aspose.drawing/image/
---
## Image class

Una classe base astratta che fornisce funzionalità per le classi derivate da Bitmap e Metafile.

```csharp
public abstract class Image : IDisposable
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Image](image/)() | Inizializza una nuova istanza della classe `Image`. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Ottiene l'intero che rappresenta una combinazione bitwise di [`ImageFlags`](../../aspose.drawing.imaging/imageflags/) per questa Image. |
| abstract [FrameDimensionsList](../../aspose.drawing/image/framedimensionslist/) { get; } | Restituisce un array di GUID che rappresentano le dimensioni dei fotogrammi all'interno di questa Image. |
| abstract [Height](../../aspose.drawing/image/height/) { get; } | Restituisce l'altezza, in pixel, di questa Image. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Restituisce la risoluzione orizzontale, in pixel per pollice, di questa Image. |
| abstract [Palette](../../aspose.drawing/image/palette/) { get; set; } | Restituisce o imposta la tavolozza dei colori usata per questa Image. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Restituisce la larghezza e l'altezza di questa immagine. |
| abstract [PixelFormat](../../aspose.drawing/image/pixelformat/) { get; } | Restituisce il formato pixel per questa Image. |
| abstract [PropertyIdList](../../aspose.drawing/image/propertyidlist/) { get; } | Restituisce gli ID degli elementi di proprietà memorizzati in questa Image. |
| abstract [PropertyItems](../../aspose.drawing/image/propertyitems/) { get; } | Restituisce tutti gli elementi di proprietà (pezzi di metadati) memorizzati in questa Image. |
| abstract [RawFormat](../../aspose.drawing/image/rawformat/) { get; } | Restituisce il formato file di questa Image. |
| [Size](../../aspose.drawing/image/size/) { get; } | Restituisce la larghezza e l'altezza, in pixel, di questa immagine. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Restituisce o imposta un oggetto che fornisce dati aggiuntivi sull'immagine. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Restituisce la risoluzione verticale, in pixel per pollice, di questa Image. |
| abstract [Width](../../aspose.drawing/image/width/) { get; } | Restituisce la larghezza, in pixel, di questa Image. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [FromFile](../../aspose.drawing/image/fromfile/)(string) | Crea un'Image dal file specificato. |
| static [FromStream](../../aspose.drawing/image/fromstream/#fromstream)(Stream) | Crea un'Image dallo stream di dati specificato. |
| static [FromStream](../../aspose.drawing/image/fromstream/#fromstream_1)(Stream, bool) | Crea un'Image dallo stream di dati specificato, opzionalmente utilizzando le informazioni di gestione del colore incorporate in quello stream. |
| [Clone](../../aspose.drawing/image/clone/)() | Crea una copia esatta di questa Image. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Rilascia tutte le risorse utilizzate da questa Image. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Ottiene i limiti dell'immagine nell'unità specificata. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Restituisce il numero di fotogrammi della dimensione specificata. |
| abstract [GetPropertyItem](../../aspose.drawing/image/getpropertyitem/)(int) | Ottiene l'elemento di proprietà specificato da questa Image. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Restituisce una miniatura per questa Image. |
| abstract [RemovePropertyItem](../../aspose.drawing/image/removepropertyitem/)(int) | Rimuove l'elemento di proprietà specificato da questa Image. |
| abstract [RotateFlip](../../aspose.drawing/image/rotateflip/)(RotateFlipType) | Questo metodo ruota, capovolge o ruota e capovolge l'Image. |
| [Save](../../aspose.drawing/image/save/#save_2)(string) | Salva questa Image nel file o nello stream specificato. |
| [Save](../../aspose.drawing/image/save/#save_1)(Stream, ImageFormat) | Salva questa immagine nello stream specificato nel formato specificato. |
| [Save](../../aspose.drawing/image/save/#save_4)(string, ImageFormat) | Salva questa Image nel file specificato nel formato specificato. |
| [Save](../../aspose.drawing/image/save/#save)(Stream, ImageCodecInfo, EncoderParameters) | Salva questa immagine nello stream specificato, con l'encoder specificato e i parametri dell'encoder immagine. |
| [Save](../../aspose.drawing/image/save/#save_3)(string, ImageCodecInfo, EncoderParameters) | Salva questa Image nel file specificato, con l'encoder specificato e i parametri dell'encoder immagine. |
| [SaveAdd](../../aspose.drawing/image/saveadd/#saveadd_1)(EncoderParameters) | Aggiunge un fotogramma al file o allo stream specificato in una chiamata precedente a uno dei metodi Image.Save(...). Usa questo metodo per salvare i fotogrammi selezionati da un'immagine a più fotogrammi a un'altra immagine a più fotogrammi. |
| [SaveAdd](../../aspose.drawing/image/saveadd/#saveadd)(Image, EncoderParameters) | Aggiunge un fotogramma al file o allo stream specificato in una chiamata precedente a uno dei metodi Image.Save(...). |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Seleziona il fotogramma specificato dalla dimensione e dall'indice. |
| abstract [SetPropertyItem](../../aspose.drawing/image/setpropertyitem/)(PropertyItem) | Memorizza un elemento di proprietà (pezzo di metadati) in questa Image. |
| static [FromHbitmap](../../aspose.drawing/image/fromhbitmap/)(IntPtr) | Crea un Bitmap da un handle a un bitmap GDI. |
| static [GetPixelFormatSize](../../aspose.drawing/image/getpixelformatsize/)(PixelFormat) | Restituisce la profondità di colore, in numero di bit per pixel, del formato pixel specificato. |
| static [IsAlphaPixelFormat](../../aspose.drawing/image/isalphapixelformat/)(PixelFormat) | Restituisce un valore che indica se il formato pixel per questa Image contiene informazioni alfa. |

## Altri membri

| Nome | Descrizione |
| --- | --- |
| delegate [GetThumbnailImageAbort](../../aspose.drawing/image.getthumbnailimageabort) | Fornisce un metodo di callback per determinare quando il metodo [`GetThumbnailImage`](./getthumbnailimage/) dovrebbe annullare prematuramente l'esecuzione. |

### Vedi anche

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


