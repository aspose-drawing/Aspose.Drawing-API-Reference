---
title: "Enumeración CopyPixelOperation"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Enumeración System.Drawing.CopyPixelOperation. Determina cómo se combina el color de origen en una operación de copia de píxel con el color de destino para obtener un color final."
type: docs
weight: 120
url: /es/net/system.drawing/copypixeloperation/
---
## CopyPixelOperation enumeration

Determina cómo se combina el color de origen en una operación de copia de píxel con el color de destino para obtener un color final.

```csharp
public enum CopyPixelOperation
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| NoMirrorBitmap | `-2147483648` | El mapa de bits no está reflejado. |
| Blackness | `66` | El área de destino se rellena usando el color asociado al índice 0 en la paleta física. (Este color es negro para la paleta física predeterminada.) |
| NotSourceErase | `1114278` | Los colores de origen y destino se combinan usando el operador booleano `OR`, y luego el color resultante se invierte. |
| NotSourceCopy | `3342344` | El área de origen invertida se copia al destino. |
| SourceErase | `4457256` | Los colores invertidos del área de destino se combinan con los colores del área de origen usando el operador booleano `AND`. |
| DestinationInvert | `5570569` | El área de destino está invertida. |
| PatInvert | `5898313` | Los colores del pincel actualmente seleccionado en el contexto de dispositivo de destino se combinan con los colores del destino usando el operador booleano `XOR`. |
| SourceInvert | `6684742` | Los colores de las áreas de origen y destino se combinan usando el operador booleano `XOR`. |
| SourceAnd | `8913094` | Los colores de las áreas de origen y destino se combinan usando el operador booleano `AND`. |
| MergePaint | `12255782` | Los colores del área de origen invertida se fusionan con los colores del área de destino usando el operador booleano `OR`. |
| MergeCopy | `12583114` | Los colores del área de origen se fusionan con los colores del pincel seleccionado del contexto de dispositivo de destino usando el operador booleano `AND`. |
| SourceCopy | `13369376` | El área de origen se copia directamente al área de destino. |
| SourcePaint | `15597702` | Los colores de las áreas de origen y destino se combinan usando el operador booleano `OR`. |
| PatCopy | `15728673` | El pincel actualmente seleccionado en el contexto de dispositivo de destino se copia al mapa de bits de destino. |
| PatPaint | `16452105` | Los colores del pincel actualmente seleccionado en el contexto de dispositivo de destino se combinan con los colores del área de origen invertida usando el operador booleano `OR`. El resultado de esta operación se combina con los colores del área de destino usando el operador booleano `OR`. |
| Whiteness | `16711778` | El área de destino se rellena usando el color asociado al índice 1 en la paleta física. (Este color es blanco para la paleta física predeterminada.) |
| CaptureBlt | `1073741824` | Las ventanas que se superponen sobre su ventana se incluyen en la imagen resultante. Por defecto, la imagen contiene solo su ventana. Tenga en cuenta que generalmente esto no se puede usar para contextos de dispositivo de impresión. |

### Ver también

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


