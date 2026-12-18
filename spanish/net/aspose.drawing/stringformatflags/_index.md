---
title: "Enumeración StringFormatFlags"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Enumeración Aspose.Drawing.StringFormatFlags. Especifica la información de visualización y diseño para cadenas de texto"
type: docs
weight: 1100
url: /es/net/aspose.drawing/stringformatflags/
---
## StringFormatFlags enumeration

Especifica la información de visualización y diseño para cadenas de texto.

```csharp
[Flags]
public enum StringFormatFlags
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| DirectionRightToLeft | `1` | El texto se muestra de derecha a izquierda. |
| DirectionVertical | `2` | El texto está alineado verticalmente. |
| FitBlackBox | `4` | Se permite que partes de los caracteres sobresalgan del rectángulo de diseño de la cadena. Por defecto, los caracteres se reposicionan para evitar cualquier sobresaliente. |
| DisplayFormatControl | `20` | Los caracteres de control, como la marca de izquierda a derecha, se muestran en la salida con un glifo representativo. |
| NoFontFallback | `400` | Se desactiva la alternativa a fuentes alternas para caracteres no compatibles con la fuente solicitada. Cualquier carácter faltante se muestra con el glifo faltante de la fuente, usualmente un cuadrado abierto. |
| MeasureTrailingSpaces | `800` | Incluye el espacio final al final de cada línea. Por defecto, el rectángulo de límite devuelto por el método MeasureString excluye el espacio al final de cada línea. Establezca esta bandera para incluir ese espacio en la medición. |
| NoWrap | `1000` | Se desactiva el ajuste de texto entre líneas al formatear dentro de un rectángulo. Esta bandera se implica cuando se pasa un punto en lugar de un rectángulo, o cuando el rectángulo especificado tiene una longitud de línea cero. |
| LineLimit | `2000` | Solo se disponen líneas completas en el rectángulo de formato. Por defecto, el diseño continúa hasta el final del texto, o hasta que no haya más líneas visibles como resultado del recorte, lo que ocurra primero. Tenga en cuenta que la configuración predeterminada permite que la última línea quede parcialmente oculta por un rectángulo de formato que no es un múltiplo exacto de la altura de línea. Para asegurar que solo se vean líneas completas, especifique este valor y tenga cuidado de proporcionar un rectángulo de formato al menos tan alto como la altura de una línea. |
| NoClip | `4000` | Se permite que se muestren partes sobresalientes de glifos y texto sin ajustar que se extiendan fuera del rectángulo de formato. Por defecto, todo el texto y las partes de glifos que se extiendan fuera del rectángulo de formato se recortan. |

### Ver también

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


