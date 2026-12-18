---
title: "Clase Image"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Aspose.Drawing.Image class. Una clase base abstracta que proporciona funcionalidad para las clases derivadas Bitmap y Metafile"
type: docs
weight: 550
url: /es/net/aspose.drawing/image/
---
## Image class

Una clase base abstracta que proporciona funcionalidad para las clases derivadas de Bitmap y Metafile.

```csharp
public abstract class Image : IDisposable
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Image](image/)() | Inicializa una nueva instancia de la clase `Image`. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Obtiene el entero que representa una combinación bit a bit de [`ImageFlags`](../../aspose.drawing.imaging/imageflags/) para esta Image. |
| abstract [FrameDimensionsList](../../aspose.drawing/image/framedimensionslist/) { get; } | Obtiene una matriz de GUID que representan las dimensiones de los fotogramas dentro de esta Image. |
| abstract [Height](../../aspose.drawing/image/height/) { get; } | Obtiene la altura, en píxeles, de esta Image. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Obtiene la resolución horizontal, en píxeles por pulgada, de esta Image. |
| abstract [Palette](../../aspose.drawing/image/palette/) { get; set; } | Obtiene o establece la paleta de colores utilizada para esta Image. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Obtiene el ancho y la altura de esta imagen. |
| abstract [PixelFormat](../../aspose.drawing/image/pixelformat/) { get; } | Obtiene el formato de píxel para esta Image. |
| abstract [PropertyIdList](../../aspose.drawing/image/propertyidlist/) { get; } | Obtiene los ID de los elementos de propiedad almacenados en esta Image. |
| abstract [PropertyItems](../../aspose.drawing/image/propertyitems/) { get; } | Obtiene todos los elementos de propiedad (fragmentos de metadatos) almacenados en esta Image. |
| abstract [RawFormat](../../aspose.drawing/image/rawformat/) { get; } | Obtiene el formato de archivo de esta Image. |
| [Size](../../aspose.drawing/image/size/) { get; } | Obtiene el ancho y la altura, en píxeles, de esta imagen. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Obtiene o establece un objeto que proporciona datos adicionales sobre la imagen. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Obtiene la resolución vertical, en píxeles por pulgada, de esta Image. |
| abstract [Width](../../aspose.drawing/image/width/) { get; } | Obtiene el ancho, en píxeles, de esta Image. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [FromFile](../../aspose.drawing/image/fromfile/)(string) | Crea una Image a partir del archivo especificado. |
| static [FromStream](../../aspose.drawing/image/fromstream/#fromstream)(Stream) | Crea una Image a partir del flujo de datos especificado. |
| static [FromStream](../../aspose.drawing/image/fromstream/#fromstream_1)(Stream, bool) | Crea una Image a partir del flujo de datos especificado, opcionalmente usando la información de gestión de color incrustada en ese flujo. |
| [Clone](../../aspose.drawing/image/clone/)() | Crea una copia exacta de esta Image. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Libera todos los recursos utilizados por esta Image. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Obtiene los límites de la imagen en la unidad especificada. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Devuelve el número de fotogramas de la dimensión especificada. |
| abstract [GetPropertyItem](../../aspose.drawing/image/getpropertyitem/)(int) | Obtiene el elemento de propiedad especificado de esta Image. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Devuelve una miniatura para esta Image. |
| abstract [RemovePropertyItem](../../aspose.drawing/image/removepropertyitem/)(int) | Elimina el elemento de propiedad especificado de esta Image. |
| abstract [RotateFlip](../../aspose.drawing/image/rotateflip/)(RotateFlipType) | Este método rota, voltea o rota y voltea la Image. |
| [Save](../../aspose.drawing/image/save/#save_2)(string) | Guarda esta Image en el archivo o flujo especificado. |
| [Save](../../aspose.drawing/image/save/#save_1)(Stream, ImageFormat) | Guarda esta imagen en el flujo especificado en el formato especificado. |
| [Save](../../aspose.drawing/image/save/#save_4)(string, ImageFormat) | Guarda esta Image en el archivo especificado en el formato especificado. |
| [Save](../../aspose.drawing/image/save/#save)(Stream, ImageCodecInfo, EncoderParameters) | Guarda esta imagen en el flujo especificado, con el codificador especificado y los parámetros del codificador de imagen. |
| [Save](../../aspose.drawing/image/save/#save_3)(string, ImageCodecInfo, EncoderParameters) | Guarda esta Image en el archivo especificado, con el codificador especificado y los parámetros del codificador de imagen. |
| [SaveAdd](../../aspose.drawing/image/saveadd/#saveadd_1)(EncoderParameters) | Agrega un fotograma al archivo o flujo especificado en una llamada previa a uno de los métodos Image.Save(...). Utilice este método para guardar fotogramas seleccionados de una imagen de varios fotogramas a otra imagen de varios fotogramas. |
| [SaveAdd](../../aspose.drawing/image/saveadd/#saveadd)(Image, EncoderParameters) | Agrega un fotograma al archivo o flujo especificado en una llamada previa a uno de los métodos Image.Save(...). |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Selecciona el fotograma especificado por la dimensión y el índice. |
| abstract [SetPropertyItem](../../aspose.drawing/image/setpropertyitem/)(PropertyItem) | Almacena un elemento de propiedad (parte de los metadatos) en esta Image. |
| static [FromHbitmap](../../aspose.drawing/image/fromhbitmap/)(IntPtr) | Crea un Bitmap a partir de un manejador a un bitmap GDI. |
| static [GetPixelFormatSize](../../aspose.drawing/image/getpixelformatsize/)(PixelFormat) | Devuelve la profundidad de color, en número de bits por píxel, del formato de píxel especificado. |
| static [IsAlphaPixelFormat](../../aspose.drawing/image/isalphapixelformat/)(PixelFormat) | Devuelve un valor que indica si el formato de píxel para esta Image contiene información alfa. |

## Otros miembros

| Nombre | Descripción |
| --- | --- |
| delegate [GetThumbnailImageAbort](../../aspose.drawing/image.getthumbnailimageabort) | Proporciona un método de devolución de llamada para determinar cuándo el método [`GetThumbnailImage`](./getthumbnailimage/) debe cancelar prematuramente la ejecución. |

### Ver también

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


