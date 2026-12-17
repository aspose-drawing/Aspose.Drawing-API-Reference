---
title: "Classe StringFormat"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Classe Aspose.Drawing.StringFormat. Encapsule les informations de mise en page du texte telles que l'alignement, l'orientation et les tabulations, ainsi que les manipulations d'affichage comme l'insertion d'ellipse, la substitution de chiffres nationaux et les fonctionnalités OpenType. Cette classe ne peut pas être héritée"
type: docs
weight: 1090
url: /fr/net/aspose.drawing/stringformat/
---
## StringFormat class

Encapsule les informations de mise en page du texte (telles que l'alignement, l'orientation et les tabulations), les manipulations d'affichage (telles que l'insertion d'ellipse et la substitution de chiffres nationaux) et les fonctionnalités OpenType. Cette classe ne peut pas être héritée.

```csharp
public sealed class StringFormat : IDisposable
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [StringFormat](stringformat/#constructor)() | Initialise une nouvelle instance de la classe `StringFormat`. |
| [StringFormat](stringformat/#constructor_1)(StringFormat) | Initialise une nouvelle instance de la classe `StringFormat` à partir de l'objet StringFormat existant spécifié. |
| [StringFormat](stringformat/#constructor_2)(StringFormatFlags) | Initialise une nouvelle instance de la classe `StringFormat` avec l'énumération StringFormatFlags spécifiée. |
| [StringFormat](stringformat/#constructor_3)(StringFormatFlags, int) | Initialise une nouvelle instance de la classe `StringFormat` avec l'énumération [`StringFormatFlags`](../stringformatflags/) spécifiée et la langue. |

## Propriétés

| Nom | Description |
| --- | --- |
| static [GenericDefault](../../aspose.drawing/stringformat/genericdefault/) { get; } | Obtient un objet StringFormat générique par défaut. |
| static [GenericTypographic](../../aspose.drawing/stringformat/generictypographic/) { get; } | Obtient un objet StringFormat typographique générique. |
| [Alignment](../../aspose.drawing/stringformat/alignment/) { get; set; } | Obtient ou définit les informations d'alignement du texte sur le plan vertical. |
| [DigitSubstitutionLanguage](../../aspose.drawing/stringformat/digitsubstitutionlanguage/) { get; } | Obtient la langue utilisée lorsque les chiffres locaux sont substitués aux chiffres occidentaux. |
| [DigitSubstitutionMethod](../../aspose.drawing/stringformat/digitsubstitutionmethod/) { get; } | Obtient la méthode à utiliser pour la substitution de chiffres. |
| [FormatFlags](../../aspose.drawing/stringformat/formatflags/) { get; set; } | Obtient ou définit une énumération StringFormatFlags qui contient des informations de formatage. |
| [HotkeyPrefix](../../aspose.drawing/stringformat/hotkeyprefix/) { get; set; } | Obtient ou définit l'objet HotkeyPrefix pour cet objet StringFormat. |
| [LineAlignment](../../aspose.drawing/stringformat/linealignment/) { get; set; } | Obtient ou définit l'alignement de ligne sur le plan horizontal. |
| [Trimming](../../aspose.drawing/stringformat/trimming/) { get; set; } | Obtient ou définit l'énumération StringTrimming pour cet objet StringFormat. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Clone](../../aspose.drawing/stringformat/clone/)() | Crée une copie exacte de cet objet `StringFormat`. |
| [Dispose](../../aspose.drawing/stringformat/dispose/)() | Libère toutes les ressources utilisées par cet objet StringFormat. |
| [GetTabStops](../../aspose.drawing/stringformat/gettabstops/)(out float) | Obtient les tabulations pour cet objet StringFormat. |
| [SetDigitSubstitution](../../aspose.drawing/stringformat/setdigitsubstitution/)(int, StringDigitSubstitute) | Spécifie la langue et la méthode à utiliser lorsque les chiffres locaux sont substitués aux chiffres occidentaux. |
| [SetMeasurableCharacterRanges](../../aspose.drawing/stringformat/setmeasurablecharacterranges/)(CharacterRange[]) | Spécifie un tableau de structures CharacterRange qui représentent les plages de caractères mesurées par un appel à la méthode MeasureCharacterRanges. |
| [SetTabStops](../../aspose.drawing/stringformat/settabstops/)(float, float[]) | Définit les tabulations pour cet objet StringFormat. |

### Voir aussi

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


