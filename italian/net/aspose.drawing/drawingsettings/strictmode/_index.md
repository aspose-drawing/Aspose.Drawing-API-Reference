---
title: "DrawingSettings.StrictMode"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Proprietà DrawingSettings. Ottiene o imposta un valore che indica se è abilitata la rilevazione più rigorosa delle funzionalità non implementate"
type: docs
weight: 10
url: /it/net/aspose.drawing/drawingsettings/strictmode/
---
## DrawingSettings.StrictMode property

Ottiene o imposta un valore che indica se è abilitata la cattura più rigorosa delle funzionalità non implementate.

```csharp
public static bool StrictMode { get; set; }
```

## Note

Se impostato su true, nel caso di utilizzo di funzionalità/parametri che non funzionano correttamente nell'implementazione corrente, la libreria genererà NotImplementedException. Se impostato su false, alcuni parametri potrebbero essere ignorati per consentire al programma dell'utente di funzionare. In tal caso i risultati del disegno potrebbero apparire diversi rispetto a GDI+.

### Vedi anche

* class [DrawingSettings](../)
* namespace [Aspose.Drawing](../../drawingsettings/)
* assembly [Aspose.Drawing.Common](../../../)


