---
title: "Klasse Icon"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.Icon Klasse. Stellt ein Windows‑Symbol dar, das ein kleines Bitmap‑Bild ist, das zur Darstellung eines Objekts verwendet wird. Symbole können als transparente Bitmaps betrachtet werden, obwohl ihre Größe vom System bestimmt wird."
type: docs
weight: 540
url: /de/net/aspose.drawing/icon/
---
## Icon class

Stellt ein Windows‑Symbol dar, das ein kleines Bitmap‑Bild ist, das zur Darstellung eines Objekts verwendet wird. Symbole können als transparente Bitmaps betrachtet werden, obwohl ihre Größe vom System bestimmt wird.

```csharp
public sealed class Icon : ICloneable, IDisposable, ISerializable
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Icon](icon/#constructor_2)(Stream) | Initialisiert eine neue Instanz der `Icon`‑Klasse aus dem angegebenen Datenstrom. |
| [Icon](icon/#constructor_5)(string) | Initialisiert eine neue Instanz der `Icon`‑Klasse aus dem angegebenen Dateinamen. |
| [Icon](icon/#constructor)(Icon, Size) | Initialisiert eine neue Instanz der `Icon`‑Klasse und versucht, eine Version des Symbols zu finden, die der angeforderten Größe entspricht. |
| [Icon](icon/#constructor_3)(Stream, Size) | Initialisiert eine neue Instanz der `Icon`‑Klasse mit der angegebenen Größe aus dem angegebenen Stream. |
| [Icon](icon/#constructor_6)(string, Size) | Initialisiert eine neue Instanz der `Icon`‑Klasse mit der angegebenen Größe aus der angegebenen Datei. |
| [Icon](icon/#constructor_8)(Type, string) | Initialisiert eine neue Instanz der `Icon`‑Klasse aus einer Ressource in der angegebenen Assembly. |
| [Icon](icon/#constructor_1)(Icon, int, int) | Initialisiert eine neue Instanz der `Icon`‑Klasse und versucht, eine Version des Symbols zu finden, die der angeforderten Größe entspricht.. |
| [Icon](icon/#constructor_4)(Stream, int, int) | Initialisiert eine neue Instanz der `Icon`‑Klasse aus dem angegebenen Datenstrom und mit der angegebenen Breite und Höhe. |
| [Icon](icon/#constructor_7)(string, int, int) | Initialisiert eine neue Instanz der `Icon`‑Klasse mit der angegebenen Breite und Höhe aus der angegebenen Datei. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Handle](../../aspose.drawing/icon/handle/) { get; } | Ruft das Handle für dieses Icon ab. Dies ist keine Kopie des Handles; geben Sie es nicht frei. |
| [Height](../../aspose.drawing/icon/height/) { get; } | Ruft die Höhe dieses Icons ab. |
| [Size](../../aspose.drawing/icon/size/) { get; } | Ermittelt die Größe dieses Icons. |
| [Width](../../aspose.drawing/icon/width/) { get; } | Ermittelt die Breite dieses Icons. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| static [ExtractAssociatedIcon](../../aspose.drawing/icon/extractassociatedicon/)(string) | Gibt eine Icon-Darstellung eines Bildes zurück, das in der angegebenen Datei enthalten ist. |
| static [FromHandle](../../aspose.drawing/icon/fromhandle/)(IntPtr) | Erstellt ein GDI+ Icon aus dem angegebenen Windows-Handle zu einem Icon (HICON). |
| [Clone](../../aspose.drawing/icon/clone/)() | Klont das Icon und erstellt ein Duplikat des Bildes. |
| [Dispose](../../aspose.drawing/icon/dispose/)() | Führt anwendungsspezifische Aufgaben aus, die mit dem Freigeben, Freisetzen oder Zurücksetzen nicht verwalteter Ressourcen verbunden sind. |
| [Save](../../aspose.drawing/icon/save/)(Stream) | Speichert dieses Icon in den angegebenen Ausgabestream. |
| [ToBitmap](../../aspose.drawing/icon/tobitmap/)() | Konvertiert dieses Icon in ein GDI+ Bitmap. |
| override [ToString](../../aspose.drawing/icon/tostring/)() | Ermittelt eine menschenlesbare Zeichenkette, die das Icon beschreibt. |

### Siehe auch

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


