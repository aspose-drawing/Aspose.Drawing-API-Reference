---
title: "System.Drawing.Imaging"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Il namespace Imaging fornisce funzionalità avanzate di imaging GDI. Le funzionalità grafiche di base sono fornite dal namespace Drawing."
type: docs
weight: 40
url: /it/net/system.drawing.imaging/
---
Lo spazio dei nomi Imaging fornisce funzionalità di imaging avanzate di GDI+. Le funzionalità grafiche di base sono fornite dallo spazio dei nomi Drawing.

## Classi

| Classe | Descrizione |
| --- | --- |
| [BitmapData](./bitmapdata/) | Specifica gli attributi di un'immagine bitmap. La classe BitmapData è utilizzata dai metodi LockBits e UnlockBits della classe Bitmap. Non ereditabile. |
| [ColorMap](./colormap/) | Definisce una mappa per la conversione dei colori. Diversi metodi della classe ImageAttributes regolano i colori dell'immagine utilizzando una tabella di rimappatura dei colori, che è un array di strutture ColorMap. Non ereditabile. |
| [ColorMatrix](./colormatrix/) | Definisce una matrice 5 x 5 che contiene le coordinate per lo spazio RGBA. Diversi metodi della classe ImageAttributes regolano i colori dell'immagine utilizzando una matrice dei colori. Questa classe non può essere ereditata. |
| [ColorPalette](./colorpalette/) | Definisce un array di colori che compongono una tavolozza di colori. I colori sono ARGB a 32 bit. Non ereditabile. |
| [Encoder](./encoder/) | Un oggetto Encoder incapsula un identificatore univoco globale (GUID) che identifica la categoria di un parametro di codifica immagine. |
| [EncoderParameter](./encoderparameter/) | Utilizzato per passare un valore, o un array di valori, a un encoder di immagine. |
| [EncoderParameters](./encoderparameters/) | Incapsula un array di oggetti EncoderParameter. |
| [FrameDimension](./framedimension/) | Fornisce proprietà che ottengono le dimensioni del fotogramma di un'immagine. Non ereditabile. |
| [ImageAttributes](./imageattributes/) | Contiene informazioni su come i colori bitmap e metafile vengono manipolati durante il rendering. |
| [ImageCodecInfo](./imagecodecinfo/) | La classe ImageCodecInfo fornisce i membri di archiviazione necessari e i metodi per recuperare tutte le informazioni pertinenti sugli encoder e decoder di immagine installati (chiamati codec). Non ereditabile. |
| [ImageFormat](./imageformat/) | Specifica il formato file dell'immagine. Non ereditabile. |
| [Metafile](./metafile/) | Definisce un metafile grafico. Un metafile contiene record che descrivono una sequenza di operazioni grafiche che possono essere registrate (costruite) e riprodotte (visualizzate). Questa classe non è ereditabile. |
| [MetafileHeader](./metafileheader/) | Contiene gli attributi di un Metafile associato. Non ereditabile. |
| [MetaHeader](./metaheader/) | Contiene informazioni su un metafile in formato Windows (WMF). |
| [PlayRecordCallback](./playrecordcallback/) | Questo delegato non è utilizzato. Per un esempio di enumerazione dei record di un metafile, vedere [`EnumerateMetafile`](../system.drawing/graphics/enumeratemetafile/). |
| [PropertyItem](./propertyitem/) | Incapsula una proprietà di metadati da includere in un file immagine. Non ereditabile. |
| [WmfPlaceableFileHeader](./wmfplaceablefileheader/) | Definisce un metafile posizionabile. Non ereditabile. |
## Enumerazione

| Enumerazione | Descrizione |
| --- | --- |
| [ColorAdjustType](./coloradjusttype/) | Specifica quali oggetti GDI+ utilizzano le informazioni di regolazione del colore. |
| [ColorChannelFlag](./colorchannelflag/) | Specifica i singoli canali nello spazio colore CMYK (ciano, magenta, giallo, nero). Questa enumerazione è utilizzata dai metodi [`SetOutputChannel`](../system.drawing.imaging/imageattributes/setoutputchannel/). |
| [ColorMatrixFlag](./colormatrixflag/) | Specifica i tipi di immagini e colori che saranno influenzati dalle impostazioni di regolazione del colore e della scala di grigi di un ImageAttributes. |
| [EmfPlusRecordType](./emfplusrecordtype/) | Specifica i metodi disponibili per l'uso con un metafile per leggere e scrivere comandi grafici. |
| [EmfType](./emftype/) | Specifica la natura dei record che vengono inseriti in un file Enhanced Metafile (EMF). Questa enumerazione è usata da diversi costruttori nella classe Metafile. |
| [EncoderValue](./encodervalue/) | Usato per specificare il valore del parametro passato a un codificatore di immagine JPEG o TIFF quando si usano i metodi EncoderParameters) o EncoderParameters). |
| [ImageFlags](./imageflags/) | Specifica gli attributi dei dati pixel contenuti in un [`Image`](../system.drawing/image/) oggetto. La proprietà Flags restituisce un membro di questa enumerazione. Questa enumerazione ha un attributo FlagsAttribute che consente una combinazione bitwise dei suoi valori membro. |
| [ImageLockMode](./imagelockmode/) | Specifica i flag che vengono passati al parametro flags del metodo [`LockBits`](../system.drawing/bitmap/lockbits/). Il metodo [`LockBits`](../system.drawing/bitmap/lockbits/) blocca una porzione di un'immagine in modo da poter leggere o scrivere i dati pixel. |
| [MetafileFrameUnit](./metafileframeunit/) | Specifica l'unità di misura per il rettangolo usato per dimensionare e posizionare un metafile. Questo è specificato durante la creazione dell'oggetto Metafile. |
| [MetafileType](./metafiletype/) | Specifica i tipi di metafile. |
| [PixelFormat](./pixelformat/) | Specifica il formato dei dati di colore per ogni pixel nell'immagine. |


