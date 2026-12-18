---
title: "Classe ImageAttributes"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Classe System.Drawing.Imaging.ImageAttributes. Contiene informazioni su come i colori dei bitmap e dei metafile vengono manipolati durante il rendering"
type: docs
weight: 730
url: /it/net/system.drawing.imaging/imageattributes/
---
## ImageAttributes class

Contiene informazioni su come i colori bitmap e metafile vengono manipolati durante il rendering.

```csharp
public sealed class ImageAttributes : ICloneable, IDisposable
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [ImageAttributes](imageattributes/)() | Il costruttore predefinito. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [ClearBrushRemapTable](../../system.drawing.imaging/imageattributes/clearbrushremaptable/)() | Cancella la tabella di rimappatura dei colori del pennello di questo oggetto ImageAttributes. |
| [ClearColorKey](../../system.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey)() | Cancella la chiave di colore (intervallo di trasparenza) per la categoria predefinita. |
| [ClearColorKey](../../system.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey_1)(ColorAdjustType) | Cancella la chiave di colore (intervallo di trasparenza) per una categoria specificata. |
| [ClearColorMatrix](../../system.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix)() | Cancella la matrice di regolazione del colore per la categoria predefinita. |
| [ClearColorMatrix](../../system.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix_1)(ColorAdjustType) | Cancella la matrice di regolazione del colore per una categoria specificata. |
| [ClearGamma](../../system.drawing.imaging/imageattributes/cleargamma/#cleargamma)() | Disabilita la correzione gamma per la categoria predefinita. |
| [ClearGamma](../../system.drawing.imaging/imageattributes/cleargamma/#cleargamma_1)(ColorAdjustType) | Disabilita la correzione gamma per una categoria specificata. |
| [ClearNoOp](../../system.drawing.imaging/imageattributes/clearnoop/#clearnoop)() | Cancella l'impostazione NoOp per la categoria predefinita. |
| [ClearNoOp](../../system.drawing.imaging/imageattributes/clearnoop/#clearnoop_1)(ColorAdjustType) | Cancella l'impostazione NoOp per una categoria specificata. |
| [ClearOutputChannel](../../system.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel)() | Cancella l'impostazione del canale di output CMYK (ciano-magenta-giallo-nero) per la categoria predefinita. |
| [ClearOutputChannel](../../system.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel_1)(ColorAdjustType) | Cancella l'impostazione del canale di output (ciano-magenta-giallo-nero) per una categoria specificata. |
| [ClearOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile)() | Cancella l'impostazione del profilo colore del canale di output per la categoria predefinita. |
| [ClearOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile_1)(ColorAdjustType) | Cancella l'impostazione del profilo colore del canale di output per una categoria specificata. |
| [ClearRemapTable](../../system.drawing.imaging/imageattributes/clearremaptable/#clearremaptable)() | Cancella la tabella di rimappatura colore per la categoria predefinita. |
| [ClearRemapTable](../../system.drawing.imaging/imageattributes/clearremaptable/#clearremaptable_1)(ColorAdjustType) | Cancella la tabella di rimappatura colore per una categoria specificata. |
| [ClearThreshold](../../system.drawing.imaging/imageattributes/clearthreshold/#clearthreshold)() | Cancella il valore di soglia per la categoria predefinita. |
| [ClearThreshold](../../system.drawing.imaging/imageattributes/clearthreshold/#clearthreshold_1)(ColorAdjustType) | Cancella il valore di soglia per una categoria specificata. |
| [Clone](../../system.drawing.imaging/imageattributes/clone/)() | Crea una copia esatta di questo oggetto ImageAttributes. |
| [Dispose](../../system.drawing.imaging/imageattributes/dispose/)() | Rilascia tutte le risorse utilizzate da questo oggetto ImageAttributes. |
| [GetAdjustedPalette](../../system.drawing.imaging/imageattributes/getadjustedpalette/)(ColorPalette, ColorAdjustType) | Regola i colori in una tavolozza in base alle impostazioni di regolazione di una categoria specificata. |
| [SetBrushRemapTable](../../system.drawing.imaging/imageattributes/setbrushremaptable/)(ColorMap[]) | Imposta la tabella di rimappatura colore per la categoria pennello. |
| [SetColorKey](../../system.drawing.imaging/imageattributes/setcolorkey/#setcolorkey)(Color, Color) | Imposta la chiave colore per la categoria predefinita. |
| [SetColorKey](../../system.drawing.imaging/imageattributes/setcolorkey/#setcolorkey_1)(Color, Color, ColorAdjustType) | Imposta la chiave colore (intervallo di trasparenza) per una categoria specificata. |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices)(ColorMatrix, ColorMatrix) | Imposta la matrice di regolazione colore e la matrice di regolazione in scala di grigi per la categoria predefinita. |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_1)(ColorMatrix, ColorMatrix, ColorMatrixFlag) | Imposta la matrice di regolazione colore e la matrice di regolazione in scala di grigi per la categoria predefinita. |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_2)(ColorMatrix, ColorMatrix, ColorMatrixFlag, ColorAdjustType) | Imposta la matrice di regolazione colore e la matrice di regolazione in scala di grigi per una categoria specificata. |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix)(ColorMatrix) | Imposta la matrice di regolazione colore per la categoria predefinita. |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_1)(ColorMatrix, ColorMatrixFlag) | Imposta la matrice di regolazione colore per la categoria predefinita. |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_2)(ColorMatrix, ColorMatrixFlag, ColorAdjustType) | Imposta la matrice di regolazione colore per una categoria specificata. |
| [SetGamma](../../system.drawing.imaging/imageattributes/setgamma/#setgamma)(float) | Imposta il valore gamma per la categoria predefinita. |
| [SetGamma](../../system.drawing.imaging/imageattributes/setgamma/#setgamma_1)(float, ColorAdjustType) | Imposta il valore gamma per una categoria specificata. |
| [SetNoOp](../../system.drawing.imaging/imageattributes/setnoop/#setnoop)() | Disattiva la regolazione colore per la categoria predefinita. È possibile chiamare il metodo [`ClearNoOp`](./clearnoop/) per ripristinare le impostazioni di regolazione colore presenti prima della chiamata al metodo [`SetNoOp`](./setnoop/). |
| [SetNoOp](../../system.drawing.imaging/imageattributes/setnoop/#setnoop_1)(ColorAdjustType) | Disattiva la regolazione colore per una categoria specificata. È possibile chiamare il metodo [`ClearNoOp`](./clearnoop/) per ripristinare le impostazioni di regolazione colore presenti prima della chiamata al metodo [`SetNoOp`](./setnoop/). |
| [SetOutputChannel](../../system.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel)(ColorChannelFlag) | Imposta il canale di output CMYK (ciano-magenta-giallo-nero) per la categoria predefinita. |
| [SetOutputChannel](../../system.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel_1)(ColorChannelFlag, ColorAdjustType) | Imposta il canale di output CMYK (ciano-magenta-giallo-nero) per una categoria specificata. |
| [SetOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile)(string) | Imposta il file del profilo colore del canale di output per la categoria predefinita. |
| [SetOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile_1)(string, ColorAdjustType) | Imposta il file del profilo colore del canale di output per una categoria specificata. |
| [SetRemapTable](../../system.drawing.imaging/imageattributes/setremaptable/#setremaptable)(ColorMap[]) | Imposta la tabella di rimappatura colore per la categoria predefinita. |
| [SetRemapTable](../../system.drawing.imaging/imageattributes/setremaptable/#setremaptable_1)(ColorMap[], ColorAdjustType) | Imposta la tabella di rimappatura dei colori per una categoria specificata. |
| [SetThreshold](../../system.drawing.imaging/imageattributes/setthreshold/#setthreshold)(float) | Imposta la soglia (intervallo di trasparenza) per la categoria predefinita. |
| [SetThreshold](../../system.drawing.imaging/imageattributes/setthreshold/#setthreshold_1)(float, ColorAdjustType) | Imposta la soglia (intervallo di trasparenza) per una categoria specificata. |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode)(WrapMode) | Imposta la modalità di avvolgimento utilizzata per decidere come ripetere una texture su una forma, o ai bordi della forma. Una texture viene ripetuta su una forma per riempirla quando la texture è più piccola della forma da riempire. |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_1)(WrapMode, Color) | Imposta la modalità di avvolgimento e il colore utilizzati per decidere come ripetere una texture su una forma, o ai bordi della forma. Una texture viene ripetuta su una forma per riempirla quando la texture è più piccola della forma da riempire. |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_2)(WrapMode, Color, bool) | Imposta la modalità di avvolgimento e il colore utilizzati per decidere come ripetere una texture su una forma, o ai bordi della forma. Una texture viene ripetuta su una forma per riempirla quando la texture è più piccola della forma da riempire. |

### Vedi anche

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


