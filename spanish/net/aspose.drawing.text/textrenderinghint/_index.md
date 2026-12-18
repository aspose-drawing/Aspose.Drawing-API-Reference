---
title: "Enumeración TextRenderingHint"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Enumeración Aspose.Drawing.Text.TextRenderingHint. Especifica la calidad del renderizado de texto."
type: docs
weight: 1200
url: /es/net/aspose.drawing.text/textrenderinghint/
---
## TextRenderingHint enumeration

Especifica la calidad del renderizado de texto.

```csharp
public enum TextRenderingHint
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| SystemDefault | `0` | Cada carácter se dibuja usando su mapa de bits de glifo, con la sugerencia de renderizado predeterminada del sistema. El texto se dibujará usando cualquier configuración de suavizado de fuentes que el usuario haya seleccionado para el sistema. |
| SingleBitPerPixelGridFit | `1` | Cada carácter se dibuja usando su mapa de bits de glifo. El hinting se utiliza para mejorar la apariencia de los caracteres en los tallos y la curvatura. |
| SingleBitPerPixel | `2` | Cada carácter se dibuja usando su mapa de bits de glifo. No se usa hinting. |
| AntiAliasGridFit | `3` | Cada carácter se dibuja usando su mapa de bits de glifo antialiasado con hinting. Mucha mejor calidad gracias al antialiasing, pero con un mayor costo de rendimiento. |
| AntiAlias | `4` | Cada carácter se dibuja usando su mapa de bits de glifo antialiasado sin hinting. Mejor calidad gracias al antialiasing. Las diferencias de ancho de los trazos pueden ser notables porque el hinting está desactivado. |
| ClearTypeGridFit | `5` | Cada carácter se dibuja usando su mapa de bits de glifo ClearType con hinting. La configuración de mayor calidad. Se utiliza para aprovechar las características de fuentes ClearType. |

### Ver también

* namespace [Aspose.Drawing.Text](../../aspose.drawing.text/)
* assembly [Aspose.Drawing.Common](../../)


