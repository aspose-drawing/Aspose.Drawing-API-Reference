---
title: "DrawingSettings.StrictMode"
second_title: "Aspose.Drawing för .NET API-referens"
description: "DrawingSettings property. Hämtar eller anger ett värde som indikerar om den striktare fångsten av ej implementerade funktioner är aktiverad"
type: docs
weight: 10
url: /sv/net/aspose.drawing/drawingsettings/strictmode/
---
## DrawingSettings.StrictMode property

Hämtar eller anger ett värde som indikerar om den striktare fångsten av ej implementerade funktioner är aktiverad.

```csharp
public static bool StrictMode { get; set; }
```

## Anmärkningar

Om den är satt till true, kommer biblioteket att kasta NotImplementedException vid användning av funktioner/parametrar som inte fungerar korrekt i den aktuella implementeringen. Om den är satt till false kan vissa parametrar ignoreras för att ge användarprogrammet en chans att fungera. I så fall kan ritresultaten se annorlunda ut jämfört med GDI+.

### Se även

* class [DrawingSettings](../)
* namespace [Aspose.Drawing](../../drawingsettings/)
* assembly [Aspose.Drawing.Common](../../../)


