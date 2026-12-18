---
title: "Clase Bitmap"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Clase System.Drawing.Bitmap. Encapsula un mapa de bits que consiste en los datos de píxeles de una imagen gráfica y sus atributos. Un Bitmap es un objeto usado para trabajar con imágenes definidas por datos de píxeles."
type: docs
weight: 40
url: /es/net/system.drawing/bitmap/
---
## Bitmap class

Encapsula un mapa de bits, que consiste en los datos de píxeles de una imagen gráfica y sus atributos. Un `Bitmap` es un objeto usado para trabajar con imágenes definidas por datos de píxeles.

```csharp
public class Bitmap : Image
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Bitmap](bitmap/#constructor_3)(Image) | Inicializa una nueva instancia de la clase `Bitmap` a partir de la imagen existente especificada. |
| [Bitmap](bitmap/#constructor_6)(Stream) | Inicializa una nueva instancia de la clase `Bitmap` a partir del flujo de datos especificado. |
| [Bitmap](bitmap/#constructor_8)(string) | Inicializa una nueva instancia de la clase `Bitmap` a partir del archivo especificado. |
| [Bitmap](bitmap/#constructor_5)(Image, Size) | Inicializa una nueva instancia de la clase `Bitmap` a partir de la imagen existente especificada, escalada al tamaño especificado. |
| [Bitmap](bitmap/#constructor)(int, int) | Inicializa una nueva instancia de la clase `Bitmap` con el tamaño especificado. |
| [Bitmap](bitmap/#constructor_7)(Stream, bool) | Inicializa una nueva instancia de la clase `Bitmap` a partir del flujo de datos especificado. |
| [Bitmap](bitmap/#constructor_9)(string, bool) | Inicializa una nueva instancia de la clase `Bitmap` a partir del archivo especificado. |
| [Bitmap](bitmap/#constructor_4)(Image, int, int) | Inicializa una nueva instancia de la clase `Bitmap` a partir de la imagen existente especificada, escalada al tamaño especificado. |
| [Bitmap](bitmap/#constructor_2)(int, int, PixelFormat) | Inicializa una nueva instancia de la clase `Bitmap` con el tamaño y formato especificados. |
| [Bitmap](bitmap/#constructor_1)(int, int, int, PixelFormat, int[]) | Inicializa una nueva instancia de la clase `Bitmap` con el tamaño y los datos de píxeles especificados. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Flags](../../system.drawing/image/flags/) { get; } | Obtiene el entero que representa una combinación bit a bit de [`ImageFlags`](../../system.drawing.imaging/imageflags/) para esta Image. |
| override [FrameDimensionsList](../../system.drawing/bitmap/framedimensionslist/) { get; } | Obtiene una matriz de GUID que representan las dimensiones de los fotogramas dentro de esta Image. |
| override [Height](../../system.drawing/bitmap/height/) { get; } | Obtiene la altura, en píxeles, de este Bitmap. |
| [HorizontalResolution](../../system.drawing/image/horizontalresolution/) { get; } | Obtiene la resolución horizontal, en píxeles por pulgada, de esta Image. |
| override [Palette](../../system.drawing/bitmap/palette/) { get; set; } | Obtiene o establece la paleta de colores utilizada para esta Image. |
| [PhysicalDimension](../../system.drawing/image/physicaldimension/) { get; } | Obtiene el ancho y la altura de esta imagen. |
| override [PixelFormat](../../system.drawing/bitmap/pixelformat/) { get; } | Obtiene el formato de píxel para esta Image. |
| override [PropertyIdList](../../system.drawing/bitmap/propertyidlist/) { get; } | Obtiene los ID de los elementos de propiedad almacenados en esta Image. |
| override [PropertyItems](../../system.drawing/bitmap/propertyitems/) { get; } | Obtiene todos los elementos de propiedad (fragmentos de metadatos) almacenados en esta Image. |
| override [RawFormat](../../system.drawing/bitmap/rawformat/) { get; } | Obtiene el formato de archivo de esta Image. |
| [Size](../../system.drawing/image/size/) { get; } | Obtiene el ancho y la altura, en píxeles, de esta imagen. |
| [Tag](../../system.drawing/image/tag/) { get; set; } | Obtiene o establece un objeto que proporciona datos adicionales sobre la imagen. |
| [VerticalResolution](../../system.drawing/image/verticalresolution/) { get; } | Obtiene la resolución vertical, en píxeles por pulgada, de esta Image. |
| override [Width](../../system.drawing/bitmap/width/) { get; } | Obtiene el ancho, en píxeles, de este Bitmap. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [Clone](../../system.drawing/image/clone/)() | Crea una copia exacta de esta Image. |
| [Clone](../../system.drawing/bitmap/clone/#clone)(Rectangle, PixelFormat) | Crea una copia de la sección de este Bitmap definida por la estructura Rectangle y con una enumeración PixelFormat especificada. |
| [Clone](../../system.drawing/bitmap/clone/#clone_1)(RectangleF, PixelFormat) | Crea una copia de la sección de este Bitmap definida con una enumeración PixelFormat especificada. |
| virtual [Dispose](../../system.drawing/image/dispose/)() | Libera todos los recursos utilizados por esta Image. |
| [GetBounds](../../system.drawing/image/getbounds/)(ref GraphicsUnit) | Obtiene los límites de la imagen en la unidad especificada. |
| [GetFrameCount](../../system.drawing/image/getframecount/)(FrameDimension) | Devuelve el número de fotogramas de la dimensión especificada. |
| [GetPixel](../../system.drawing/bitmap/getpixel/)(int, int) | Obtiene el color del píxel especificado en este Bitmap. |
| override [GetPropertyItem](../../system.drawing/bitmap/getpropertyitem/)(int) | Obtiene el elemento de propiedad especificado de esta Image. |
| [GetThumbnailImage](../../system.drawing/image/getthumbnailimage/)(int, int, GetThumbnailImageAbort, IntPtr) | Devuelve una miniatura para esta Image. |
| [LockBits](../../system.drawing/bitmap/lockbits/)(Rectangle, ImageLockMode, PixelFormat) | Bloquea un Bitmap en la memoria del sistema. |
| [MakeTransparent](../../system.drawing/bitmap/maketransparent/#maketransparent)() | Hace que el color especificado sea transparente para este Bitmap. |
| [MakeTransparent](../../system.drawing/bitmap/maketransparent/#maketransparent_1)(Color) | Hace que el color especificado sea transparente para este Bitmap. |
| [ReadArgb32Pixels](../../system.drawing/bitmap/readargb32pixels/)(int[]) | Lee los píxeles del bitmap en formato ARGB32 en la matriz proporcionada. |
| override [RemovePropertyItem](../../system.drawing/bitmap/removepropertyitem/)(int) | Elimina el elemento de propiedad especificado de esta Image. |
| override [RotateFlip](../../system.drawing/bitmap/rotateflip/)(RotateFlipType) | Este método rota, voltea o rota y voltea la Image. |
| [Save](../../system.drawing/image/save/)(string) | Guarda esta Image en el archivo o flujo especificado. |
| [Save](../../system.drawing/image/save/)(Stream, ImageFormat) | Guarda esta imagen en el flujo especificado en el formato especificado. |
| [Save](../../system.drawing/image/save/)(string, ImageFormat) | Guarda esta Image en el archivo especificado en el formato especificado. |
| [Save](../../system.drawing/image/save/)(Stream, ImageCodecInfo, EncoderParameters) | Guarda esta imagen en el flujo especificado, con el codificador especificado y los parámetros del codificador de imagen. |
| [Save](../../system.drawing/image/save/)(string, ImageCodecInfo, EncoderParameters) | Guarda esta Image en el archivo especificado, con el codificador especificado y los parámetros del codificador de imagen. |
| [SaveAdd](../../system.drawing/image/saveadd/)(EncoderParameters) | Agrega un fotograma al archivo o flujo especificado en una llamada previa a uno de los métodos Image.Save(...). Utilice este método para guardar fotogramas seleccionados de una imagen de varios fotogramas a otra imagen de varios fotogramas. |
| [SaveAdd](../../system.drawing/image/saveadd/)(Image, EncoderParameters) | Agrega un fotograma al archivo o flujo especificado en una llamada previa a uno de los métodos Image.Save(...). |
| [SelectActiveFrame](../../system.drawing/image/selectactiveframe/)(FrameDimension, int) | Selecciona el fotograma especificado por la dimensión y el índice. |
| [SetPixel](../../system.drawing/bitmap/setpixel/)(int, int, Color) | Establece el color del píxel especificado en este Bitmap. |
| override [SetPropertyItem](../../system.drawing/bitmap/setpropertyitem/)(PropertyItem) | Almacena un elemento de propiedad (parte de los metadatos) en esta Image. |
| [SetResolution](../../system.drawing/bitmap/setresolution/)(float, float) | Establece la resolución para este Bitmap. |
| [UnlockBits](../../system.drawing/bitmap/unlockbits/)(BitmapData) | Desbloquea este Bitmap de la memoria del sistema. |
| [WriteArgb32Pixels](../../system.drawing/bitmap/writeargb32pixels/)(int[]) | Escribe píxeles en el bitmap. |

### Ver también

* class [Image](../image/)
* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


