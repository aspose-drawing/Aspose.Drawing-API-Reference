---
title: "Enum CombineMode"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Aspose.Drawing.Drawing2D.CombineMode enum. Specificeert hoe verschillende clipregio's kunnen worden gecombineerd"
type: docs
weight: 130
url: /nl/net/aspose.drawing.drawing2d/combinemode/
---
## CombineMode enumeration

Specificeert hoe verschillende knipregio's kunnen worden gecombineerd.

```csharp
public enum CombineMode
```

### Waarden

| Naam | Waarde | Beschrijving |
| --- | --- | --- |
| Replace | `0` | Een knipgebied wordt vervangen door een ander. |
| Intersect | `1` | Twee knipgebieden worden gecombineerd door hun doorsnede te nemen. |
| Union | `2` | Twee knipregio's worden gecombineerd door de unie van beide te nemen. |
| Xor | `3` | Twee knipregio's worden gecombineerd door alleen de gebieden te nemen die door één of de andere regio omsloten worden, maar niet beide. |
| Exclude | `4` | Specificeert dat de bestaande regio wordt vervangen door het resultaat van het verwijderen van de nieuwe regio uit de bestaande regio. Anders gezegd, de nieuwe regio wordt uitgesloten van de bestaande regio. |
| Complement | `5` | Specificeert dat de bestaande regio wordt vervangen door het resultaat van het verwijderen van de bestaande regio uit de nieuwe regio. Anders gezegd, de bestaande regio wordt uitgesloten van de nieuwe regio. |

### Zie ook

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


