---
title: "Classe Bitmap"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Classe Aspose.Drawing.Bitmap. Incapsula una bitmap composta dai dati dei pixel per un'immagine grafica e dalle sue proprietà. Una Bitmap è un oggetto usato per lavorare con immagini definite dai dati dei pixel."
type: docs
weight: 10
url: /it/net/aspose.drawing/bitmap/
---
## Bitmap class

Incapsula una bitmap, che consiste nei dati dei pixel per un'immagine grafica e nei suoi attributi. Un `Bitmap` è un oggetto usato per lavorare con immagini definite dai dati dei pixel.

```csharp
public class Bitmap : Image
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Bitmap](bitmap/#constructor)(Image) | Inizializza una nuova istanza della classe `Bitmap` dall'immagine esistente specificata. |
| [Bitmap](bitmap/#constructor_6)(Stream) | Inizializza una nuova istanza della classe `Bitmap` dal flusso di dati specificato. |
| [Bitmap](bitmap/#constructor_8)(string) | Inizializza una nuova istanza della classe `Bitmap` dal file specificato. |
| [Bitmap](bitmap/#constructor_1)(Image, Size) | Inizializza una nuova istanza della classe `Bitmap` dall'immagine esistente specificata, ridimensionata alla dimensione specificata. |
| [Bitmap](bitmap/#constructor_3)(int, int) | Inizializza una nuova istanza della classe `Bitmap` con la dimensione specificata. |
| [Bitmap](bitmap/#constructor_7)(Stream, bool) | Inizializza una nuova istanza della classe `Bitmap` dal flusso di dati specificato. |
| [Bitmap](bitmap/#constructor_9)(string, bool) | Inizializza una nuova istanza della classe `Bitmap` dal file specificato. |
| [Bitmap](bitmap/#constructor_2)(Image, int, int) | Inizializza una nuova istanza della classe `Bitmap` dall'immagine esistente specificata, ridimensionata alla dimensione specificata. |
| [Bitmap](bitmap/#constructor_4)(int, int, PixelFormat) | Inizializza una nuova istanza della classe `Bitmap` con la dimensione e il formato specificati. |
| [Bitmap](bitmap/#constructor_5)(int, int, int, PixelFormat, int[]) | Inizializza una nuova istanza della classe `Bitmap` con la dimensione e i dati dei pixel specificati. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Ottiene l'intero che rappresenta una combinazione bitwise di [`ImageFlags`](../../aspose.drawing.imaging/imageflags/) per questa Image. |
| override [FrameDimensionsList](../../aspose.drawing/bitmap/framedimensionslist/) { get; } | Restituisce un array di GUID che rappresentano le dimensioni dei fotogrammi all'interno di questa Image. |
| override [Height](../../aspose.drawing/bitmap/height/) { get; } | Restituisce l'altezza, in pixel, di questa Bitmap. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Restituisce la risoluzione orizzontale, in pixel per pollice, di questa Image. |
| override [Palette](../../aspose.drawing/bitmap/palette/) { get; set; } | Restituisce o imposta la tavolozza dei colori usata per questa Image. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Restituisce la larghezza e l'altezza di questa immagine. |
| override [PixelFormat](../../aspose.drawing/bitmap/pixelformat/) { get; } | Restituisce il formato pixel per questa Image. |
| override [PropertyIdList](../../aspose.drawing/bitmap/propertyidlist/) { get; } | Restituisce gli ID degli elementi di proprietà memorizzati in questa Image. |
| override [PropertyItems](../../aspose.drawing/bitmap/propertyitems/) { get; } | Restituisce tutti gli elementi di proprietà (pezzi di metadati) memorizzati in questa Image. |
| override [RawFormat](../../aspose.drawing/bitmap/rawformat/) { get; } | Restituisce il formato file di questa Image. |
| [Size](../../aspose.drawing/image/size/) { get; } | Restituisce la larghezza e l'altezza, in pixel, di questa immagine. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Restituisce o imposta un oggetto che fornisce dati aggiuntivi sull'immagine. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Restituisce la risoluzione verticale, in pixel per pollice, di questa Image. |
| override [Width](../../aspose.drawing/bitmap/width/) { get; } | Restituisce la larghezza, in pixel, di questa Bitmap. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | Crea una copia esatta di questa Image. |
| [Clone](../../aspose.drawing/bitmap/clone/#clone)(Rectangle, PixelFormat) | Crea una copia della sezione di questa Bitmap definita dalla struttura Rectangle e con una enumerazione PixelFormat specificata. |
| [Clone](../../aspose.drawing/bitmap/clone/#clone_1)(RectangleF, PixelFormat) | Crea una copia della sezione di questa Bitmap definita con una enumerazione PixelFormat specificata. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Rilascia tutte le risorse utilizzate da questa Image. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Ottiene i limiti dell'immagine nell'unità specificata. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Restituisce il numero di fotogrammi della dimensione specificata. |
| [GetPixel](../../aspose.drawing/bitmap/getpixel/)(int, int) | Restituisce il colore del pixel specificato in questa Bitmap. |
| override [GetPropertyItem](../../aspose.drawing/bitmap/getpropertyitem/)(int) | Ottiene l'elemento di proprietà specificato da questa Image. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Restituisce una miniatura per questa Image. |
| [LockBits](../../aspose.drawing/bitmap/lockbits/)(Rectangle, ImageLockMode, PixelFormat) | Blocca una Bitmap nella memoria di sistema. |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent)() | Rende trasparente il colore specificato per questa Bitmap. |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent_1)(Color) | Rende trasparente il colore specificato per questa Bitmap. |
| [ReadArgb32Pixels](../../aspose.drawing/bitmap/readargb32pixels/)(int[]) | Legge i pixel della bitmap in formato ARGB32 in un array fornito. |
| override [RemovePropertyItem](../../aspose.drawing/bitmap/removepropertyitem/)(int) | Rimuove l'elemento di proprietà specificato da questa Image. |
| override [RotateFlip](../../aspose.drawing/bitmap/rotateflip/)(RotateFlipType) | Questo metodo ruota, capovolge o ruota e capovolge l'Image. |
| [Save](../../aspose.drawing/image/save/)(string) | Salva questa Image nel file o nello stream specificato. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | Salva questa immagine nello stream specificato nel formato specificato. |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | Salva questa Image nel file specificato nel formato specificato. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Salva questa immagine nello stream specificato, con l'encoder specificato e i parametri dell'encoder immagine. |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Salva questa Image nel file specificato, con l'encoder specificato e i parametri dell'encoder immagine. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | Aggiunge un fotogramma al file o allo stream specificato in una chiamata precedente a uno dei metodi Image.Save(...). Usa questo metodo per salvare i fotogrammi selezionati da un'immagine a più fotogrammi a un'altra immagine a più fotogrammi. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | Aggiunge un fotogramma al file o allo stream specificato in una chiamata precedente a uno dei metodi Image.Save(...). |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Seleziona il fotogramma specificato dalla dimensione e dall'indice. |
| [SetPixel](../../aspose.drawing/bitmap/setpixel/)(int, int, Color) | Imposta il colore del pixel specificato in questa Bitmap. |
| override [SetPropertyItem](../../aspose.drawing/bitmap/setpropertyitem/)(PropertyItem) | Memorizza un elemento di proprietà (pezzo di metadati) in questa Image. |
| [SetResolution](../../aspose.drawing/bitmap/setresolution/)(float, float) | Imposta la risoluzione per questa Bitmap. |
| [UnlockBits](../../aspose.drawing/bitmap/unlockbits/)(BitmapData) | Sblocca questa Bitmap dalla memoria di sistema. |
| [WriteArgb32Pixels](../../aspose.drawing/bitmap/writeargb32pixels/)(int[]) | Scrive i pixel nella bitmap. |

### Vedi anche

* class [Image](../image/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


