---
title: "Klasse ImageAttributes"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "System.Drawing.Imaging.ImageAttributes class. Bevat informatie over hoe bitmap- en metafile-kleuren worden gemanipuleerd tijdens het renderen"
type: docs
weight: 730
url: /nl/net/system.drawing.imaging/imageattributes/
---
## ImageAttributes class

Bevat informatie over hoe bitmap- en metafile-kleuren worden gemanipuleerd tijdens het renderen.

```csharp
public sealed class ImageAttributes : ICloneable, IDisposable
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [ImageAttributes](imageattributes/)() | De standaardconstructor. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [ClearBrushRemapTable](../../system.drawing.imaging/imageattributes/clearbrushremaptable/)() | Leegt de kleur-herkaarttabel van de penseel van dit ImageAttributes-object. |
| [ClearColorKey](../../system.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey)() | Wis de kleursleutel (transparantiebereik) voor de standaardcategorie. |
| [ClearColorKey](../../system.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey_1)(ColorAdjustType) | Wis de kleursleutel (transparantiebereik) voor een opgegeven categorie. |
| [ClearColorMatrix](../../system.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix)() | Wis de kleuraanpassingsmatrix voor de standaardcategorie. |
| [ClearColorMatrix](../../system.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix_1)(ColorAdjustType) | Wis de kleuraanpassingsmatrix voor een opgegeven categorie. |
| [ClearGamma](../../system.drawing.imaging/imageattributes/cleargamma/#cleargamma)() | Schakelt gamma-correctie uit voor de standaardcategorie. |
| [ClearGamma](../../system.drawing.imaging/imageattributes/cleargamma/#cleargamma_1)(ColorAdjustType) | Schakelt gamma-correctie uit voor een opgegeven categorie. |
| [ClearNoOp](../../system.drawing.imaging/imageattributes/clearnoop/#clearnoop)() | Wis de NoOp-instelling voor de standaardcategorie. |
| [ClearNoOp](../../system.drawing.imaging/imageattributes/clearnoop/#clearnoop_1)(ColorAdjustType) | Wis de NoOp-instelling voor een opgegeven categorie. |
| [ClearOutputChannel](../../system.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel)() | Wis de CMYK (cyaan-magenta-geel-zwart) uitvoerkanaalinstelling voor de standaardcategorie. |
| [ClearOutputChannel](../../system.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel_1)(ColorAdjustType) | Wis de (cyaan-magenta-geel-zwart) uitvoerkanaalinstelling voor een opgegeven categorie. |
| [ClearOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile)() | Verwijdert de kleurprofielinstelling van het uitvoerkanaal voor de standaardcategorie. |
| [ClearOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile_1)(ColorAdjustType) | Verwijdert de kleurprofielinstelling van het uitvoerkanaal voor een opgegeven categorie. |
| [ClearRemapTable](../../system.drawing.imaging/imageattributes/clearremaptable/#clearremaptable)() | Verwijdert de kleur-herkaarttabel voor de standaardcategorie. |
| [ClearRemapTable](../../system.drawing.imaging/imageattributes/clearremaptable/#clearremaptable_1)(ColorAdjustType) | Verwijdert de kleur-herkaarttabel voor een opgegeven categorie. |
| [ClearThreshold](../../system.drawing.imaging/imageattributes/clearthreshold/#clearthreshold)() | Wis de drempelwaarde voor de standaardcategorie. |
| [ClearThreshold](../../system.drawing.imaging/imageattributes/clearthreshold/#clearthreshold_1)(ColorAdjustType) | Wis de drempelwaarde voor een opgegeven categorie. |
| [Clone](../../system.drawing.imaging/imageattributes/clone/)() | Maakt een exacte kopie van dit ImageAttributes-object. |
| [Dispose](../../system.drawing.imaging/imageattributes/dispose/)() | Geeft alle bronnen vrij die door dit ImageAttributes-object worden gebruikt. |
| [GetAdjustedPalette](../../system.drawing.imaging/imageattributes/getadjustedpalette/)(ColorPalette, ColorAdjustType) | Past de kleuren in een palet aan volgens de aanpassingsinstellingen van een opgegeven categorie. |
| [SetBrushRemapTable](../../system.drawing.imaging/imageattributes/setbrushremaptable/)(ColorMap[]) | Stelt de kleur-herkaarttabel in voor de penseelcategorie. |
| [SetColorKey](../../system.drawing.imaging/imageattributes/setcolorkey/#setcolorkey)(Color, Color) | Stelt de kleursleutel in voor de standaardcategorie. |
| [SetColorKey](../../system.drawing.imaging/imageattributes/setcolorkey/#setcolorkey_1)(Color, Color, ColorAdjustType) | Stelt de kleursleutel (transparantiebereik) in voor een opgegeven categorie. |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices)(ColorMatrix, ColorMatrix) | Stelt de kleuraanpassingsmatrix en de grijswaardenaanpassingsmatrix in voor de standaardcategorie. |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_1)(ColorMatrix, ColorMatrix, ColorMatrixFlag) | Stelt de kleuraanpassingsmatrix en de grijswaardenaanpassingsmatrix in voor de standaardcategorie. |
| [SetColorMatrices](../../system.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_2)(ColorMatrix, ColorMatrix, ColorMatrixFlag, ColorAdjustType) | Stelt de kleuraanpassingsmatrix en de grijswaardenaanpassingsmatrix in voor een opgegeven categorie. |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix)(ColorMatrix) | Stelt de kleurcorrectiematrix in voor de standaardcategorie. |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_1)(ColorMatrix, ColorMatrixFlag) | Stelt de kleurcorrectiematrix in voor de standaardcategorie. |
| [SetColorMatrix](../../system.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_2)(ColorMatrix, ColorMatrixFlag, ColorAdjustType) | Stelt de kleurcorrectiematrix in voor een opgegeven categorie. |
| [SetGamma](../../system.drawing.imaging/imageattributes/setgamma/#setgamma)(float) | Stelt de gammawaarde in voor de standaardcategorie. |
| [SetGamma](../../system.drawing.imaging/imageattributes/setgamma/#setgamma_1)(float, ColorAdjustType) | Stelt de gammawaarde in voor een opgegeven categorie. |
| [SetNoOp](../../system.drawing.imaging/imageattributes/setnoop/#setnoop)() | Schakelt kleuraanpassing uit voor de standaardcategorie. Je kunt de [`ClearNoOp`](./clearnoop/) methode aanroepen om de kleuraanpassingsinstellingen te herstellen die van kracht waren vóór de aanroep van de [`SetNoOp`](./setnoop/) methode. |
| [SetNoOp](../../system.drawing.imaging/imageattributes/setnoop/#setnoop_1)(ColorAdjustType) | Schakelt kleuraanpassing uit voor een opgegeven categorie. Je kunt de [`ClearNoOp`](./clearnoop/) methode aanroepen om de kleuraanpassingsinstellingen te herstellen die van kracht waren vóór de aanroep van de [`SetNoOp`](./setnoop/) methode. |
| [SetOutputChannel](../../system.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel)(ColorChannelFlag) | Stelt het CMYK (cyaan-magenta-geel-zwart) uitvoerkanaal in voor de standaardcategorie. |
| [SetOutputChannel](../../system.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel_1)(ColorChannelFlag, ColorAdjustType) | Stelt het CMYK (cyaan-magenta-geel-zwart) uitvoerkanaal in voor een opgegeven categorie. |
| [SetOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile)(string) | Stelt het kleurprofielbestand van het uitvoerkanaal in voor de standaardcategorie. |
| [SetOutputChannelColorProfile](../../system.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile_1)(string, ColorAdjustType) | Stelt het kleurprofielbestand van het uitvoerkanaal in voor een opgegeven categorie. |
| [SetRemapTable](../../system.drawing.imaging/imageattributes/setremaptable/#setremaptable)(ColorMap[]) | Stelt de kleur-herkaarttabel in voor de standaardcategorie. |
| [SetRemapTable](../../system.drawing.imaging/imageattributes/setremaptable/#setremaptable_1)(ColorMap[], ColorAdjustType) | Stelt de kleur-herkaarttabel in voor een opgegeven categorie. |
| [SetThreshold](../../system.drawing.imaging/imageattributes/setthreshold/#setthreshold)(float) | Stelt de drempel (transparantiebereik) in voor de standaardcategorie. |
| [SetThreshold](../../system.drawing.imaging/imageattributes/setthreshold/#setthreshold_1)(float, ColorAdjustType) | Stelt de drempel (transparantiebereik) in voor een opgegeven categorie. |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode)(WrapMode) | Stelt de wrap-modus in die wordt gebruikt om te bepalen hoe een textuur over een vorm wordt getegeld, of langs de randen van een vorm. Een textuur wordt over een vorm getegeld om deze te vullen wanneer de textuur kleiner is dan de vorm die wordt gevuld. |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_1)(WrapMode, Color) | Stelt de wrap-modus en kleur in die worden gebruikt om te bepalen hoe een textuur over een vorm wordt getegeld, of op de randen van de vorm. Een textuur wordt over een vorm getegeld om deze op te vullen wanneer de textuur kleiner is dan de vorm die wordt gevuld. |
| [SetWrapMode](../../system.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_2)(WrapMode, Color, bool) | Stelt de wrap-modus en kleur in die worden gebruikt om te bepalen hoe een textuur over een vorm wordt getegeld, of op de randen van de vorm. Een textuur wordt over een vorm getegeld om deze op te vullen wanneer de textuur kleiner is dan de vorm die wordt gevuld. |

### Zie ook

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


