---
title: "Clase StringFormat"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Aspose.Drawing.StringFormat class. Encapsula información de diseño de texto como alineación, orientación y tabulaciones, manipulaciones de visualización como inserción de elipsis y sustitución de dígitos nacionales y características OpenType. Esta clase no puede heredarse"
type: docs
weight: 1090
url: /es/net/aspose.drawing/stringformat/
---
## StringFormat class

Encapsula información de diseño de texto (como alineación, orientación y tabulaciones), manipulaciones de visualización (como inserción de elipsis y sustitución de dígitos nacionales) y características OpenType. Esta clase no puede heredarse.

```csharp
public sealed class StringFormat : IDisposable
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [StringFormat](stringformat/#constructor)() | Inicializa una nueva instancia de la clase `StringFormat`. |
| [StringFormat](stringformat/#constructor_1)(StringFormat) | Inicializa una nueva instancia de la clase `StringFormat` a partir del objeto StringFormat existente especificado. |
| [StringFormat](stringformat/#constructor_2)(StringFormatFlags) | Inicializa una nueva instancia de la clase `StringFormat` con la enumeración StringFormatFlags especificada. |
| [StringFormat](stringformat/#constructor_3)(StringFormatFlags, int) | Inicializa una nueva instancia de la clase `StringFormat` con la enumeración [`StringFormatFlags`](../stringformatflags/) especificada y el idioma. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| static [GenericDefault](../../aspose.drawing/stringformat/genericdefault/) { get; } | Obtiene un objeto StringFormat genérico predeterminado. |
| static [GenericTypographic](../../aspose.drawing/stringformat/generictypographic/) { get; } | Obtiene un objeto StringFormat tipográfico genérico. |
| [Alignment](../../aspose.drawing/stringformat/alignment/) { get; set; } | Obtiene o establece la información de alineación de texto en el plano vertical. |
| [DigitSubstitutionLanguage](../../aspose.drawing/stringformat/digitsubstitutionlanguage/) { get; } | Obtiene el idioma que se utiliza cuando los dígitos locales se sustituyen por dígitos occidentales. |
| [DigitSubstitutionMethod](../../aspose.drawing/stringformat/digitsubstitutionmethod/) { get; } | Obtiene el método que se usará para la sustitución de dígitos. |
| [FormatFlags](../../aspose.drawing/stringformat/formatflags/) { get; set; } | Obtiene o establece una enumeración StringFormatFlags que contiene información de formato. |
| [HotkeyPrefix](../../aspose.drawing/stringformat/hotkeyprefix/) { get; set; } | Obtiene o establece el objeto HotkeyPrefix para este objeto StringFormat. |
| [LineAlignment](../../aspose.drawing/stringformat/linealignment/) { get; set; } | Obtiene o establece la alineación de línea en el plano horizontal. |
| [Trimming](../../aspose.drawing/stringformat/trimming/) { get; set; } | Obtiene o establece la enumeración StringTrimming para este objeto StringFormat. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [Clone](../../aspose.drawing/stringformat/clone/)() | Crea una copia exacta de este objeto `StringFormat`. |
| [Dispose](../../aspose.drawing/stringformat/dispose/)() | Libera todos los recursos utilizados por este objeto StringFormat. |
| [GetTabStops](../../aspose.drawing/stringformat/gettabstops/)(out float) | Obtiene los tabuladores para este objeto StringFormat. |
| [SetDigitSubstitution](../../aspose.drawing/stringformat/setdigitsubstitution/)(int, StringDigitSubstitute) | Especifica el idioma y el método que se usarán cuando los dígitos locales se sustituyan por dígitos occidentales. |
| [SetMeasurableCharacterRanges](../../aspose.drawing/stringformat/setmeasurablecharacterranges/)(CharacterRange[]) | Especifica una matriz de estructuras CharacterRange que representan los rangos de caracteres medidos mediante una llamada al método MeasureCharacterRanges. |
| [SetTabStops](../../aspose.drawing/stringformat/settabstops/)(float, float[]) | Establece los tabuladores para este objeto StringFormat. |

### Ver también

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


