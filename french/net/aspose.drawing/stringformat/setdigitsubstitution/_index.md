---
title: "StringFormat.SetDigitSubstitution"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Méthode StringFormat. Spécifie la langue et la méthode à utiliser lorsque les chiffres locaux sont substitués aux chiffres occidentaux."
type: docs
weight: 140
url: /fr/net/aspose.drawing/stringformat/setdigitsubstitution/
---
## StringFormat.SetDigitSubstitution method

Spécifie la langue et la méthode à utiliser lorsque les chiffres locaux sont substitués aux chiffres occidentaux.

```csharp
public void SetDigitSubstitution(int language, StringDigitSubstitute substitute)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| langue | Int32 | Un identifiant de langue de prise en charge linguistique nationale (NLS) qui identifie la langue qui sera utilisée lorsque les chiffres locaux sont substitués aux chiffres occidentaux. Vous pouvez transmettre la propriété LCID d'un objet CultureInfo comme identifiant de langue NLS. Par exemple, supposons que vous créez un objet CultureInfo en transmettant la chaîne `\"ar-EG\"` à un constructeur CultureInfo. Si vous transmettez la propriété LCID de cet objet CultureInfo avec Traditional à la méthode Int32,StringDigitSubstitute), alors les chiffres arabe-indien seront substitués aux chiffres occidentaux au moment de l'affichage. |
| substituer | StringDigitSubstitute | Un élément de l'énumération StringDigitSubstitute qui spécifie comment les chiffres sont affichés. |

### Voir aussi

* enum [StringDigitSubstitute](../../stringdigitsubstitute/)
* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


