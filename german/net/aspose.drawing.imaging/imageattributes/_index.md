---
title: "Klasse ImageAttributes"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.Imaging.ImageAttributes Klasse. Enthält Informationen darüber, wie Bitmap- und Metafile-Farben während des Renderns manipuliert werden."
type: docs
weight: 710
url: /de/net/aspose.drawing.imaging/imageattributes/
---
## ImageAttributes class

Enthält Informationen darüber, wie Bitmap- und Metadatei‑Farben während des Renderns manipuliert werden.

```csharp
public sealed class ImageAttributes : IDisposable
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [ImageAttributes](imageattributes/)() | Initialisiert eine neue Instanz der `ImageAttributes`-Klasse. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [ClearBrushRemapTable](../../aspose.drawing.imaging/imageattributes/clearbrushremaptable/)() | Löscht die Pinsel-Farbzuordnungstabelle dieses ImageAttributes-Objekts. |
| [ClearColorKey](../../aspose.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey)() | Löscht den Farbschlüssel (Transparenzbereich) für die Standardskategorie. |
| [ClearColorKey](../../aspose.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey_1)(ColorAdjustType) | Löscht den Farbschlüssel (Transparenzbereich) für eine angegebene Kategorie. |
| [ClearColorMatrix](../../aspose.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix)() | Löscht die Farbkorrekturmatrix für die Standardskategorie. |
| [ClearColorMatrix](../../aspose.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix_1)(ColorAdjustType) | Löscht die Farbkorrekturmatrix für eine angegebene Kategorie. |
| [ClearGamma](../../aspose.drawing.imaging/imageattributes/cleargamma/#cleargamma)() | Deaktiviert die Gammakorrektur für die Standardskategorie. |
| [ClearGamma](../../aspose.drawing.imaging/imageattributes/cleargamma/#cleargamma_1)(ColorAdjustType) | Deaktiviert die Gammakorrektur für eine angegebene Kategorie. |
| [ClearNoOp](../../aspose.drawing.imaging/imageattributes/clearnoop/#clearnoop)() | Löscht die NoOp-Einstellung für die Standardskategorie. |
| [ClearNoOp](../../aspose.drawing.imaging/imageattributes/clearnoop/#clearnoop_1)(ColorAdjustType) | Löscht die NoOp-Einstellung für eine angegebene Kategorie. |
| [ClearOutputChannel](../../aspose.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel)() | Löscht die CMYK (Cyan-Magenta-Gelb-Schwarz) Ausgangskanaleinstellung für die Standardskategorie. |
| [ClearOutputChannel](../../aspose.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel_1)(ColorAdjustType) | Löscht die (Cyan-Magenta-Gelb-Schwarz) Ausgangskanaleinstellung für eine angegebene Kategorie. |
| [ClearOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile)() | Löscht die Ausgangskanal-Farbprofil-Einstellung für die Standardskategorie. |
| [ClearOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile_1)(ColorAdjustType) | Löscht die Ausgangskanal-Farbprofil-Einstellung für eine angegebene Kategorie. |
| [ClearRemapTable](../../aspose.drawing.imaging/imageattributes/clearremaptable/#clearremaptable)() | Löscht die Farbzuordnungstabelle für die Standardskategorie. |
| [ClearRemapTable](../../aspose.drawing.imaging/imageattributes/clearremaptable/#clearremaptable_1)(ColorAdjustType) | Löscht die Farbzuordnungstabelle für eine angegebene Kategorie. |
| [ClearThreshold](../../aspose.drawing.imaging/imageattributes/clearthreshold/#clearthreshold)() | Löscht den Schwellenwert für die Standardkategorie. |
| [ClearThreshold](../../aspose.drawing.imaging/imageattributes/clearthreshold/#clearthreshold_1)(ColorAdjustType) | Löscht den Schwellenwert für eine angegebene Kategorie. |
| [Clone](../../aspose.drawing.imaging/imageattributes/clone/)() | Erstellt eine exakte Kopie dieses ImageAttributes-Objekts. |
| [Dispose](../../aspose.drawing.imaging/imageattributes/dispose/)() | Gibt alle von diesem ImageAttributes-Objekt verwendeten Ressourcen frei. |
| [GetAdjustedPalette](../../aspose.drawing.imaging/imageattributes/getadjustedpalette/)(ColorPalette, ColorAdjustType) | Passt die Farben in einer Palette gemäß den Anpassungseinstellungen einer angegebenen Kategorie an. |
| [SetBrushRemapTable](../../aspose.drawing.imaging/imageattributes/setbrushremaptable/)(ColorMap[]) | Legt die Farbzuordnungstabelle für die Pinselkategorie fest. |
| [SetColorKey](../../aspose.drawing.imaging/imageattributes/setcolorkey/#setcolorkey)(Color, Color) | Legt den Farbenschlüssel für die Standardkategorie fest. |
| [SetColorKey](../../aspose.drawing.imaging/imageattributes/setcolorkey/#setcolorkey_1)(Color, Color, ColorAdjustType) | Legt den Farbenschlüssel (Transparenzbereich) für eine angegebene Kategorie fest. |
| [SetColorMatrices](../../aspose.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices)(ColorMatrix, ColorMatrix) | Legt die Farbkorrekturmatrix und die Graustufen‑Korrekturmatrix für die Standardkategorie fest. |
| [SetColorMatrices](../../aspose.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_1)(ColorMatrix, ColorMatrix, ColorMatrixFlag) | Legt die Farbkorrekturmatrix und die Graustufen‑Korrekturmatrix für die Standardkategorie fest. |
| [SetColorMatrices](../../aspose.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_2)(ColorMatrix, ColorMatrix, ColorMatrixFlag, ColorAdjustType) | Legt die Farbkorrekturmatrix und die Graustufen‑Korrekturmatrix für eine angegebene Kategorie fest. |
| [SetColorMatrix](../../aspose.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix)(ColorMatrix) | Legt die Farbkorrekturmatrix für die Standardkategorie fest. |
| [SetColorMatrix](../../aspose.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_1)(ColorMatrix, ColorMatrixFlag) | Legt die Farbkorrekturmatrix für die Standardkategorie fest. |
| [SetColorMatrix](../../aspose.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_2)(ColorMatrix, ColorMatrixFlag, ColorAdjustType) | Legt die Farbkorrekturmatrix für eine angegebene Kategorie fest. |
| [SetGamma](../../aspose.drawing.imaging/imageattributes/setgamma/#setgamma)(float) | Legt den Gamma‑Wert für die Standardkategorie fest. |
| [SetGamma](../../aspose.drawing.imaging/imageattributes/setgamma/#setgamma_1)(float, ColorAdjustType) | Legt den Gamma‑Wert für eine angegebene Kategorie fest. |
| [SetNoOp](../../aspose.drawing.imaging/imageattributes/setnoop/#setnoop)() | Deaktiviert die Farbkorrektur für die Standardkategorie. Sie können die Methode [`ClearNoOp`](./clearnoop/) aufrufen, um die Farbkorrektureinstellungen wiederherzustellen, die vor dem Aufruf der Methode [`SetNoOp`](./setnoop/) aktiv waren. |
| [SetNoOp](../../aspose.drawing.imaging/imageattributes/setnoop/#setnoop_1)(ColorAdjustType) | Deaktiviert die Farbkorrektur für eine angegebene Kategorie. Sie können die Methode [`ClearNoOp`](./clearnoop/) aufrufen, um die Farbkorrektureinstellungen wiederherzustellen, die vor dem Aufruf der Methode [`SetNoOp`](./setnoop/) aktiv waren. |
| [SetOutputChannel](../../aspose.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel)(ColorChannelFlag) | Legt den CMYK (Cyan-Magenta-Gelb-Schwarz)-Ausgabekanal für die Standardkategorie fest. |
| [SetOutputChannel](../../aspose.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel_1)(ColorChannelFlag, ColorAdjustType) | Legt den CMYK (Cyan-Magenta-Gelb-Schwarz)-Ausgabekanal für eine angegebene Kategorie fest. |
| [SetOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile)(string) | Legt die Farbprofildatei des Ausgabekanals für die Standardkategorie fest. |
| [SetOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile_1)(string, ColorAdjustType) | Legt die Farbprofildatei des Ausgabekanals für eine angegebene Kategorie fest. |
| [SetRemapTable](../../aspose.drawing.imaging/imageattributes/setremaptable/#setremaptable)(ColorMap[]) | Legt die Farbzuordnungstabelle für die Standardkategorie fest. |
| [SetRemapTable](../../aspose.drawing.imaging/imageattributes/setremaptable/#setremaptable_1)(ColorMap[], ColorAdjustType) | Legt die Farbzuordnungstabelle für eine angegebene Kategorie fest. |
| [SetThreshold](../../aspose.drawing.imaging/imageattributes/setthreshold/#setthreshold)(float) | Legt den Schwellenwert (Transparenzbereich) für die Standardkategorie fest. |
| [SetThreshold](../../aspose.drawing.imaging/imageattributes/setthreshold/#setthreshold_1)(float, ColorAdjustType) | Legt den Schwellenwert (Transparenzbereich) für eine angegebene Kategorie fest. |
| [SetWrapMode](../../aspose.drawing.imaging/imageattributes/setwrapmode/#setwrapmode)(WrapMode) | Legt den Wrap‑Modus fest, der bestimmt, wie eine Textur über eine Form oder an Formgrenzen gekachelt wird. Eine Textur wird über eine Form gekachelt, um sie zu füllen, wenn die Textur kleiner ist als die zu füllende Form. |
| [SetWrapMode](../../aspose.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_1)(WrapMode, Color) | Legt den Wrap-Modus und die Farbe fest, die verwendet werden, um zu bestimmen, wie eine Textur über eine Form gekachelt wird, bzw. an Formgrenzen. Eine Textur wird über eine Form gekachelt, um sie zu füllen, wenn die Textur kleiner ist als die Form, die sie füllt. |
| [SetWrapMode](../../aspose.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_2)(WrapMode, Color, bool) | Legt den Wrap-Modus und die Farbe fest, die verwendet werden, um zu bestimmen, wie eine Textur über eine Form gekachelt wird, bzw. an Formgrenzen. Eine Textur wird über eine Form gekachelt, um sie zu füllen, wenn die Textur kleiner ist als die Form, die sie füllt. |

### Siehe auch

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


