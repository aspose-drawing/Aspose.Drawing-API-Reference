---
title: "Classe Icon"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Classe Aspose.Drawing.Icon. Rappresenta un'icona Windows, che è una piccola immagine bitmap usata per rappresentare un oggetto. Le icone possono essere considerate bitmap trasparenti sebbene la loro dimensione sia determinata dal sistema"
type: docs
weight: 540
url: /it/net/aspose.drawing/icon/
---
## Icon class

Rappresenta un'icona di Windows, che è una piccola immagine bitmap utilizzata per rappresentare un oggetto. Le icone possono essere considerate bitmap trasparenti, sebbene la loro dimensione sia determinata dal sistema.

```csharp
public sealed class Icon : ICloneable, IDisposable, ISerializable
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Icon](icon/#constructor_2)(Stream) | Inizializza una nuova istanza della classe `Icon` dal flusso di dati specificato. |
| [Icon](icon/#constructor_5)(string) | Inizializza una nuova istanza della classe `Icon` dal nome file specificato. |
| [Icon](icon/#constructor)(Icon, Size) | Inizializza una nuova istanza della classe `Icon` e tenta di trovare una versione dell'icona che corrisponda alla dimensione richiesta. |
| [Icon](icon/#constructor_3)(Stream, Size) | Inizializza una nuova istanza della classe `Icon` della dimensione specificata dal flusso specificato. |
| [Icon](icon/#constructor_6)(string, Size) | Inizializza una nuova istanza della classe `Icon` della dimensione specificata dal file specificato. |
| [Icon](icon/#constructor_8)(Type, string) | Inizializza una nuova istanza della classe `Icon` da una risorsa nell'assembly specificato. |
| [Icon](icon/#constructor_1)(Icon, int, int) | Inizializza una nuova istanza della classe `Icon` e tenta di trovare una versione dell'icona che corrisponda alla dimensione richiesta.. |
| [Icon](icon/#constructor_4)(Stream, int, int) | Inizializza una nuova istanza della classe `Icon` dal flusso di dati specificato e con la larghezza e l'altezza specificate. |
| [Icon](icon/#constructor_7)(string, int, int) | Inizializza una nuova istanza della classe `Icon` con la larghezza e l'altezza specificate dal file specificato. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Handle](../../aspose.drawing/icon/handle/) { get; } | Ottiene l'handle per questa Icon. Non è una copia dell'handle; non liberarlo. |
| [Height](../../aspose.drawing/icon/height/) { get; } | Ottiene l'altezza di questa Icon. |
| [Size](../../aspose.drawing/icon/size/) { get; } | Ottiene la dimensione di questa Icon. |
| [Width](../../aspose.drawing/icon/width/) { get; } | Ottiene la larghezza di questa Icon. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [ExtractAssociatedIcon](../../aspose.drawing/icon/extractassociatedicon/)(string) | Restituisce una rappresentazione icona di un'immagine contenuta nel file specificato. |
| static [FromHandle](../../aspose.drawing/icon/fromhandle/)(IntPtr) | Crea un'icona GDI+ dal handle Windows specificato a un'icona (HICON). |
| [Clone](../../aspose.drawing/icon/clone/)() | Clona l'Icon, creando un'immagine duplicata. |
| [Dispose](../../aspose.drawing/icon/dispose/)() | Esegue attività definite dall'applicazione associate al rilascio, alla liberazione o al reset delle risorse non gestite. |
| [Save](../../aspose.drawing/icon/save/)(Stream) | Salva questa Icon nell'output Stream specificato. |
| [ToBitmap](../../aspose.drawing/icon/tobitmap/)() | Converte questa Icon in un Bitmap GDI+. |
| override [ToString](../../aspose.drawing/icon/tostring/)() | Ottiene una stringa leggibile dall'uomo che descrive l'Icon. |

### Vedi anche

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


