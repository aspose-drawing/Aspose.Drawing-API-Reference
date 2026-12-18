---
title: "StringFormat.DigitSubstitutionLanguage"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Propiedad StringFormat. Obtiene el idioma que se usa cuando los dígitos locales se sustituyen por dígitos occidentales."
type: docs
weight: 50
url: /es/net/aspose.drawing/stringformat/digitsubstitutionlanguage/
---
## StringFormat.DigitSubstitutionLanguage property

Obtiene el idioma que se utiliza cuando los dígitos locales se sustituyen por dígitos occidentales.

```csharp
public int DigitSubstitutionLanguage { get; }
```

### Valor de retorno

Un identificador de idioma de Soporte de Idioma Nacional (NLS) que identifica el idioma que se utilizará cuando los dígitos locales se sustituyan por dígitos occidentales. Puede pasar la propiedad LCID de un objeto CultureInfo como el identificador de idioma NLS. Por ejemplo, suponga que crea un objeto CultureInfo pasando la cadena "ar-EG" al constructor de CultureInfo. Si pasa la propiedad LCID de ese objeto CultureInfo junto con .Traditional al método [`SetDigitSubstitution`](../setdigitsubstitution/), entonces los dígitos árabe-indios se sustituirán por dígitos occidentales en tiempo de visualización.

### Ver también

* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


