---
title: "StringFormat.DigitSubstitutionLanguage"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Propriété StringFormat. Obtient la langue utilisée lorsque les chiffres locaux sont remplacés par des chiffres occidentaux"
type: docs
weight: 50
url: /fr/net/aspose.drawing/stringformat/digitsubstitutionlanguage/
---
## StringFormat.DigitSubstitutionLanguage property

Obtient la langue utilisée lorsque les chiffres locaux sont substitués aux chiffres occidentaux.

```csharp
public int DigitSubstitutionLanguage { get; }
```

### Valeur de retour

Un identifiant de langue de prise en charge linguistique nationale (NLS) qui identifie la langue qui sera utilisée lorsque les chiffres locaux sont remplacés par des chiffres occidentaux. Vous pouvez transmettre la propriété LCID d’un objet CultureInfo comme identifiant de langue NLS. Par exemple, supposons que vous créez un objet CultureInfo en passant la chaîne "ar-EG" au constructeur CultureInfo. Si vous transmettez la propriété LCID de cet objet CultureInfo avec .Traditional à la méthode [`SetDigitSubstitution`](../setdigitsubstitution/), alors les chiffres arabo-indien seront remplacés par des chiffres occidentaux au moment de l’affichage.

### Voir aussi

* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


