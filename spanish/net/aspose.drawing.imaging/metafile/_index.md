---
title: "Clase Metafile"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Aspose.Drawing.Imaging.Metafile class. Define un metafile gráfico. Un metafile contiene registros que describen una secuencia de operaciones gráficas que pueden ser grabadas, construidas y reproducidas. Esta clase no es heredable"
type: docs
weight: 770
url: /es/net/aspose.drawing.imaging/metafile/
---
## Metafile class

Define un metafile gráfico. Un metafile contiene registros que describen una secuencia de operaciones gráficas que pueden ser grabadas (construidas) y reproducidas (mostradas). Esta clase no es heredable.

```csharp
public sealed class Metafile : Image
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Metafile](metafile/#constructor_2)(Stream) | Inicializa una nueva instancia de la clase `Metafile` a partir del flujo de datos especificado. |
| [Metafile](metafile/#constructor_6)(string) | Inicializa una nueva instancia de la clase `Metafile` a partir del nombre de archivo especificado. |
| [Metafile](metafile/#constructor_1)(IntPtr, bool) | Inicializa una nueva instancia de la clase `Metafile` a partir del identificador especificado. |
| [Metafile](metafile/#constructor)(IntPtr, EmfType) | Inicializa una nueva instancia de la clase `Metafile` a partir del identificador especificado a un contexto de dispositivo y una enumeración EmfType que especifica el formato del Metafile. |
| [Metafile](metafile/#constructor_3)(Stream, IntPtr) | Inicializa una nueva instancia de la clase `Metafile` a partir del flujo de datos especificado y un identificador de Windows a un contexto de dispositivo. /&gt;. |
| [Metafile](metafile/#constructor_7)(string, IntPtr) | Inicializa una nueva instancia de la clase `Metafile` a partir del nombre de archivo especificado. |
| [Metafile](metafile/#constructor_4)(Stream, IntPtr, EmfType) | Inicializa una nueva instancia de la clase `Metafile` a partir del flujo de datos especificado, un identificador de Windows a un contexto de dispositivo y una enumeración EmfType que especifica el formato del Metafile. |
| [Metafile](metafile/#constructor_5)(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) | Inicializa una nueva instancia de la clase `Metafile` a partir del flujo de datos especificado, un identificador de Windows a un contexto de dispositivo y una enumeración EmfType que especifica el formato del Metafile. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Obtiene el entero que representa una combinación bit a bit de [`ImageFlags`](../imageflags/) para esta Imagen. |
| override [FrameDimensionsList](../../aspose.drawing.imaging/metafile/framedimensionslist/) { get; } | Obtiene una matriz de GUID que representan las dimensiones de los fotogramas dentro de esta Image. |
| override [Height](../../aspose.drawing.imaging/metafile/height/) { get; } | Obtiene la altura, en píxeles, de este Metafile. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Obtiene la resolución horizontal, en píxeles por pulgada, de esta Image. |
| override [Palette](../../aspose.drawing.imaging/metafile/palette/) { get; set; } | Obtiene o establece la paleta de colores utilizada para esta Image. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Obtiene el ancho y la altura de esta imagen. |
| override [PixelFormat](../../aspose.drawing.imaging/metafile/pixelformat/) { get; } | Obtiene el formato de píxel para esta Image. |
| override [PropertyIdList](../../aspose.drawing.imaging/metafile/propertyidlist/) { get; } | Obtiene los ID de los elementos de propiedad almacenados en esta Image. |
| override [PropertyItems](../../aspose.drawing.imaging/metafile/propertyitems/) { get; } | Obtiene todos los elementos de propiedad (fragmentos de metadatos) almacenados en esta Image. |
| override [RawFormat](../../aspose.drawing.imaging/metafile/rawformat/) { get; } | Obtiene el formato de archivo de esta Image. |
| [Size](../../aspose.drawing/image/size/) { get; } | Obtiene el ancho y la altura, en píxeles, de esta imagen. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Obtiene o establece un objeto que proporciona datos adicionales sobre la imagen. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Obtiene la resolución vertical, en píxeles por pulgada, de esta Image. |
| override [Width](../../aspose.drawing.imaging/metafile/width/) { get; } | Obtiene el ancho, en píxeles, de este Metafile. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | Crea una copia exacta de esta Image. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Libera todos los recursos utilizados por esta Image. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Obtiene los límites de la imagen en la unidad especificada. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Devuelve el número de fotogramas de la dimensión especificada. |
| [GetHenhmetafile](../../aspose.drawing.imaging/metafile/gethenhmetafile/)() | Devuelve un identificador de Windows a un Metafile mejorado. |
| [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/)() | Devuelve el MetafileHeader asociado a este Metafile. |
| override [GetPropertyItem](../../aspose.drawing.imaging/metafile/getpropertyitem/)(int) | Obtiene el elemento de propiedad especificado de esta Image. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Devuelve una miniatura para esta Image. |
| [PlayRecord](../../aspose.drawing.imaging/metafile/playrecord/)(EmfPlusRecordType, int, int, byte[]) | Reproduce un registro de metafile individual. |
| override [RemovePropertyItem](../../aspose.drawing.imaging/metafile/removepropertyitem/)(int) | Elimina el elemento de propiedad especificado de esta Image. |
| override [RotateFlip](../../aspose.drawing.imaging/metafile/rotateflip/)(RotateFlipType) | Este método rota, voltea o rota y voltea la Image. |
| [Save](../../aspose.drawing/image/save/)(string) | Guarda esta Image en el archivo o flujo especificado. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | Guarda esta imagen en el flujo especificado en el formato especificado. |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | Guarda esta Image en el archivo especificado en el formato especificado. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Guarda esta imagen en el flujo especificado, con el codificador especificado y los parámetros del codificador de imagen. |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Guarda esta Image en el archivo especificado, con el codificador especificado y los parámetros del codificador de imagen. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | Agrega un fotograma al archivo o flujo especificado en una llamada previa a uno de los métodos Image.Save(...). Utilice este método para guardar fotogramas seleccionados de una imagen de varios fotogramas a otra imagen de varios fotogramas. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | Agrega un fotograma al archivo o flujo especificado en una llamada previa a uno de los métodos Image.Save(...). |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Selecciona el fotograma especificado por la dimensión y el índice. |
| override [SetPropertyItem](../../aspose.drawing.imaging/metafile/setpropertyitem/)(PropertyItem) | Almacena un elemento de propiedad (parte de los metadatos) en esta Image. |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader)(Stream) | Devuelve el MetafileHeader asociado al Metafile especificado. |
| static [GetMetafileHeader](../../aspose.drawing.imaging/metafile/getmetafileheader/#getmetafileheader_1)(string) | Devuelve el MetafileHeader asociado al Metafile especificado. |

### Ver también

* class [Image](../../aspose.drawing/image/)
* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


