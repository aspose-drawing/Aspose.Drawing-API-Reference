---
title: "Classe EncoderParameter"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Classe Aspose.Drawing.Imaging.EncoderParameter. Utilisée pour transmettre une valeur ou un tableau de valeurs à un encodeur d'image."
type: docs
weight: 670
url: /fr/net/aspose.drawing.imaging/encoderparameter/
---
## EncoderParameter class

Utilisé pour transmettre une valeur, ou un tableau de valeurs, à un encodeur d'image.

```csharp
public sealed class EncoderParameter : IDisposable
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [EncoderParameter](encoderparameter/#constructor)(Encoder, byte) | Initialise une nouvelle instance de la classe `EncoderParameter` avec l'objet Encoder spécifié et un entier non signé de 8 bits. Définit la propriété ValueType sur ValueTypeByte et définit la propriété NumberOfValues sur 1. |
| [EncoderParameter](encoderparameter/#constructor_2)(Encoder, byte[]) | Initialise une nouvelle instance de la classe `EncoderParameter` avec l'objet Encoder spécifié et un tableau d'entiers non signés de 8 bits. Définit la propriété ValueType sur ValueTypeByte et définit la propriété NumberOfValues sur le nombre d'éléments du tableau. |
| [EncoderParameter](encoderparameter/#constructor_11)(Encoder, long) | Initialise une nouvelle instance de la classe `EncoderParameter` avec l'objet Encoder spécifié et un entier de 64 bits. Définit la propriété ValueType sur ValueTypeLong (32 bits) et définit la propriété NumberOfValues sur 1. |
| [EncoderParameter](encoderparameter/#constructor_13)(Encoder, long[]) | Initialise une nouvelle instance de la classe `EncoderParameter` avec l'objet Encoder spécifié et un tableau d'entiers de 64 bits. Définit la propriété ValueType sur ValueTypeLong (32 bits) et définit la propriété NumberOfValues sur le nombre d'éléments du tableau. |
| [EncoderParameter](encoderparameter/#constructor_4)(Encoder, short) | Initialise une nouvelle instance de la classe `EncoderParameter` avec l'objet Encoder spécifié et un entier de 16 bits. Définit la propriété ValueType sur ValueTypeShort et définit la propriété NumberOfValues sur 1. |
| [EncoderParameter](encoderparameter/#constructor_5)(Encoder, short[]) | Initialise une nouvelle instance de la classe `EncoderParameter` avec l'objet Encoder spécifié et un tableau d'entiers de 16 bits. Définit la propriété ValueType sur ValueTypeShort et définit la propriété NumberOfValues sur le nombre d'éléments du tableau. |
| [EncoderParameter](encoderparameter/#constructor_15)(Encoder, string) | Initialise une nouvelle instance de la classe `EncoderParameter` avec l'objet Encoder spécifié et une chaîne de caractères. La chaîne est convertie en une chaîne ASCII terminée par un caractère nul avant d'être stockée dans l'objet EncoderParameter. Définit la propriété ValueType sur ValueTypeAscii et définit la propriété NumberOfValues sur la longueur de la chaîne ASCII incluant le terminateur NULL. |
| [EncoderParameter](encoderparameter/#constructor_1)(Encoder, byte, bool) | Initialise une nouvelle instance de la classe `EncoderParameter` avec l'objet Encoder spécifié et une valeur de 8 bits. Définit la propriété ValueType sur ValueTypeUndefined ou ValueTypeByte et définit la propriété NumberOfValues sur 1. |
| [EncoderParameter](encoderparameter/#constructor_3)(Encoder, byte[], bool) | Initialise une nouvelle instance de la classe `EncoderParameter` avec l'objet Encoder spécifié et un tableau d'octets. Définit la propriété ValueType sur ValueTypeUndefined ou ValueTypeByte et définit la propriété NumberOfValues sur le nombre d'éléments du tableau. |
| [EncoderParameter](encoderparameter/#constructor_6)(Encoder, int, int) | Initialise une nouvelle instance de la classe `EncoderParameter` avec l'objet Encoder spécifié et une paire d'entiers de 32 bits. La paire d'entiers représente une fraction, le premier entier étant le numérateur et le second entier étant le dénominateur. Définit la propriété ValueType sur ValueTypeRational et définit la propriété NumberOfValues sur 1. |
| [EncoderParameter](encoderparameter/#constructor_9)(Encoder, int[], int[]) | Initialise une nouvelle instance de la classe `EncoderParameter` avec l'objet Encoder spécifié et deux tableaux d'entiers de 32 bits. Les deux tableaux représentent un tableau de fractions. Définit la propriété ValueType sur ValueTypeRational et définit la propriété NumberOfValues sur le nombre d'éléments du tableau *numérateur*, qui doit être identique au nombre d'éléments du tableau *dénominateur*. |
| [EncoderParameter](encoderparameter/#constructor_12)(Encoder, long, long) | Initialise une nouvelle instance de la classe `EncoderParameter` avec l'objet Encoder spécifié et une paire d'entiers 64 bits. La paire d'entiers représente une plage d'entiers, le premier entier étant le plus petit nombre de la plage, et le second entier étant le plus grand nombre de la plage. Définit la propriété ValueType sur ValueTypeLongRange et définit la propriété NumberOfValues sur 1. |
| [EncoderParameter](encoderparameter/#constructor_14)(Encoder, long[], long[]) | Initialise une nouvelle instance de la classe `EncoderParameter` avec l'objet Encoder spécifié et deux tableaux d'entiers 64 bits. Les deux tableaux représentent des plages d'entiers sous forme de tableau. Définit la propriété ValueType sur ValueTypeLongRange et définit la propriété NumberOfValues sur le nombre d'éléments du tableau *rangebegin*, qui doit être identique au nombre d'éléments du tableau *rangeend*. |
| [EncoderParameter](encoderparameter/#constructor_7)(Encoder, int, int, int) | Initialise une nouvelle instance de la classe `EncoderParameter` avec l'objet Encoder spécifié et trois entiers qui indiquent le nombre de valeurs, le type de données des valeurs et un pointeur vers les valeurs stockées dans l'objet EncoderParameter. |
| [EncoderParameter](encoderparameter/#constructor_8)(Encoder, int, int, int, int) | Initialise une nouvelle instance de la classe `EncoderParameter` avec l'objet Encoder spécifié et quatre entiers 32 bits. Les quatre entiers représentent une plage de fractions. Les deux premiers entiers représentent la plus petite fraction de la plage, et les deux entiers restants représentent la plus grande fraction de la plage. Définit la propriété ValueType sur ValueTypeRationalRange et définit la propriété NumberOfValues sur 1. |
| [EncoderParameter](encoderparameter/#constructor_10)(Encoder, int[], int[], int[], int[]) | Initialise une nouvelle instance de la classe `EncoderParameter` avec l'objet Encoder spécifié et quatre tableaux d'entiers 32 bits. Les quatre tableaux représentent des plages rationnelles sous forme de tableau. Une plage rationnelle est l'ensemble de toutes les fractions allant d'une valeur fractionnaire minimale à une valeur fractionnaire maximale. Définit la propriété ValueType sur ValueTypeRationalRange et définit la propriété NumberOfValues sur le nombre d'éléments du tableau *numerator1*, qui doit être identique au nombre d'éléments des trois autres tableaux. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Encoder](../../aspose.drawing.imaging/encoderparameter/encoder/) { get; set; } | Obtient ou définit l'objet Encoder associé à cet objet EncoderParameter. L'objet Encoder encapsule l'identifiant unique global (GUID) qui spécifie la catégorie (par exemple Qualité, ProfondeurDeCouleur ou Compression) du paramètre stocké dans cet objet EncoderParameter. |
| [NumberOfValues](../../aspose.drawing.imaging/encoderparameter/numberofvalues/) { get; } | Obtient le nombre d'éléments du tableau de valeurs stocké dans cet objet EncoderParameter. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Dispose](../../aspose.drawing.imaging/encoderparameter/dispose/)() | Libère toutes les ressources utilisées par cet objet EncoderParameter. |

### Voir aussi

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


