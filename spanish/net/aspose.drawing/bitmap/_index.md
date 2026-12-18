---
title: "Clase Bitmap"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Clase Aspose.Drawing.Bitmap. Encapsula un mapa de bits que consta de los datos de píxeles de una imagen gráfica y sus atributos. Un Bitmap es un objeto utilizado para trabajar con imágenes definidas por datos de píxeles."
type: docs
weight: 10
url: /es/net/aspose.drawing/bitmap/
---
## Bitmap class

Encapsula un mapa de bits, que consiste en los datos de píxeles de una imagen gráfica y sus atributos. Un `Bitmap` es un objeto usado para trabajar con imágenes definidas por datos de píxeles.

```csharp
public class Bitmap : Image
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Bitmap](bitmap/#constructor)(Image) | Inicializa una nueva instancia de la clase `Bitmap` a partir de la imagen existente especificada. |
| [Bitmap](bitmap/#constructor_6)(Stream) | Inicializa una nueva instancia de la clase `Bitmap` a partir del flujo de datos especificado. |
| [Bitmap](bitmap/#constructor_8)(string) | Inicializa una nueva instancia de la clase `Bitmap` a partir del archivo especificado. |
| [Bitmap](bitmap/#constructor_1)(Image, Size) | Inicializa una nueva instancia de la clase `Bitmap` a partir de la imagen existente especificada, escalada al tamaño especificado. |
| [Bitmap](bitmap/#constructor_3)(int, int) | Inicializa una nueva instancia de la clase `Bitmap` con el tamaño especificado. |
| [Bitmap](bitmap/#constructor_7)(Stream, bool) | Inicializa una nueva instancia de la clase `Bitmap` a partir del flujo de datos especificado. |
| [Bitmap](bitmap/#constructor_9)(string, bool) | Inicializa una nueva instancia de la clase `Bitmap` a partir del archivo especificado. |
| [Bitmap](bitmap/#constructor_2)(Image, int, int) | Inicializa una nueva instancia de la clase `Bitmap` a partir de la imagen existente especificada, escalada al tamaño especificado. |
| [Bitmap](bitmap/#constructor_4)(int, int, PixelFormat) | Inicializa una nueva instancia de la clase `Bitmap` con el tamaño y formato especificados. |
| [Bitmap](bitmap/#constructor_5)(int, int, int, PixelFormat, int[]) | Inicializa una nueva instancia de la clase `Bitmap` con el tamaño y los datos de píxeles especificados. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Flags](../../aspose.drawing/image/flags/) { get; } | Obtiene el entero que representa una combinación bit a bit de [`ImageFlags`](../../aspose.drawing.imaging/imageflags/) para esta Image. |
| override [FrameDimensionsList](../../aspose.drawing/bitmap/framedimensionslist/) { get; } | Obtiene una matriz de GUID que representan las dimensiones de los fotogramas dentro de esta Image. |
| override [Height](../../aspose.drawing/bitmap/height/) { get; } | Obtiene la altura, en píxeles, de este Bitmap. |
| [HorizontalResolution](../../aspose.drawing/image/horizontalresolution/) { get; } | Obtiene la resolución horizontal, en píxeles por pulgada, de esta Image. |
| override [Palette](../../aspose.drawing/bitmap/palette/) { get; set; } | Obtiene o establece la paleta de colores utilizada para esta Image. |
| [PhysicalDimension](../../aspose.drawing/image/physicaldimension/) { get; } | Obtiene el ancho y la altura de esta imagen. |
| override [PixelFormat](../../aspose.drawing/bitmap/pixelformat/) { get; } | Obtiene el formato de píxel para esta Image. |
| override [PropertyIdList](../../aspose.drawing/bitmap/propertyidlist/) { get; } | Obtiene los ID de los elementos de propiedad almacenados en esta Image. |
| override [PropertyItems](../../aspose.drawing/bitmap/propertyitems/) { get; } | Obtiene todos los elementos de propiedad (fragmentos de metadatos) almacenados en esta Image. |
| override [RawFormat](../../aspose.drawing/bitmap/rawformat/) { get; } | Obtiene el formato de archivo de esta Image. |
| [Size](../../aspose.drawing/image/size/) { get; } | Obtiene el ancho y la altura, en píxeles, de esta imagen. |
| [Tag](../../aspose.drawing/image/tag/) { get; set; } | Obtiene o establece un objeto que proporciona datos adicionales sobre la imagen. |
| [VerticalResolution](../../aspose.drawing/image/verticalresolution/) { get; } | Obtiene la resolución vertical, en píxeles por pulgada, de esta Image. |
| override [Width](../../aspose.drawing/bitmap/width/) { get; } | Obtiene el ancho, en píxeles, de este Bitmap. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [Clone](../../aspose.drawing/image/clone/)() | Crea una copia exacta de esta Image. |
| [Clone](../../aspose.drawing/bitmap/clone/#clone)(Rectangle, PixelFormat) | Crea una copia de la sección de este Bitmap definida por la estructura Rectangle y con una enumeración PixelFormat especificada. |
| [Clone](../../aspose.drawing/bitmap/clone/#clone_1)(RectangleF, PixelFormat) | Crea una copia de la sección de este Bitmap definida con una enumeración PixelFormat especificada. |
| virtual [Dispose](../../aspose.drawing/image/dispose/)() | Libera todos los recursos utilizados por esta Image. |
| [GetBounds](../../aspose.drawing/image/getbounds/)(ref GraphicsUnit) | Obtiene los límites de la imagen en la unidad especificada. |
| [GetFrameCount](../../aspose.drawing/image/getframecount/)(FrameDimension) | Devuelve el número de fotogramas de la dimensión especificada. |
| [GetPixel](../../aspose.drawing/bitmap/getpixel/)(int, int) | Obtiene el color del píxel especificado en este Bitmap. |
| override [GetPropertyItem](../../aspose.drawing/bitmap/getpropertyitem/)(int) | Obtiene el elemento de propiedad especificado de esta Image. |
| [GetThumbnailImage](../../aspose.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Devuelve una miniatura para esta Image. |
| [LockBits](../../aspose.drawing/bitmap/lockbits/)(Rectangle, ImageLockMode, PixelFormat) | Bloquea un Bitmap en la memoria del sistema. |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent)() | Hace que el color especificado sea transparente para este Bitmap. |
| [MakeTransparent](../../aspose.drawing/bitmap/maketransparent/#maketransparent_1)(Color) | Hace que el color especificado sea transparente para este Bitmap. |
| [ReadArgb32Pixels](../../aspose.drawing/bitmap/readargb32pixels/)(int[]) | Lee los píxeles del bitmap en formato ARGB32 en la matriz proporcionada. |
| override [RemovePropertyItem](../../aspose.drawing/bitmap/removepropertyitem/)(int) | Elimina el elemento de propiedad especificado de esta Image. |
| override [RotateFlip](../../aspose.drawing/bitmap/rotateflip/)(RotateFlipType) | Este método rota, voltea o rota y voltea la Image. |
| [Save](../../aspose.drawing/image/save/)(string) | Guarda esta Image en el archivo o flujo especificado. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageFormat) | Guarda esta imagen en el flujo especificado en el formato especificado. |
| [Save](../../aspose.drawing/image/save/)(string, ImageFormat) | Guarda esta Image en el archivo especificado en el formato especificado. |
| [Save](../../aspose.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Guarda esta imagen en el flujo especificado, con el codificador especificado y los parámetros del codificador de imagen. |
| [Save](../../aspose.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Guarda esta Image en el archivo especificado, con el codificador especificado y los parámetros del codificador de imagen. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(EncoderParameters) | Agrega un fotograma al archivo o flujo especificado en una llamada previa a uno de los métodos Image.Save(...). Utilice este método para guardar fotogramas seleccionados de una imagen de varios fotogramas a otra imagen de varios fotogramas. |
| [SaveAdd](../../aspose.drawing/image/saveadd/)(Image, EncoderParameters) | Agrega un fotograma al archivo o flujo especificado en una llamada previa a uno de los métodos Image.Save(...). |
| [SelectActiveFrame](../../aspose.drawing/image/selectactiveframe/)(FrameDimension, int) | Selecciona el fotograma especificado por la dimensión y el índice. |
| [SetPixel](../../aspose.drawing/bitmap/setpixel/)(int, int, Color) | Establece el color del píxel especificado en este Bitmap. |
| override [SetPropertyItem](../../aspose.drawing/bitmap/setpropertyitem/)(PropertyItem) | Almacena un elemento de propiedad (parte de los metadatos) en esta Image. |
| [SetResolution](../../aspose.drawing/bitmap/setresolution/)(float, float) | Establece la resolución para este Bitmap. |
| [UnlockBits](../../aspose.drawing/bitmap/unlockbits/)(BitmapData) | Desbloquea este Bitmap de la memoria del sistema. |
| [WriteArgb32Pixels](../../aspose.drawing/bitmap/writeargb32pixels/)(int[]) | Escribe píxeles en el bitmap. |

### Ver también

* class [Image](../image/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


