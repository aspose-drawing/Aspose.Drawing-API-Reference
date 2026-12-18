---
title: "Enum CombineMode"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Aspose.Drawing.Drawing2D.CombineMode enumerazione. Specifica come possono essere combinati diversi regioni di ritaglio"
type: docs
weight: 130
url: /it/net/aspose.drawing.drawing2d/combinemode/
---
## CombineMode enumeration

Specifica come le diverse regioni di ritaglio possono essere combinate.

```csharp
public enum CombineMode
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| Replace | `0` | Una regione di clipping viene sostituita da un'altra. |
| Intersect | `1` | Due regioni di clipping sono combinate prendendo la loro intersezione. |
| Union | `2` | Due regioni di clipping sono combinate prendendo l'unione di entrambe. |
| Xor | `3` | Due regioni di clipping sono combinate prendendo solo le aree racchiuse da una o l'altra regione, ma non da entrambe. |
| Exclude | `4` | Specifica che la regione esistente è sostituita dal risultato della rimozione della nuova regione dalla regione esistente. Detto diversamente, la nuova regione è esclusa dalla regione esistente. |
| Complement | `5` | Specifica che la regione esistente viene sostituita dal risultato della rimozione della regione esistente dalla nuova regione. Detto diversamente, la regione esistente è esclusa dalla nuova regione. |

### Vedi anche

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


