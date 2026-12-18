---
title: "Classe Metafile"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Aspose.Drawing.Imaging.Metafile class. Definisce un metafile grafico. Un metafile contiene record che descrivono una sequenza di operazioni grafiche che possono essere registrate, costruite e riprodotte visualizzate. Questa classe non è ereditabile"
type: docs
weight: 770
url: /it/net/aspose.drawing.imaging/metafile/
---
## Metafile class

Definisce un metafile grafico. Un metafile contiene record che descrivono una sequenza di operazioni grafiche che possono essere registrate (costruite) e riprodotte (visualizzate). Questa classe non è ereditabile.

```csharp
public sealed class Metafile : Image
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Metafile](metafile/#constructor_2)(Stream) | Inizializza una nuova istanza della classe `Metafile` dal flusso di dati specificato. |
| [Metafile](metafile/#constructor_6)(string) | Inizializza una nuova istanza della classe `Metafile` dal nome file specificato. |
| [Metafile](metafile/#constructor_1)(IntPtr, bool) | Inizializza una nuova istanza della classe `Metafile` dall'handle specificato. |
| [Metafile](metafile/#constructor)(IntPtr, EmfType) | Inizializza una nuova istanza della classe `Metafile` dall'handle specificato a un contesto dispositivo e da un'enumerazione EmfType che specifica il formato del Metafile. |
| [Metafile](metafile/#constructor_3)(Stream, IntPtr) | Inizializza una nuova istanza della classe `Metafile` dal flusso di dati specificato e da un handle Windows a un contesto dispositivo. /&gt;. |
| [Metafile](metafile/#constructor_7)(string, IntPtr) | Inizializza una nuova istanza della classe `Metafile` dal nome file specificato. |
| [Metafile](metafile/#constructor_4)(Stream, IntPtr, EmfType) | Inizializza una nuova istanza della classe `Metafile` dal flusso di dati specificato, da un handle Windows a un contesto dispositivo e da un'enumerazione EmfType che specifica il formato del Metafile. |
| [Metafile](metafile/#constructor_5)(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) | Inizializza una nuova istanza della classe `Metafile` dal flusso di dati specificato, da un handle Windows a un contesto dispositivo e da un'enumerazione EmfType che specifica il formato del Metafile. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Ottiene l'intero che rappresenta una combinazione bitwise di [`ImageFlags`](../imageflags/) per questa Immagine. |
| override [FrameDimensionsList](../../aspose.drawing.imaging/metafile/framedimensionslist/) { get; } | Restituisce un array di GUID che rappresentano le dimensioni dei fotogrammi all'interno di questa Image. |
| override [Height](../../aspose.drawing.imaging/metafile/height/) { get; } | Ottiene l'altezza, in pixel, di questo Metafile. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Restituisce la risoluzione orizzontale, in pixel per pollice, di questa Image. |
| override [Palette](../../aspose.drawing.imaging/metafile/palette/) { get; set; } | Restituisce o imposta la tavolozza dei colori usata per questa Image. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Restituisce la larghezza e l'altezza di questa immagine. |
| override [PixelFormat](../../aspose.drawing.imaging/metafile/pixelformat/) { get; } | Restituisce il formato pixel per questa Image. |
| override [PropertyIdList](../../aspose.drawing.imaging/metafile/propertyidlist/) { get; } | Restituisce gli ID degli elementi di proprietà memorizzati in questa Image. |
| override [PropertyItems](../../aspose.drawing.imaging/metafile/propertyitems/) { get; } | Restituisce tutti gli elementi di proprietà (pezzi di metadati) memorizzati in questa Image. |
| override [RawFormat](../../aspose.drawing.imaging/metafile/rawformat/) { get; } | Restituisce il formato file di questa Image. |
| [Size](../../aspose.drawing/image/size/) { get; } | Restituisce la larghezza e l'altezza, in pixel, di questa immagine. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Restituisce o imposta un oggetto che fornisce dati aggiuntivi sull'immagine. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Restituisce la risoluzione verticale, in pixel per pollice, di questa Image. |
| override [Width](../../aspose.drawing.imaging/metafile/width/) { get; } | Ottiene la larghezza, in pixel, di questo Metafile. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | Crea una copia esatta di questa Image. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Rilascia tutte le risorse utilizzate da questa Image. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Ottiene i limiti dell'immagine nell'unità specificata. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Restituisce il numero di fotogrammi della dimensione specificata. |
| [GetHenhmetafile](../../aspose.drawing.imaging/metafile/gethenhmetafile/)() | Restituisce un handle Windows a un Metafile avanzato. |
| [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/)() | Restituisce il MetafileHeader associato a questo Metafile. |
| override [GetPropertyItem](../../aspose.drawing.imaging/metafile/getpropertyitem/)(int) | Ottiene l'elemento di proprietà specificato da questa Image. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Restituisce una miniatura per questa Image. |
| [PlayRecord](../../aspose.drawing.imaging/metafile/playrecord/)(EmfPlusRecordType, int, int, byte[]) | Esegue un record metafile individuale. |
| override [RemovePropertyItem](../../aspose.drawing.imaging/metafile/removepropertyitem/)(int) | Rimuove l'elemento di proprietà specificato da questa Image. |
| override [RotateFlip](../../aspose.drawing.imaging/metafile/rotateflip/)(RotateFlipType) | Questo metodo ruota, capovolge o ruota e capovolge l'Image. |
| [Save](../../aspose.drawing/image/save/)(string) | Salva questa Image nel file o nello stream specificato. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | Salva questa immagine nello stream specificato nel formato specificato. |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | Salva questa Image nel file specificato nel formato specificato. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Salva questa immagine nello stream specificato, con l'encoder specificato e i parametri dell'encoder immagine. |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Salva questa Image nel file specificato, con l'encoder specificato e i parametri dell'encoder immagine. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | Aggiunge un fotogramma al file o allo stream specificato in una chiamata precedente a uno dei metodi Image.Save(...). Usa questo metodo per salvare i fotogrammi selezionati da un'immagine a più fotogrammi a un'altra immagine a più fotogrammi. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | Aggiunge un fotogramma al file o allo stream specificato in una chiamata precedente a uno dei metodi Image.Save(...). |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Seleziona il fotogramma specificato dalla dimensione e dall'indice. |
| override [SetPropertyItem](../../aspose.drawing.imaging/metafile/setpropertyitem/)(PropertyItem) | Memorizza un elemento di proprietà (pezzo di metadati) in questa Image. |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader)(Stream) | Restituisce il MetafileHeader associato al Metafile specificato. |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader_1)(string) | Restituisce il MetafileHeader associato al Metafile specificato. |

### Vedi anche

* class [Image](../../aspose.drawing/image/)
* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


