---
title: "Classe CustomLineCap"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "System.Drawing.Drawing2D.CustomLineCap classe. Incapsula un cap di linea personalizzato definito dall'utente"
type: docs
weight: 200
url: /it/net/system.drawing.drawing2d/customlinecap/
---
## CustomLineCap class

Incapsula un cappuccio di linea personalizzato definito dall'utente.

```csharp
public class CustomLineCap : ICloneable, IDisposable
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [CustomLineCap](customlinecap/#constructor)(GraphicsPath, GraphicsPath) | Inizializza una nuova istanza della classe `CustomLineCap` con il contorno e il riempimento specificati. |
| [CustomLineCap](customlinecap/#constructor_1)(GraphicsPath, GraphicsPath, LineCap) | Inizializza una nuova istanza della classe `CustomLineCap` a partire dall'enumerazione LineCap esistente specificata, con il contorno e il riempimento specificati. |
| [CustomLineCap](customlinecap/#constructor_2)(GraphicsPath, GraphicsPath, LineCap, float) | Inizializza una nuova istanza della classe `CustomLineCap` a partire dall'enumerazione LineCap esistente specificata, con il contorno, il riempimento e l'inserimento specificati. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [BaseCap](../../system.drawing.drawing2d/customlinecap/basecap/) { get; set; } | Ottiene o imposta l'enumerazione LineCap su cui si basa questo CustomLineCap. |
| [BaseInset](../../system.drawing.drawing2d/customlinecap/baseinset/) { get; set; } | Ottiene o imposta la distanza tra il cap e la linea. |
| [StrokeJoin](../../system.drawing.drawing2d/customlinecap/strokejoin/) { get; set; } | Ottiene o imposta l'enumerazione LineJoin che determina come le linee che compongono questo oggetto CustomLineCap sono unite. |
| [WidthScale](../../system.drawing.drawing2d/customlinecap/widthscale/) { get; set; } | Ottiene o imposta la quantità con cui scalare questo oggetto CustomLineCap Class rispetto alla larghezza dell'oggetto Pen. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Clone](../../system.drawing.drawing2d/customlinecap/clone/)() | Crea una copia esatta di questo CustomLineCap. |
| [Dispose](../../system.drawing.drawing2d/customlinecap/dispose/)() | Rilascia tutte le risorse utilizzate da questo oggetto CustomLineCap. |
| [GetStrokeCaps](../../system.drawing.drawing2d/customlinecap/getstrokecaps/)(out LineCap, out LineCap) | Ottiene i cap utilizzati per avviare e terminare le linee che compongono questo cap personalizzato. |
| [SetStrokeCaps](../../system.drawing.drawing2d/customlinecap/setstrokecaps/)(LineCap, LineCap) | Imposta i cap utilizzati per avviare e terminare le linee che compongono questo cap personalizzato. |

### Vedi anche

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


