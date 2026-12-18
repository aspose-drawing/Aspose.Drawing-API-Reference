---
title: "Enumeración PixelFormat"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Aspose.Drawing.Imaging.PixelFormat enum. Especifica el formato de los datos de color para cada píxel en la imagen."
type: docs
weight: 810
url: /es/net/aspose.drawing.imaging/pixelformat/
---
## PixelFormat enumeration

Especifica el formato de los datos de color para cada píxel en la imagen.

```csharp
public enum PixelFormat
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| Indexed | `65536` | Los datos de píxel contienen valores indexados por color, lo que significa que los valores son un índice a colores en la tabla de colores del sistema, en lugar de valores de color individuales. |
| Gdi | `131072` | Los datos de píxel contienen colores GDI. |
| Alpha | `262144` | Los datos de píxel contienen valores alfa que no están premultiplicados. |
| PAlpha | `524288` | El formato de píxel contiene valores alfa premultiplicados. |
| Extended | `1048576` | Valor reservado. |
| Canonical | `2097152` | El formato de píxel predeterminado es de 32 bits por píxel. El formato especifica una profundidad de color de 24 bits y un canal alfa de 8 bits. |
| Undefined | `0` | El formato de píxel no está definido. |
| DontCare | `0` | No se especifica un formato de píxel. |
| Format1bppIndexed | `196865` | Especifica que el formato de píxel es de 1 bit por píxel y que utiliza color indexado. Por lo tanto, la tabla de colores contiene dos colores. |
| Format4bppIndexed | `197634` | Especifica que el formato es de 4 bits por píxel, indexado. |
| Format8bppIndexed | `198659` | Especifica que el formato es de 8 bits por píxel, indexado. Por lo tanto, la tabla de colores contiene 256 colores. |
| Format16bppGrayScale | `1052676` | El formato de píxel es de 16 bits por píxel. La información de color especifica 65.536 tonos de gris. |
| Format16bppRgb555 | `135173` | Especifica que el formato es de 16 bits por píxel; se usan 5 bits para cada uno de los componentes rojo, verde y azul. El bit restante no se usa. |
| Format16bppRgb565 | `135174` | Especifica que el formato es de 16 bits por píxel; se usan 5 bits para el componente rojo, 6 bits para el componente verde y 5 bits para el componente azul. |
| Format16bppArgb1555 | `397319` | El formato de píxel es de 16 bits por píxel. La información de color especifica 32.768 tonos de color, de los cuales 5 bits son rojo, 5 bits son verde, 5 bits son azul y 1 bit es alfa. |
| Format24bppRgb | `137224` | Especifica que el formato es de 24 bits por píxel; se usan 8 bits para cada uno de los componentes rojo, verde y azul. |
| Format32bppRgb | `139273` | Especifica que el formato es de 32 bits por píxel; se usan 8 bits para cada uno de los componentes rojo, verde y azul. Los 8 bits restantes no se usan. |
| Format32bppArgb | `2498570` | Especifica que el formato es de 32 bits por píxel; se usan 8 bits para cada uno de los componentes alfa, rojo, verde y azul. |
| Format32bppPArgb | `925707` | Especifica que el formato es de 32 bits por píxel; se usan 8 bits para cada uno de los componentes alfa, rojo, verde y azul. Los componentes rojo, verde y azul están premultiplicados, según el componente alfa. |
| Format48bppRgb | `1060876` | Especifica que el formato es de 48 bits por píxel; se usan 16 bits para cada uno de los componentes rojo, verde y azul. |
| Format64bppArgb | `3424269` | Especifica que el formato es de 64 bits por píxel; se usan 16 bits para cada uno de los componentes alfa, rojo, verde y azul. |
| Format64bppPArgb | `1851406` | Especifica que el formato es de 64 bits por píxel; se usan 16 bits para cada uno de los componentes alfa, rojo, verde y azul. Los componentes rojo, verde y azul están premultiplicados según el componente alfa. |
| Max | `15` | El valor máximo para esta enumeración. |

### Ver también

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


