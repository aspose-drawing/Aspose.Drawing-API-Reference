---
title: "Classe Metafile"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Classe System.Drawing.Imaging.Metafile. Definisce un metafile grafico. Un metafile contiene record che descrivono una sequenza di operazioni grafiche che possono essere registrate, costruite e riprodotte visualizzate. Questa classe non è ereditabile."
type: docs
weight: 790
url: /it/net/system.drawing.imaging/metafile/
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
| [Metafile](metafile/#constructor)(IntPtr, bool) | Inizializza una nuova istanza della classe `Metafile` dall'handle specificato. |
| [Metafile](metafile/#constructor_1)(IntPtr, EmfType) | Inizializza una nuova istanza della classe `Metafile` dall'handle specificato a un contesto dispositivo e da un'enumerazione EmfType che specifica il formato del Metafile. |
| [Metafile](metafile/#constructor_3)(Stream, IntPtr) | Inizializza una nuova istanza della classe `Metafile` dal flusso di dati specificato e da un handle Windows a un contesto dispositivo. /&gt;. |
| [Metafile](metafile/#constructor_7)(string, IntPtr) | Inizializza una nuova istanza della classe `Metafile` dal nome file specificato. |
| [Metafile](metafile/#constructor_4)(Stream, IntPtr, EmfType) | Inizializza una nuova istanza della classe `Metafile` dal flusso di dati specificato, da un handle Windows a un contesto dispositivo e da un'enumerazione EmfType che specifica il formato del Metafile. |
| [Metafile](metafile/#constructor_5)(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) | Inizializza una nuova istanza della classe `Metafile` dal flusso di dati specificato, da un handle Windows a un contesto dispositivo e da un'enumerazione EmfType che specifica il formato del Metafile. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Flags](../../system.drawing/image/flags/) { get; } | Ottiene l'intero che rappresenta una combinazione bitwise di [`ImageFlags`](../imageflags/) per questa Immagine. |
| override [FrameDimensionsList](../../system.drawing.imaging/metafile/framedimensionslist/) { get; } | Restituisce un array di GUID che rappresentano le dimensioni dei fotogrammi all'interno di questa Image. |
| override [Height](../../system.drawing.imaging/metafile/height/) { get; } | Ottiene l'altezza, in pixel, di questo Metafile. |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | Restituisce la risoluzione orizzontale, in pixel per pollice, di questa Image. |
| override [Palette](../../system.drawing.imaging/metafile/palette/) { get; set; } | Restituisce o imposta la tavolozza dei colori usata per questa Image. |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | Restituisce la larghezza e l'altezza di questa immagine. |
| override [PixelFormat](../../system.drawing.imaging/metafile/pixelformat/) { get; } | Restituisce il formato pixel per questa Image. |
| override [PropertyIdList](../../system.drawing.imaging/metafile/propertyidlist/) { get; } | Restituisce gli ID degli elementi di proprietà memorizzati in questa Image. |
| override [PropertyItems](../../system.drawing.imaging/metafile/propertyitems/) { get; } | Restituisce tutti gli elementi di proprietà (pezzi di metadati) memorizzati in questa Image. |
| override [RawFormat](../../system.drawing.imaging/metafile/rawformat/) { get; } | Restituisce il formato file di questa Image. |
| [Size](../../system.drawing/image/size/) { get; } | Restituisce la larghezza e l'altezza, in pixel, di questa immagine. |
| [Tag](../../system.drawing/image/tag/) { get; set; } | Restituisce o imposta un oggetto che fornisce dati aggiuntivi sull'immagine. |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | Restituisce la risoluzione verticale, in pixel per pollice, di questa Image. |
| override [Width](../../system.drawing.imaging/metafile/width/) { get; } | Ottiene la larghezza, in pixel, di questo Metafile. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Clone](../../system.drawing/image/clone/)() | Crea una copia esatta di questa Image. |
| virtual [Dispose](../../system.drawing/image/dispose/)() | Rilascia tutte le risorse utilizzate da questa Image. |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | Ottiene i limiti dell'immagine nell'unità specificata. |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | Restituisce il numero di fotogrammi della dimensione specificata. |
| [GetHenhmetafile](../../system.drawing.imaging/metafile/gethenhmetafile/)() | Restituisce un handle Windows a un Metafile avanzato. |
| [GetMetafileHeader](../../system.drawing.imaging/metafile/getmetafileheader/)() | Restituisce il MetafileHeader associato a questo Metafile. |
| override [GetPropertyItem](../../system.drawing.imaging/metafile/getpropertyitem/)(int) | Ottiene l'elemento di proprietà specificato da questa Image. |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Restituisce una miniatura per questa Image. |
| [PlayRecord](../../system.drawing.imaging/metafile/playrecord/)(EmfPlusRecordType, int, int, byte[]) | Esegue un record metafile individuale. |
| override [RemovePropertyItem](../../system.drawing.imaging/metafile/removepropertyitem/)(int) | Rimuove l'elemento di proprietà specificato da questa Image. |
| override [RotateFlip](../../system.drawing.imaging/metafile/rotateflip/)(RotateFlipType) | Questo metodo ruota, capovolge o ruota e capovolge l'Image. |
| [Save](../../system.drawing/image/save/)(string) | Salva questa Image nel file o nello stream specificato. |
| [Save](../../system.drawing/image/save/)(Stream, ImageFormat) | Salva questa immagine nello stream specificato nel formato specificato. |
| [Save](../../system.drawing/image/save/)(string, ImageFormat) | Salva questa Image nel file specificato nel formato specificato. |
| [Save](../../system.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Salva questa immagine nello stream specificato, con l'encoder specificato e i parametri dell'encoder immagine. |
| [Save](../../system.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Salva questa Image nel file specificato, con l'encoder specificato e i parametri dell'encoder immagine. |
| [SaveAdd](../../system.drawing/image/saveadd/)(EncoderParameters) | Aggiunge un fotogramma al file o allo stream specificato in una chiamata precedente a uno dei metodi Image.Save(...). Usa questo metodo per salvare i fotogrammi selezionati da un'immagine a più fotogrammi a un'altra immagine a più fotogrammi. |
| [SaveAdd](../../system.drawing/image/saveadd/)(Image, EncoderParameters) | Aggiunge un fotogramma al file o allo stream specificato in una chiamata precedente a uno dei metodi Image.Save(...). |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | Seleziona il fotogramma specificato dalla dimensione e dall'indice. |
| override [SetPropertyItem](../../system.drawing.imaging/metafile/setpropertyitem/)(PropertyItem) | Memorizza un elemento di proprietà (pezzo di metadati) in questa Image. |
| static [GetMetafileHeader](../../system.drawing.imaging/metafile/getmetafileheader/#getmetafileheader)(Stream) | Restituisce il MetafileHeader associato al Metafile specificato. |
| static [GetMetafileHeader](../../system.drawing.imaging/metafile/getmetafileheader/#getmetafileheader_1)(string) | Restituisce il MetafileHeader associato al Metafile specificato. |

### Vedi anche

* class [Image](../../system.drawing/image/)
* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


