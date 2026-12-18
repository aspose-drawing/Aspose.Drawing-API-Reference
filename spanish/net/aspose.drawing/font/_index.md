---
title: "Clase Font"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Clase Aspose.Drawing.Font. Define un formato particular para el texto que incluye la familia, el tamaño y los atributos de estilo de la fuente. Esta clase no puede heredarse"
type: docs
weight: 470
url: /es/net/aspose.drawing/font/
---
## Font class

Define un formato particular para el texto, incluyendo la familia tipográfica, el tamaño y los atributos de estilo. Esta clase no puede heredarse.

```csharp
public sealed class Font : IDisposable
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Font](font/#constructor)(Font, FontStyle) | Inicializa una nueva instancia de la clase `Font` que usa la fuente existente especificada y la enumeración FontStyle.. |
| [Font](font/#constructor_1)(FontFamily, float) | Inicializa una nueva instancia de la clase `Font`. |
| [Font](font/#constructor_7)(string, float) | Inicializa una nueva instancia de la clase `Font` usando un tamaño especificado. |
| [Font](font/#constructor_2)(FontFamily, float, FontStyle) | Inicializa una nueva instancia de la clase `Font` usando un tamaño y estilo especificados.. |
| [Font](font/#constructor_6)(FontFamily, float, GraphicsUnit) | Inicializa una nueva instancia de la clase `Font` usando un tamaño y unidad especificados. Establece el estilo a Regular. |
| [Font](font/#constructor_8)(string, float, FontStyle) | Inicializa una nueva instancia de la clase `Font` usando un tamaño y estilo especificados. |
| [Font](font/#constructor_12)(string, float, GraphicsUnit) | Inicializa una nueva instancia de la clase `Font` usando un tamaño y unidad especificados. El estilo se establece en Regular. |
| [Font](font/#constructor_3)(FontFamily, float, FontStyle, GraphicsUnit) | Inicializa una nueva instancia de la clase `Font` usando un tamaño, estilo y unidad especificados. |
| [Font](font/#constructor_9)(string, float, FontStyle, GraphicsUnit) | Inicializa una nueva instancia de la clase `Font` usando un tamaño, estilo y unidad especificados. |
| [Font](font/#constructor_4)(FontFamily, float, FontStyle, GraphicsUnit, byte) | Inicializa una nueva instancia de la clase `Font` usando un tamaño, estilo, unidad y conjunto de caracteres especificados.. |
| [Font](font/#constructor_10)(string, float, FontStyle, GraphicsUnit, byte) | Inicializa una nueva instancia de la clase `Font` usando un tamaño, estilo, unidad y conjunto de caracteres especificados. |
| [Font](font/#constructor_5)(FontFamily, float, FontStyle, GraphicsUnit, byte, bool) | Inicializa una nueva instancia de la clase `Font` usando un tamaño, estilo, unidad y conjunto de caracteres especificados.. |
| [Font](font/#constructor_11)(string, float, FontStyle, GraphicsUnit, byte, bool) | Inicializa una nueva instancia de la clase `Font` usando el tamaño, estilo, unidad y conjunto de caracteres especificados. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Bold](../../aspose.drawing/font/bold/) { get; } | Obtiene un valor que indica si esta Font está en negrita. |
| [FontFamily](../../aspose.drawing/font/fontfamily/) { get; } | Obtiene la FontFamily asociada a esta Font. |
| [GdiCharSet](../../aspose.drawing/font/gdicharset/) { get; } | Obtiene un valor byte que especifica el conjunto de caracteres GDI que usa esta Font. |
| [GdiVerticalFont](../../aspose.drawing/font/gdiverticalfont/) { get; } | Obtiene un valor que indica si esta Font se deriva de una fuente vertical GDI.. |
| [Height](../../aspose.drawing/font/height/) { get; } | Obtiene el interlineado de esta fuente. |
| [IsSystemFont](../../aspose.drawing/font/issystemfont/) { get; } | Obtiene un valor que indica si la fuente es miembro de SystemFonts. |
| [Italic](../../aspose.drawing/font/italic/) { get; } | Obtiene un valor que indica si esta Font está en cursiva. |
| [Name](../../aspose.drawing/font/name/) { get; } | Obtiene el nombre de la cara de esta Font. |
| [OriginalFontName](../../aspose.drawing/font/originalfontname/) { get; } | Obtiene el nombre de la fuente especificada originalmente. |
| [Size](../../aspose.drawing/font/size/) { get; } | Obtiene el tamaño em de esta Font medido en las unidades especificadas por la propiedad Unit. |
| [SizeInPoints](../../aspose.drawing/font/sizeinpoints/) { get; } | Obtiene el tamaño em, en puntos, de esta Font. |
| [Strikeout](../../aspose.drawing/font/strikeout/) { get; } | Obtiene un valor que indica si esta Font especifica una línea horizontal a través de la fuente. |
| [Style](../../aspose.drawing/font/style/) { get; } | Obtiene información de estilo para esta Fuente. |
| [SystemFontName](../../aspose.drawing/font/systemfontname/) { get; } | Obtiene el nombre de la fuente del sistema si la propiedad IsSystemFont devuelve true. |
| [Underline](../../aspose.drawing/font/underline/) { get; } | Obtiene un valor que indica si esta Fuente está subrayada. |
| [Unit](../../aspose.drawing/font/unit/) { get; } | Obtiene la unidad de medida para esta Fuente. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [Clone](../../aspose.drawing/font/clone/)() | Crea una copia exacta de esta Fuente. |
| [Dispose](../../aspose.drawing/font/dispose/)() | Libera todos los recursos utilizados por esta Fuente. |
| override [Equals](../../aspose.drawing/font/equals/)(object) | Indica si el objeto especificado es una Fuente y tiene los mismos valores de las propiedades FontFamily, GdiVerticalFont, GdiCharSet, Style, Size y Unit que esta Fuente. |
| override [GetHashCode](../../aspose.drawing/font/gethashcode/)() | Obtiene el código hash para esta Fuente. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight)() | Devuelve el interlineado, en píxeles, de esta fuente. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight_2)(float) | Devuelve la altura, en píxeles, de esta Fuente cuando se dibuja en un dispositivo con la resolución vertical especificada. |
| [GetHeight](../../aspose.drawing/font/getheight/#getheight_1)(Graphics) | Devuelve el interlineado, en la unidad actual de un Graphics especificado, de esta fuente. |
| override [ToString](../../aspose.drawing/font/tostring/)() | Devuelve una representación de cadena legible por humanos de esta Fuente. |

### Ver también

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


