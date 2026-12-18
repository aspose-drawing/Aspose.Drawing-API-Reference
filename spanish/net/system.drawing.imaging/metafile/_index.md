---
title: "Clase Metafile"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Clase System.Drawing.Imaging.Metafile. Define un metafile gráfico. Un metafile contiene registros que describen una secuencia de operaciones gráficas que pueden ser grabadas, construidas y reproducidas o mostradas. Esta clase no es heredable."
type: docs
weight: 790
url: /es/net/system.drawing.imaging/metafile/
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
| [Metafile](metafile/#constructor)(IntPtr, bool) | Inicializa una nueva instancia de la clase `Metafile` a partir del identificador especificado. |
| [Metafile](metafile/#constructor_1)(IntPtr, EmfType) | Inicializa una nueva instancia de la clase `Metafile` a partir del identificador especificado a un contexto de dispositivo y una enumeración EmfType que especifica el formato del Metafile. |
| [Metafile](metafile/#constructor_3)(Stream, IntPtr) | Inicializa una nueva instancia de la clase `Metafile` a partir del flujo de datos especificado y un identificador de Windows a un contexto de dispositivo. /&gt;. |
| [Metafile](metafile/#constructor_7)(string, IntPtr) | Inicializa una nueva instancia de la clase `Metafile` a partir del nombre de archivo especificado. |
| [Metafile](metafile/#constructor_4)(Stream, IntPtr, EmfType) | Inicializa una nueva instancia de la clase `Metafile` a partir del flujo de datos especificado, un identificador de Windows a un contexto de dispositivo y una enumeración EmfType que especifica el formato del Metafile. |
| [Metafile](metafile/#constructor_5)(Stream, IntPtr, RectangleF, MetafileFrameUnit, EmfType) | Inicializa una nueva instancia de la clase `Metafile` a partir del flujo de datos especificado, un identificador de Windows a un contexto de dispositivo y una enumeración EmfType que especifica el formato del Metafile. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Flags](../../system.drawing/image/flags/) { get; } | Obtiene el entero que representa una combinación bit a bit de [`ImageFlags`](../imageflags/) para esta Imagen. |
| override [FrameDimensionsList](../../system.drawing.imaging/metafile/framedimensionslist/) { get; } | Obtiene una matriz de GUID que representan las dimensiones de los fotogramas dentro de esta Image. |
| override [Height](../../system.drawing.imaging/metafile/height/) { get; } | Obtiene la altura, en píxeles, de este Metafile. |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | Obtiene la resolución horizontal, en píxeles por pulgada, de esta Image. |
| override [Palette](../../system.drawing.imaging/metafile/palette/) { get; set; } | Obtiene o establece la paleta de colores utilizada para esta Image. |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | Obtiene el ancho y la altura de esta imagen. |
| override [PixelFormat](../../system.drawing.imaging/metafile/pixelformat/) { get; } | Obtiene el formato de píxel para esta Image. |
| override [PropertyIdList](../../system.drawing.imaging/metafile/propertyidlist/) { get; } | Obtiene los ID de los elementos de propiedad almacenados en esta Image. |
| override [PropertyItems](../../system.drawing.imaging/metafile/propertyitems/) { get; } | Obtiene todos los elementos de propiedad (fragmentos de metadatos) almacenados en esta Image. |
| override [RawFormat](../../system.drawing.imaging/metafile/rawformat/) { get; } | Obtiene el formato de archivo de esta Image. |
| [Size](../../system.drawing/image/size/) { get; } | Obtiene el ancho y la altura, en píxeles, de esta imagen. |
| [Tag](../../system.drawing/image/tag/) { get; set; } | Obtiene o establece un objeto que proporciona datos adicionales sobre la imagen. |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | Obtiene la resolución vertical, en píxeles por pulgada, de esta Image. |
| override [Width](../../system.drawing.imaging/metafile/width/) { get; } | Obtiene el ancho, en píxeles, de este Metafile. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [Clone](../../system.drawing/image/clone/)() | Crea una copia exacta de esta Image. |
| virtual [Dispose](../../system.drawing/image/dispose/)() | Libera todos los recursos utilizados por esta Image. |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | Obtiene los límites de la imagen en la unidad especificada. |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | Devuelve el número de fotogramas de la dimensión especificada. |
| [GetHenhmetafile](../../system.drawing.imaging/metafile/gethenhmetafile/)() | Devuelve un identificador de Windows a un Metafile mejorado. |
| [GetMetafileHeader](../../system.drawing.imaging/metafile/getmetafileheader/)() | Devuelve el MetafileHeader asociado a este Metafile. |
| override [GetPropertyItem](../../system.drawing.imaging/metafile/getpropertyitem/)(int) | Obtiene el elemento de propiedad especificado de esta Image. |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Devuelve una miniatura para esta Image. |
| [PlayRecord](../../system.drawing.imaging/metafile/playrecord/)(EmfPlusRecordType, int, int, byte[]) | Reproduce un registro de metafile individual. |
| override [RemovePropertyItem](../../system.drawing.imaging/metafile/removepropertyitem/)(int) | Elimina el elemento de propiedad especificado de esta Image. |
| override [RotateFlip](../../system.drawing.imaging/metafile/rotateflip/)(RotateFlipType) | Este método rota, voltea o rota y voltea la Image. |
| [Save](../../system.drawing/image/save/)(string) | Guarda esta Image en el archivo o flujo especificado. |
| [Save](../../system.drawing/image/save/)(Stream, ImageFormat) | Guarda esta imagen en el flujo especificado en el formato especificado. |
| [Save](../../system.drawing/image/save/)(string, ImageFormat) | Guarda esta Image en el archivo especificado en el formato especificado. |
| [Save](../../system.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Guarda esta imagen en el flujo especificado, con el codificador especificado y los parámetros del codificador de imagen. |
| [Save](../../system.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Guarda esta Image en el archivo especificado, con el codificador especificado y los parámetros del codificador de imagen. |
| [SaveAdd](../../system.drawing/image/saveadd/)(EncoderParameters) | Agrega un fotograma al archivo o flujo especificado en una llamada previa a uno de los métodos Image.Save(...). Utilice este método para guardar fotogramas seleccionados de una imagen de varios fotogramas a otra imagen de varios fotogramas. |
| [SaveAdd](../../system.drawing/image/saveadd/)(Image, EncoderParameters) | Agrega un fotograma al archivo o flujo especificado en una llamada previa a uno de los métodos Image.Save(...). |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | Selecciona el fotograma especificado por la dimensión y el índice. |
| override [SetPropertyItem](../../system.drawing.imaging/metafile/setpropertyitem/)(PropertyItem) | Almacena un elemento de propiedad (parte de los metadatos) en esta Image. |
| static [GetMetafileHeader](../../system.drawing.imaging/metafile/getmetafileheader/#getmetafileheader)(Stream) | Devuelve el MetafileHeader asociado al Metafile especificado. |
| static [GetMetafileHeader](../../system.drawing.imaging/metafile/getmetafileheader/#getmetafileheader_1)(string) | Devuelve el MetafileHeader asociado al Metafile especificado. |

### Ver también

* class [Image](../../system.drawing/image/)
* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


