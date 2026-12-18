---
title: "Clase ImageAttributes"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Aspose.Drawing.Imaging.ImageAttributes class. Contiene información sobre cómo se manipulan los colores de bitmap y metafile durante el renderizado"
type: docs
weight: 710
url: /es/net/aspose.drawing.imaging/imageattributes/
---
## ImageAttributes class

Contiene información sobre cómo se manipulan los colores de bitmap y metafile durante el renderizado.

```csharp
public sealed class ImageAttributes : IDisposable
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [ImageAttributes](imageattributes/)() | Inicializa una nueva instancia de la clase `ImageAttributes`. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [ClearBrushRemapTable](../../aspose.drawing.imaging/imageattributes/clearbrushremaptable/)() | Borra la tabla de remapeo de colores del pincel de este objeto ImageAttributes. |
| [ClearColorKey](../../aspose.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey)() | Borra la clave de color (rango de transparencia) para la categoría predeterminada. |
| [ClearColorKey](../../aspose.drawing.imaging/imageattributes/clearcolorkey/#clearcolorkey_1)(ColorAdjustType) | Borra la clave de color (rango de transparencia) para una categoría especificada. |
| [ClearColorMatrix](../../aspose.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix)() | Borra la matriz de ajuste de color para la categoría predeterminada. |
| [ClearColorMatrix](../../aspose.drawing.imaging/imageattributes/clearcolormatrix/#clearcolormatrix_1)(ColorAdjustType) | Borra la matriz de ajuste de color para una categoría especificada. |
| [ClearGamma](../../aspose.drawing.imaging/imageattributes/cleargamma/#cleargamma)() | Desactiva la corrección gamma para la categoría predeterminada. |
| [ClearGamma](../../aspose.drawing.imaging/imageattributes/cleargamma/#cleargamma_1)(ColorAdjustType) | Desactiva la corrección gamma para una categoría especificada. |
| [ClearNoOp](../../aspose.drawing.imaging/imageattributes/clearnoop/#clearnoop)() | Borra la configuración NoOp para la categoría predeterminada. |
| [ClearNoOp](../../aspose.drawing.imaging/imageattributes/clearnoop/#clearnoop_1)(ColorAdjustType) | Borra la configuración NoOp para una categoría especificada. |
| [ClearOutputChannel](../../aspose.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel)() | Borra la configuración del canal de salida CMYK (cian-magenta-amarillo-negro) para la categoría predeterminada. |
| [ClearOutputChannel](../../aspose.drawing.imaging/imageattributes/clearoutputchannel/#clearoutputchannel_1)(ColorAdjustType) | Borra la configuración del canal de salida (cian-magenta-amarillo-negro) para una categoría especificada. |
| [ClearOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile)() | Borra la configuración del perfil de color del canal de salida para la categoría predeterminada. |
| [ClearOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/clearoutputchannelcolorprofile/#clearoutputchannelcolorprofile_1)(ColorAdjustType) | Borra la configuración del perfil de color del canal de salida para una categoría especificada. |
| [ClearRemapTable](../../aspose.drawing.imaging/imageattributes/clearremaptable/#clearremaptable)() | Borra la tabla de remapeo de color para la categoría predeterminada. |
| [ClearRemapTable](../../aspose.drawing.imaging/imageattributes/clearremaptable/#clearremaptable_1)(ColorAdjustType) | Borra la tabla de remapeo de color para una categoría especificada. |
| [ClearThreshold](../../aspose.drawing.imaging/imageattributes/clearthreshold/#clearthreshold)() | Borra el valor de umbral para la categoría predeterminada. |
| [ClearThreshold](../../aspose.drawing.imaging/imageattributes/clearthreshold/#clearthreshold_1)(ColorAdjustType) | Borra el valor de umbral para una categoría especificada. |
| [Clone](../../aspose.drawing.imaging/imageattributes/clone/)() | Crea una copia exacta de este objeto ImageAttributes. |
| [Dispose](../../aspose.drawing.imaging/imageattributes/dispose/)() | Libera todos los recursos utilizados por este objeto ImageAttributes. |
| [GetAdjustedPalette](../../aspose.drawing.imaging/imageattributes/getadjustedpalette/)(ColorPalette, ColorAdjustType) | Ajusta los colores en una paleta según la configuración de ajuste de una categoría especificada. |
| [SetBrushRemapTable](../../aspose.drawing.imaging/imageattributes/setbrushremaptable/)(ColorMap[]) | Establece la tabla de remapeo de color para la categoría de pincel. |
| [SetColorKey](../../aspose.drawing.imaging/imageattributes/setcolorkey/#setcolorkey)(Color, Color) | Establece la clave de color para la categoría predeterminada. |
| [SetColorKey](../../aspose.drawing.imaging/imageattributes/setcolorkey/#setcolorkey_1)(Color, Color, ColorAdjustType) | Establece la clave de color (rango de transparencia) para una categoría especificada. |
| [SetColorMatrices](../../aspose.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices)(ColorMatrix, ColorMatrix) | Establece la matriz de ajuste de color y la matriz de ajuste de escala de grises para la categoría predeterminada. |
| [SetColorMatrices](../../aspose.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_1)(ColorMatrix, ColorMatrix, ColorMatrixFlag) | Establece la matriz de ajuste de color y la matriz de ajuste de escala de grises para la categoría predeterminada. |
| [SetColorMatrices](../../aspose.drawing.imaging/imageattributes/setcolormatrices/#setcolormatrices_2)(ColorMatrix, ColorMatrix, ColorMatrixFlag, ColorAdjustType) | Establece la matriz de ajuste de color y la matriz de ajuste de escala de grises para una categoría especificada. |
| [SetColorMatrix](../../aspose.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix)(ColorMatrix) | Establece la matriz de ajuste de color para la categoría predeterminada. |
| [SetColorMatrix](../../aspose.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_1)(ColorMatrix, ColorMatrixFlag) | Establece la matriz de ajuste de color para la categoría predeterminada. |
| [SetColorMatrix](../../aspose.drawing.imaging/imageattributes/setcolormatrix/#setcolormatrix_2)(ColorMatrix, ColorMatrixFlag, ColorAdjustType) | Establece la matriz de ajuste de color para una categoría especificada. |
| [SetGamma](../../aspose.drawing.imaging/imageattributes/setgamma/#setgamma)(float) | Establece el valor gamma para la categoría predeterminada. |
| [SetGamma](../../aspose.drawing.imaging/imageattributes/setgamma/#setgamma_1)(float, ColorAdjustType) | Establece el valor gamma para una categoría especificada. |
| [SetNoOp](../../aspose.drawing.imaging/imageattributes/setnoop/#setnoop)() | Desactiva el ajuste de color para la categoría predeterminada. Puedes llamar al método [`ClearNoOp`](./clearnoop/) para restablecer la configuración de ajuste de color que estaba activa antes de la llamada al método [`SetNoOp`](./setnoop/). |
| [SetNoOp](../../aspose.drawing.imaging/imageattributes/setnoop/#setnoop_1)(ColorAdjustType) | Desactiva el ajuste de color para una categoría especificada. Puedes llamar al método [`ClearNoOp`](./clearnoop/) para restablecer la configuración de ajuste de color que estaba activa antes de la llamada al método [`SetNoOp`](./setnoop/). |
| [SetOutputChannel](../../aspose.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel)(ColorChannelFlag) | Establece el canal de salida CMYK (cian-magenta-amarillo-negro) para la categoría predeterminada. |
| [SetOutputChannel](../../aspose.drawing.imaging/imageattributes/setoutputchannel/#setoutputchannel_1)(ColorChannelFlag, ColorAdjustType) | Establece el canal de salida CMYK (cian-magenta-amarillo-negro) para una categoría especificada. |
| [SetOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile)(string) | Establece el archivo de perfil de color del canal de salida para la categoría predeterminada. |
| [SetOutputChannelColorProfile](../../aspose.drawing.imaging/imageattributes/setoutputchannelcolorprofile/#setoutputchannelcolorprofile_1)(string, ColorAdjustType) | Establece el archivo de perfil de color del canal de salida para una categoría especificada. |
| [SetRemapTable](../../aspose.drawing.imaging/imageattributes/setremaptable/#setremaptable)(ColorMap[]) | Establece la tabla de remapeo de color para la categoría predeterminada. |
| [SetRemapTable](../../aspose.drawing.imaging/imageattributes/setremaptable/#setremaptable_1)(ColorMap[], ColorAdjustType) | Establece la tabla de remapeo de colores para una categoría especificada. |
| [SetThreshold](../../aspose.drawing.imaging/imageattributes/setthreshold/#setthreshold)(float) | Establece el umbral (rango de transparencia) para la categoría predeterminada. |
| [SetThreshold](../../aspose.drawing.imaging/imageattributes/setthreshold/#setthreshold_1)(float, ColorAdjustType) | Establece el umbral (rango de transparencia) para una categoría especificada. |
| [SetWrapMode](../../aspose.drawing.imaging/imageattributes/setwrapmode/#setwrapmode)(WrapMode) | Establece el modo de ajuste que se utiliza para decidir cómo mosaicar una textura a lo largo de una forma, o en los límites de la forma. Una textura se mosaica a lo largo de una forma para rellenarla cuando la textura es más pequeña que la forma que está rellenando. |
| [SetWrapMode](../../aspose.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_1)(WrapMode, Color) | Establece el modo de ajuste y el color utilizados para decidir cómo mosaicar una textura a lo largo de una forma, o en los límites de la forma. Una textura se mosaica a lo largo de una forma para rellenarla cuando la textura es más pequeña que la forma que está rellenando. |
| [SetWrapMode](../../aspose.drawing.imaging/imageattributes/setwrapmode/#setwrapmode_2)(WrapMode, Color, bool) | Establece el modo de ajuste y el color utilizados para decidir cómo mosaicar una textura a lo largo de una forma, o en los límites de la forma. Una textura se mosaica a lo largo de una forma para rellenarla cuando la textura es más pequeña que la forma que está rellenando. |

### Ver también

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


