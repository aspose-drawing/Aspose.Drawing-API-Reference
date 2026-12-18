---
title: "Clase EncoderParameter"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Aspose.Drawing.Imaging.EncoderParameter class. Se utiliza para pasar un valor o una matriz de valores a un codificador de imágenes"
type: docs
weight: 670
url: /es/net/aspose.drawing.imaging/encoderparameter/
---
## EncoderParameter class

Se utiliza para pasar un valor, o una matriz de valores, a un codificador de imagen.

```csharp
public sealed class EncoderParameter : IDisposable
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [EncoderParameter](encoderparameter/#constructor)(Encoder, byte) | Inicializa una nueva instancia de la clase `EncoderParameter` con el objeto Encoder especificado y un entero sin signo de 8 bits. Establece la propiedad ValueType a ValueTypeByte y la propiedad NumberOfValues a 1. |
| [EncoderParameter](encoderparameter/#constructor_2)(Encoder, byte[]) | Inicializa una nueva instancia de la clase `EncoderParameter` con el objeto Encoder especificado y una matriz de enteros sin signo de 8 bits. Establece la propiedad ValueType a ValueTypeByte y la propiedad NumberOfValues al número de elementos de la matriz. |
| [EncoderParameter](encoderparameter/#constructor_11)(Encoder, long) | Inicializa una nueva instancia de la clase `EncoderParameter` con el objeto Encoder especificado y un entero de 64 bits. Establece la propiedad ValueType a ValueTypeLong (32 bits) y la propiedad NumberOfValues a 1. |
| [EncoderParameter](encoderparameter/#constructor_13)(Encoder, long[]) | Inicializa una nueva instancia de la clase `EncoderParameter` con el objeto Encoder especificado y una matriz de enteros de 64 bits. Establece la propiedad ValueType a ValueTypeLong (32 bits) y la propiedad NumberOfValues al número de elementos de la matriz. |
| [EncoderParameter](encoderparameter/#constructor_4)(Encoder, short) | Inicializa una nueva instancia de la clase `EncoderParameter` con el objeto Encoder especificado y un entero de 16 bits. Establece la propiedad ValueType a ValueTypeShort y la propiedad NumberOfValues a 1. |
| [EncoderParameter](encoderparameter/#constructor_5)(Encoder, short[]) | Inicializa una nueva instancia de la clase `EncoderParameter` con el objeto Encoder especificado y una matriz de enteros de 16 bits. Establece la propiedad ValueType a ValueTypeShort y la propiedad NumberOfValues al número de elementos de la matriz. |
| [EncoderParameter](encoderparameter/#constructor_15)(Encoder, string) | Inicializa una nueva instancia de la clase `EncoderParameter` con el objeto Encoder especificado y una cadena de caracteres. La cadena se convierte en una cadena ASCII terminada en nulo antes de almacenarse en el objeto EncoderParameter. Establece la propiedad ValueType a ValueTypeAscii y la propiedad NumberOfValues a la longitud de la cadena ASCII, incluido el terminador NULL. |
| [EncoderParameter](encoderparameter/#constructor_1)(Encoder, byte, bool) | Inicializa una nueva instancia de la clase `EncoderParameter` con el objeto Encoder especificado y un valor de 8 bits. Establece la propiedad ValueType a ValueTypeUndefined o ValueTypeByte y la propiedad NumberOfValues a 1. |
| [EncoderParameter](encoderparameter/#constructor_3)(Encoder, byte[], bool) | Inicializa una nueva instancia de la clase `EncoderParameter` con el objeto Encoder especificado y una matriz de bytes. Establece la propiedad ValueType a ValueTypeUndefined o ValueTypeByte y la propiedad NumberOfValues al número de elementos de la matriz. |
| [EncoderParameter](encoderparameter/#constructor_6)(Encoder, int, int) | Inicializa una nueva instancia de la clase `EncoderParameter` con el objeto Encoder especificado y un par de enteros de 32 bits. El par de enteros representa una fracción, siendo el primer entero el numerador y el segundo entero el denominador. Establece la propiedad ValueType a ValueTypeRational y la propiedad NumberOfValues a 1. |
| [EncoderParameter](encoderparameter/#constructor_9)(Encoder, int[], int[]) | Inicializa una nueva instancia de la clase `EncoderParameter` con el objeto Encoder especificado y dos matrices de enteros de 32 bits. Las dos matrices representan una matriz de fracciones. Establece la propiedad ValueType a ValueTypeRational y establece la propiedad NumberOfValues al número de elementos en la matriz *numerator*, que debe ser el mismo que el número de elementos en la matriz *denominator*. |
| [EncoderParameter](encoderparameter/#constructor_12)(Encoder, long, long) | Inicializa una nueva instancia de la clase `EncoderParameter` con el objeto Encoder especificado y un par de enteros de 64 bits. El par de enteros representa un rango de enteros, siendo el primer entero el número más pequeño del rango y el segundo entero el número más grande del rango. Establece la propiedad ValueType a ValueTypeLongRange y establece la propiedad NumberOfValues a 1. |
| [EncoderParameter](encoderparameter/#constructor_14)(Encoder, long[], long[]) | Inicializa una nueva instancia de la clase `EncoderParameter` con el objeto Encoder especificado y dos matrices de enteros de 64 bits. Las dos matrices representan rangos de enteros en forma de matriz. Establece la propiedad ValueType a ValueTypeLongRange y establece la propiedad NumberOfValues al número de elementos en la matriz *rangebegin*, que debe ser el mismo que el número de elementos en la matriz *rangeend*. |
| [EncoderParameter](encoderparameter/#constructor_7)(Encoder, int, int, int) | Inicializa una nueva instancia de la clase `EncoderParameter` con el objeto Encoder especificado y tres enteros que especifican el número de valores, el tipo de datos de los valores y un puntero a los valores almacenados en el objeto EncoderParameter. |
| [EncoderParameter](encoderparameter/#constructor_8)(Encoder, int, int, int, int) | Inicializa una nueva instancia de la clase `EncoderParameter` con el objeto Encoder especificado y cuatro enteros de 32 bits. Los cuatro enteros representan un rango de fracciones. Los dos primeros enteros representan la fracción más pequeña del rango, y los dos restantes representan la fracción más grande del rango. Establece la propiedad ValueType a ValueTypeRationalRange y establece la propiedad NumberOfValues a 1. |
| [EncoderParameter](encoderparameter/#constructor_10)(Encoder, int[], int[], int[], int[]) | Inicializa una nueva instancia de la clase `EncoderParameter` con el objeto Encoder especificado y cuatro matrices de enteros de 32 bits. Las cuatro matrices representan rangos racionales en forma de matriz. Un rango racional es el conjunto de todas las fracciones desde un valor fraccionario mínimo hasta un valor fraccionario máximo. Establece la propiedad ValueType a ValueTypeRationalRange y establece la propiedad NumberOfValues al número de elementos en la matriz *numerator1*, que debe ser el mismo que el número de elementos en las otras tres matrices. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Encoder](../../aspose.drawing.imaging/encoderparameter/encoder/) { get; set; } | Obtiene o establece el objeto Encoder asociado a este objeto EncoderParameter. El objeto Encoder encapsula el identificador único global (GUID) que especifica la categoría (por ejemplo Calidad, ProfundidadDeColor o Compresión) del parámetro almacenado en este objeto EncoderParameter. |
| [NumberOfValues](../../aspose.drawing.imaging/encoderparameter/numberofvalues/) { get; } | Obtiene el número de elementos en la matriz de valores almacenados en este objeto EncoderParameter. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [Dispose](../../aspose.drawing.imaging/encoderparameter/dispose/)() | Libera todos los recursos utilizados por este objeto EncoderParameter. |

### Ver también

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


