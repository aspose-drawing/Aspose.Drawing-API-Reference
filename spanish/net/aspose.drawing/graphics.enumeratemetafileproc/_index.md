---
title: "Delegado Graphics.EnumerateMetafileProc"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Proporciona un método de devolución de llamada para el método EnumerateMetafile"
type: docs
weight: 520
url: /es/net/aspose.drawing/graphics.enumeratemetafileproc/
---
## Graphics.EnumerateMetafileProc delegate

Proporciona un método de devolución de llamada para el método [`EnumerateMetafile`](../graphics/enumeratemetafile/).

```csharp
public delegate bool EnumerateMetafileProc(EmfPlusRecordType recordType, int flags, int dataSize, 
    IntPtr data, PlayRecordCallback callbackData);
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| recordType | EmfPlusRecordType | Miembro de la enumeración [`EmfPlusRecordType`](../../aspose.drawing.imaging/emfplusrecordtype/) que especifica el tipo de registro de metafile. |
| banderas | Int32 | Conjunto de banderas que especifican los atributos del registro. |
| dataSize | Int32 | Número de bytes en los datos del registro. |
| data | IntPtr | Puntero a un búfer que contiene los datos del registro. |
| callbackData | PlayRecordCallback | El argumento no se utiliza. |

### Valor de retorno

Devuelve true si desea continuar enumerando los registros; de lo contrario, false.

### Ver también

* enum [EmfPlusRecordType](../../aspose.drawing.imaging/emfplusrecordtype/)
* delegate [PlayRecordCallback](../../aspose.drawing.imaging/playrecordcallback/)
* class [Graphics](../graphics/)
* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


