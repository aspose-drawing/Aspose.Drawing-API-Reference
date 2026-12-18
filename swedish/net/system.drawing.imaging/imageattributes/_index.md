---
title: "Klass ImageAttributes"
second_title: "Aspose.Drawing för .NET API-referens"
description: "System.Drawing.Imaging.ImageAttributes-klass. Innehåller information om hur bitmap- och metafilfärger manipuleras under rendering."
type: docs
weight: 730
url: /sv/net/system.drawing.imaging/imageattributes/
---
## ImageAttributes class

Innehåller information om hur bitmap- och metafilfärger manipuleras under rendering.

```csharp
public sealed class ImageAttributes : ICloneable, IDisposable
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [ImageAttributes](imageattributes/)() | Standardkonstruktorn. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [ClearBrushRemapTable](../../system.drawing.imaging/imageattributes/clearbrushremaptable/)() | Rensar penselns färgomkartningstabell för detta ImageAttributes-objekt. |
| [ClearColorKey](../../system.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey)() | Rensar färgnyckeln (transparentintervall) för standardkategorin. |
| [ClearColorKey](../../system.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey_1)(ColorAdjustType) | Rensar färgnyckeln (transparentintervall) för en specificerad kategori. |
| [ClearColorMatrix](../../system.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix)() | Rensar färgjusteringsmatrisen för standardkategorin. |
| [ClearColorMatrix](../../system.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix_1)(ColorAdjustType) | Rensar färgjusteringsmatrisen för en specificerad kategori. |
| [ClearGamma](../../system.drawing.imaging/imageattributes/cleargamma/#cleargamma)() | Inaktiverar gamma-korrigering för standardkategorin. |
| [ClearGamma](../../system.drawing.imaging/imageattributes/cleargamma/#cleargamma_1)(ColorAdjustType) | Inaktiverar gamma-korrigering för en specificerad kategori. |
| [ClearNoOp](../../system.drawing.imaging/imageattributes/clearnoop/#clearnoop)() | Rensar NoOp-inställningen för standardkategorin. |
| [ClearNoOp](../../system.drawing.imaging/imageattributes/clearnoop/#clearnoop_1)(ColorAdjustType) | Rensar NoOp-inställningen för en specificerad kategori. |
| [ClearOutputChannel](../../system.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel)() | Rensar CMYK (cyan-magenta-gul-svart) utgångskanalinställning för standardkategorin. |
| [ClearOutputChannel](../../system.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel_1)(ColorAdjustType) | Rensar (cyan-magenta-gul-svart) utgångskanalinställning för en specificerad kategori. |
| [ClearOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile)() | Rensar inställningen för outputkanalens färgprofil för standardkategorin. |
| [ClearOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile_1)(ColorAdjustType) | Rensar inställningen för outputkanalens färgprofil för en specificerad kategori. |
| [ClearRemapTable](../../system.drawing.imaging/imageattributes/clearremaptable/#clearremaptable)() | Rensar färg‑omkartningstabellen för standardkategorin. |
| [ClearRemapTable](../../system.drawing.imaging/imageattributes/clearremaptable/#clearremaptable_1)(ColorAdjustType) | Rensar färg‑omkartningstabellen för en specificerad kategori. |
| [ClearThreshold](../../system.drawing.imaging/imageattributes/clearthreshold/#clearthreshold)() | Rensar tröskelvärdet för standardkategorin. |
| [ClearThreshold](../../system.drawing.imaging/imageattributes/clearthreshold/#clearthreshold_1)(ColorAdjustType) | Rensar tröskelvärdet för en specificerad kategori. |
| [Clone](../../system.drawing.imaging/imageattributes/clone/)() | Skapar en exakt kopia av detta ImageAttributes-objekt. |
| [Dispose](../../system.drawing.imaging/imageattributes/dispose/)() | Frigör alla resurser som används av detta ImageAttributes-objekt. |
| [GetAdjustedPalette](../../system.drawing.imaging/imageattributes/getadjustedpalette/)(ColorPalette, ColorAdjustType) | Justerar färgerna i en palett enligt justeringsinställningarna för en specificerad kategori. |
| [SetBrushRemapTable](../../system.drawing.imaging/imageattributes/setbrushremaptable/)(ColorMap[]) | Ställer in färg‑omkartningstabellen för penselkategorin. |
| [SetColorKey](../../system.drawing.imaging/imageattributes/setcolorkey/#setcolorkey)(Color, Color) | Ställer in färgnyckeln för standardkategorin. |
| [SetColorKey](../../system.drawing.imaging/imageattributes/setcolorkey/#setcolorkey_1)(Color, Color, ColorAdjustType) | Ställer in färgnyckeln (transparentintervall) för en specificerad kategori. |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices)(ColorMatrix, ColorMatrix) | Ställer in färgjusteringsmatrisen och gråskalejusteringsmatrisen för standardkategorin. |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_1)(ColorMatrix, ColorMatrix, ColorMatrixFlag) | Ställer in färgjusteringsmatrisen och gråskalejusteringsmatrisen för standardkategorin. |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_2)(ColorMatrix, ColorMatrix, ColorMatrixFlag, ColorAdjustType) | Ställer in färgjusteringsmatrisen och gråskalejusteringsmatrisen för en specificerad kategori. |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix)(ColorMatrix) | Ställer in färgjusteringsmatrisen för standardkategorin. |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_1)(ColorMatrix, ColorMatrixFlag) | Ställer in färgjusteringsmatrisen för standardkategorin. |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_2)(ColorMatrix, ColorMatrixFlag, ColorAdjustType) | Ställer in färgjusteringsmatrisen för en angiven kategori. |
| [SetGamma](../../system.drawing.imaging/imageattributes/setgamma/#setgamma)(float) | Ställer in gamma-värdet för standardkategorin. |
| [SetGamma](../../system.drawing.imaging/imageattributes/setgamma/#setgamma_1)(float, ColorAdjustType) | Ställer in gamma-värdet för en specificerad kategori. |
| [SetNoOp](../../system.drawing.imaging/imageattributes/setnoop/#setnoop)() | Stänger av färgjustering för standardkategorin. Du kan anropa metoden [`ClearNoOp`](./clearnoop/) för att återställa färgjusteringsinställningarna som gällde innan anropet till metoden [`SetNoOp`](./setnoop/). |
| [SetNoOp](../../system.drawing.imaging/imageattributes/setnoop/#setnoop_1)(ColorAdjustType) | Stänger av färgjustering för en specificerad kategori. Du kan anropa metoden [`ClearNoOp`](./clearnoop/) för att återställa färgjusteringsinställningarna som gällde innan anropet till metoden [`SetNoOp`](./setnoop/). |
| [SetOutputChannel](../../system.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel)(ColorChannelFlag) | Ställer in CMYK (cyan-magenta-gul-svart) utgångskanal för standardkategorin. |
| [SetOutputChannel](../../system.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel_1)(ColorChannelFlag, ColorAdjustType) | Ställer in CMYK (cyan-magenta-gul-svart) utgångskanal för en specificerad kategori. |
| [SetOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile)(string) | Ställer in färgprofilfilen för utgångskanalen för standardkategorin. |
| [SetOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile_1)(string, ColorAdjustType) | Ställer in outputkanalens färgprofilfil för en specificerad kategori. |
| [SetRemapTable](../../system.drawing.imaging/imageattributes/setremaptable/#setremaptable)(ColorMap[]) | Ställer in färg‑omkartningstabellen för standardkategorin. |
| [SetRemapTable](../../system.drawing.imaging/imageattributes/setremaptable/#setremaptable_1)(ColorMap[], ColorAdjustType) | Ställer in färg‑omkartningstabellen för en specificerad kategori. |
| [SetThreshold](../../system.drawing.imaging/imageattributes/setthreshold/#setthreshold)(float) | Ställer in tröskelvärdet (transparentintervall) för standardkategorin. |
| [SetThreshold](../../system.drawing.imaging/imageattributes/setthreshold/#setthreshold_1)(float, ColorAdjustType) | Ställer in tröskelvärdet (transparentintervall) för en specificerad kategori. |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode)(WrapMode) | Ställer in wrap-läget som används för att bestämma hur en textur ska tileas över en form, eller vid formens gränser. En textur tileas över en form för att fylla i den när texturen är mindre än den form den fyller. |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_1)(WrapMode, Color) | Ställer in wrap-läget och färgen som används för att bestämma hur en textur ska tileas över en form, eller vid formens gränser. En textur tileas över en form för att fylla i den när texturen är mindre än den form den fyller. |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_2)(WrapMode, Color, bool) | Ställer in wrap-läget och färgen som används för att bestämma hur en textur ska tileas över en form, eller vid formens gränser. En textur tileas över en form för att fylla i den när texturen är mindre än den form den fyller. |

### Se även

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


