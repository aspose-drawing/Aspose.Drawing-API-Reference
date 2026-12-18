---
title: "StringFormat.SetDigitSubstitution"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Método StringFormat. Especifica el idioma y el método que se usarán cuando los dígitos locales se sustituyan por dígitos occidentales."
type: docs
weight: 140
url: /es/net/aspose.drawing/stringformat/setdigitsubstitution/
---
## StringFormat.SetDigitSubstitution method

Especifica el idioma y el método que se usarán cuando los dígitos locales se sustituyan por dígitos occidentales.

```csharp
public void SetDigitSubstitution(int language, StringDigitSubstitute substitute)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| idioma | Int32 | Un identificador de idioma de Soporte de Idioma Nacional (NLS) que identifica el idioma que se utilizará cuando los dígitos locales se sustituyan por dígitos occidentales. Puede pasar la propiedad LCID de un objeto CultureInfo como el identificador de idioma NLS. Por ejemplo, suponga que crea un objeto CultureInfo pasando la cadena `"ar-EG"` al constructor de CultureInfo. Si pasa la propiedad LCID de ese objeto CultureInfo junto con Traditional al método Int32,StringDigitSubstitute), entonces los dígitos árabe-indios se sustituirán por dígitos occidentales en tiempo de visualización. |
| sustituir | StringDigitSubstitute | Un elemento de la enumeración StringDigitSubstitute que especifica cómo se muestran los dígitos. |

### Ver también

* enum [StringDigitSubstitute](../../stringdigitsubstitute/)
* class [StringFormat](../)
* namespace [Aspose.Drawing](../../stringformat/)
* assembly [Aspose.Drawing.Common](../../../)


