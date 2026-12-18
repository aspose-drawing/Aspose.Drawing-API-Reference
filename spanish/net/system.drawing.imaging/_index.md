---
title: "System.Drawing.Imaging"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "El espacio de nombres Imaging proporciona funcionalidad de imagen GDI avanzada. La funcionalidad gráfica básica es proporcionada por el espacio de nombres Drawing"
type: docs
weight: 40
url: /es/net/system.drawing.imaging/
---
El espacio de nombres Imaging proporciona funcionalidad avanzada de imágenes GDI+. La funcionalidad gráfica básica es proporcionada por el espacio de nombres Drawing.

## Clases

| Clase | Descripción |
| --- | --- |
| [BitmapData](./bitmapdata/) | Especifica los atributos de una imagen bitmap. La clase BitmapData es utilizada por los métodos LockBits y UnlockBits de la clase Bitmap. No heredable. |
| [ColorMap](./colormap/) | Define un mapa para convertir colores. Varios métodos de la clase ImageAttributes ajustan los colores de la imagen utilizando una tabla de remapeo de colores, que es una matriz de estructuras ColorMap. No heredable. |
| [ColorMatrix](./colormatrix/) | Define una matriz de 5 x 5 que contiene las coordenadas del espacio RGBA. Varios métodos de la clase ImageAttributes ajustan los colores de la imagen utilizando una matriz de colores. Esta clase no puede heredarse. |
| [ColorPalette](./colorpalette/) | Define una matriz de colores que forman una paleta de colores. Los colores son colores ARGB de 32 bits. No heredable. |
| [Encoder](./encoder/) | Un objeto Encoder encapsula un identificador global único (GUID) que identifica la categoría de un parámetro del codificador de imagen. |
| [EncoderParameter](./encoderparameter/) | Se utiliza para pasar un valor, o una matriz de valores, a un codificador de imagen. |
| [EncoderParameters](./encoderparameters/) | Encapsula una matriz de objetos EncoderParameter. |
| [FrameDimension](./framedimension/) | Proporciona propiedades que obtienen las dimensiones del fotograma de una imagen. No heredable. |
| [ImageAttributes](./imageattributes/) | Contiene información sobre cómo se manipulan los colores de bitmap y metafile durante el renderizado. |
| [ImageCodecInfo](./imagecodecinfo/) | La clase ImageCodecInfo proporciona los miembros de almacenamiento y métodos necesarios para recuperar toda la información pertinente sobre los codificadores y decodificadores de imagen instalados (llamados codecs). No heredable. |
| [ImageFormat](./imageformat/) | Especifica el formato de archivo de la imagen. No heredable. |
| [Metafile](./metafile/) | Define un metafile gráfico. Un metafile contiene registros que describen una secuencia de operaciones gráficas que pueden ser grabadas (construidas) y reproducidas (mostradas). Esta clase no es heredable. |
| [MetafileHeader](./metafileheader/) | Contiene atributos de un Metafile asociado. No heredable. |
| [MetaHeader](./metaheader/) | Contiene información sobre un metafile de formato Windows (WMF). |
| [PlayRecordCallback](./playrecordcallback/) | Este delegado no se usa. Para un ejemplo de enumeración de los registros de un metafile, vea [`EnumerateMetafile`](../system.drawing/graphics/enumeratemetafile/). |
| [PropertyItem](./propertyitem/) | Encapsula una propiedad de metadatos para ser incluida en un archivo de imagen. No heredable. |
| [WmfPlaceableFileHeader](./wmfplaceablefileheader/) | Define un metafile portable. No heredable. |
## Enumeración

| Enumeración | Descripción |
| --- | --- |
| [ColorAdjustType](./coloradjusttype/) | Especifica qué objetos GDI+ utilizan información de ajuste de color. |
| [ColorChannelFlag](./colorchannelflag/) | Especifica canales individuales en el espacio de color CMYK (cian, magenta, amarillo, negro). Esta enumeración es utilizada por los métodos [`SetOutputChannel`](../system.drawing.imaging/imageattributes/setoutputchannel/). |
| [ColorMatrixFlag](./colormatrixflag/) | Especifica los tipos de imágenes y colores que se verán afectados por la configuración de ajuste de color y escala de grises de un ImageAttributes. |
| [EmfPlusRecordType](./emfplusrecordtype/) | Especifica los métodos disponibles para usar con un metafile para leer y escribir comandos gráficos. |
| [EmfType](./emftype/) | Especifica la naturaleza de los registros que se colocan en un archivo Enhanced Metafile (EMF). Esta enumeración es utilizada por varios constructores en la clase Metafile. |
| [EncoderValue](./encodervalue/) | Se usa para especificar el valor del parámetro pasado a un codificador de imagen JPEG o TIFF al usar los métodos EncoderParameters) o EncoderParameters). |
| [ImageFlags](./imageflags/) | Especifica los atributos de los datos de píxel contenidos en un objeto [`Image`](../system.drawing/image/). La propiedad Flags devuelve un miembro de esta enumeración. Esta enumeración tiene un atributo FlagsAttribute que permite una combinación bit a bit de sus valores de miembro. |
| [ImageLockMode](./imagelockmode/) | Especifica los indicadores que se pasan al parámetro flags del método [`LockBits`](../system.drawing/bitmap/lockbits/). El método [`LockBits`](../system.drawing/bitmap/lockbits/) bloquea una parte de una imagen para que pueda leer o escribir los datos de píxel. |
| [MetafileFrameUnit](./metafileframeunit/) | Especifica la unidad de medida del rectángulo usado para dimensionar y posicionar un metafile. Esto se especifica durante la creación del objeto Metafile. |
| [MetafileType](./metafiletype/) | Especifica los tipos de metafiles. |
| [PixelFormat](./pixelformat/) | Especifica el formato de los datos de color para cada píxel en la imagen. |


