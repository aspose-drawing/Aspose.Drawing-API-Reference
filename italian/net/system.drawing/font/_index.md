---
title: "Classe Font"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Classe System.Drawing.Font. Definisce un formato particolare per il testo includendo la famiglia del carattere, la dimensione e gli attributi di stile. Questa classe non può essere ereditata"
type: docs
weight: 490
url: /it/net/system.drawing/font/
---
## Font class

Definisce un formato particolare per il testo, includendo il tipo di carattere, la dimensione e gli attributi di stile. Questa classe non può essere ereditata.

```csharp
public sealed class Font : IDisposable
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Font](font/#constructor)(Font, FontStyle) | Inizializza una nuova istanza della classe `Font` utilizza il Font esistente specificato e l'enumerazione FontStyle.. |
| [Font](font/#constructor_1)(FontFamily, float) | Inizializza una nuova istanza della classe `Font`. |
| [Font](font/#constructor_7)(string, float) | Inizializza una nuova istanza della classe `Font` usando una dimensione specificata. |
| [Font](font/#constructor_2)(FontFamily, float, FontStyle) | Inizializza una nuova istanza della classe `Font` usando una dimensione e uno stile specificati.. |
| [Font](font/#constructor_6)(FontFamily, float, GraphicsUnit) | Inizializza una nuova istanza della classe `Font` usando una dimensione e un'unità specificate. Imposta lo stile su Regular. |
| [Font](font/#constructor_8)(string, float, FontStyle) | Inizializza una nuova istanza della classe `Font` usando una dimensione e uno stile specificati. |
| [Font](font/#constructor_12)(string, float, GraphicsUnit) | Inizializza una nuova istanza della classe `Font` usando una dimensione e un'unità specificate. Lo stile è impostato su Regular. |
| [Font](font/#constructor_3)(FontFamily, float, FontStyle, GraphicsUnit) | Inizializza una nuova istanza della classe `Font` usando una dimensione, uno stile e un'unità specificati. |
| [Font](font/#constructor_9)(string, float, FontStyle, GraphicsUnit) | Inizializza una nuova istanza della classe `Font` usando una dimensione, uno stile e un'unità specificati. |
| [Font](font/#constructor_4)(FontFamily, float, FontStyle, GraphicsUnit, byte) | Inizializza una nuova istanza della classe `Font` usando una dimensione, uno stile, un'unità e un set di caratteri specificati.. |
| [Font](font/#constructor_10)(string, float, FontStyle, GraphicsUnit, byte) | Inizializza una nuova istanza della classe `Font` usando una dimensione, uno stile, un'unità e un set di caratteri specificati. |
| [Font](font/#constructor_5)(FontFamily, float, FontStyle, GraphicsUnit, byte, bool) | Inizializza una nuova istanza della classe `Font` usando una dimensione, uno stile, un'unità e un set di caratteri specificati.. |
| [Font](font/#constructor_11)(string, float, FontStyle, GraphicsUnit, byte, bool) | Inizializza una nuova istanza della classe `Font` usando la dimensione, lo stile, l'unità e il set di caratteri specificati. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Bold](../../system.drawing/font/bold/) { get; } | Restituisce un valore che indica se questo Font è in grassetto. |
| [FontFamily](../../system.drawing/font/fontfamily/) { get; } | Restituisce la FontFamily associata a questo Font. |
| [GdiCharSet](../../system.drawing/font/gdicharset/) { get; } | Restituisce un valore byte che specifica il set di caratteri GDI usato da questo Font. |
| [GdiVerticalFont](../../system.drawing/font/gdiverticalfont/) { get; } | Restituisce un valore che indica se questo Font è derivato da un font verticale GDI.. |
| [Height](../../system.drawing/font/height/) { get; } | Restituisce l'interlinea di questo font. |
| [IsSystemFont](../../system.drawing/font/issystemfont/) { get; } | Restituisce un valore che indica se il font è un membro di SystemFonts. |
| [Italic](../../system.drawing/font/italic/) { get; } | Restituisce un valore che indica se questo Font è in corsivo. |
| [Name](../../system.drawing/font/name/) { get; } | Restituisce il nome della faccia di questo Font. |
| [OriginalFontName](../../system.drawing/font/originalfontname/) { get; } | Restituisce il nome del font originariamente specificato. |
| [Size](../../system.drawing/font/size/) { get; } | Restituisce la dimensione em di questo Font misurata nelle unità specificate dalla proprietà Unit. |
| [SizeInPoints](../../system.drawing/font/sizeinpoints/) { get; } | Restituisce la dimensione em, in punti, di questo Font. |
| [Strikeout](../../system.drawing/font/strikeout/) { get; } | Restituisce un valore che indica se questo Font specifica una linea orizzontale attraverso il font. |
| [Style](../../system.drawing/font/style/) { get; } | Ottiene le informazioni di stile per questo Font. |
| [SystemFontName](../../system.drawing/font/systemfontname/) { get; } | Ottiene il nome del font di sistema se la proprietà IsSystemFont restituisce true. |
| [Underline](../../system.drawing/font/underline/) { get; } | Ottiene un valore che indica se questo Font è sottolineato. |
| [Unit](../../system.drawing/font/unit/) { get; } | Ottiene l'unità di misura per questo Font. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Clone](../../system.drawing/font/clone/)() | Crea una copia esatta di questo Font. |
| [Dispose](../../system.drawing/font/dispose/)() | Rilascia tutte le risorse utilizzate da questo Font. |
| override [Equals](../../system.drawing/font/equals/)(object) | Indica se l'oggetto specificato è un Font e ha gli stessi valori delle proprietà FontFamily, GdiVerticalFont, GdiCharSet, Style, Size e Unit di questo Font. |
| override [GetHashCode](../../system.drawing/font/gethashcode/)() | Ottiene il codice hash per questo Font. |
| [GetHeight](../../system.drawing/font/getheight/#getheight)() | Restituisce l'interlinea, in pixel, di questo font. |
| [GetHeight](../../system.drawing/font/getheight/#getheight_1)(float) | Restituisce l'altezza, in pixel, di questo Font quando viene disegnato su un dispositivo con la risoluzione verticale specificata. |
| [GetHeight](../../system.drawing/font/getheight/#getheight_2)(Graphics) | Restituisce l'interlinea, nell'unità corrente di un oggetto Graphics specificato, di questo font. |
| override [ToString](../../system.drawing/font/tostring/)() | Restituisce una rappresentazione stringa leggibile dall'uomo di questo Font. |

### Vedi anche

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


