---
title: "Klasse GraphicsPathIterator"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.Drawing2D.GraphicsPathIterator Klasse. Bietet die Möglichkeit, durch Unterpfade in einem GraphicsPath zu iterieren und die Formenarten jedes Unterpfads zu prüfen. Diese Klasse kann nicht abgeleitet werden."
type: docs
weight: 240
url: /de/net/aspose.drawing.drawing2d/graphicspathiterator/
---
## GraphicsPathIterator class

Bietet die Möglichkeit, durch Unterpfade in einem GraphicsPath zu iterieren und die Typen der in jedem Unterpfad enthaltenen Formen zu prüfen. Diese Klasse kann nicht abgeleitet werden.

```csharp
public sealed class GraphicsPathIterator : IDisposable
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [GraphicsPathIterator](graphicspathiterator/)(GraphicsPath) | Initialisiert eine neue Instanz der `GraphicsPathIterator`-Klasse. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Count](../../aspose.drawing.drawing2d/graphicspathiterator/count/) { get; } | Liest die Anzahl der Punkte im Pfad. |
| [SubpathCount](../../aspose.drawing.drawing2d/graphicspathiterator/subpathcount/) { get; } | Liest die Anzahl der Unterpfade im Pfad. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [CopyData](../../aspose.drawing.drawing2d/graphicspathiterator/copydata/)(ref PointF[], ref byte[], int, int) | Kopiert die Eigenschaften-Arrays GraphicsPath.PathPoints und GraphicsPath.PathTypes des zugehörigen [`GraphicsPath`](../graphicspath/) in die beiden angegebenen Arrays. |
| [Dispose](../../aspose.drawing.drawing2d/graphicspathiterator/dispose/)() | Führt anwendungsspezifische Aufgaben aus, die mit dem Freigeben, Freisetzen oder Zurücksetzen nicht verwalteter Ressourcen verbunden sind. |
| [Enumerate](../../aspose.drawing.drawing2d/graphicspathiterator/enumerate/)(ref PointF[], ref byte[]) | Kopiert die Eigenschaften-Arrays GraphicsPath.PathPoints und GraphicsPath.PathTypes des zugehörigen [`GraphicsPath`](../graphicspath/) in die beiden angegebenen Arrays. |
| [HasCurve](../../aspose.drawing.drawing2d/graphicspathiterator/hascurve/)() | Gibt an, ob der mit diesem `GraphicsPathIterator` verbundene Pfad eine Kurve enthält. |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker)(GraphicsPath) | Dieses `GraphicsPathIterator`‑Objekt hat ein zugehöriges [`GraphicsPath`](../graphicspath/)-Objekt. Diese Methode erhöht das zugehörige [`GraphicsPath`](../graphicspath/) zum nächsten Marker in dessen Pfad und kopiert alle Punkte zwischen dem aktuellen Marker und dem nächsten Marker (oder dem Pfadende) in ein zweites [`GraphicsPath`](../graphicspath/)-Objekt, das als Parameter übergeben wird. |
| [NextMarker](../../aspose.drawing.drawing2d/graphicspathiterator/nextmarker/#nextmarker_1)(out int, out int) | Erhöht den `GraphicsPathIterator` zum nächsten Marker im Pfad und gibt die Start- und Stoppindizes über die [out]-Parameter zurück. |
| [NextPathType](../../aspose.drawing.drawing2d/graphicspathiterator/nextpathtype/)(out byte, out int, out int) | Ermittelt den Startindex und den Endindex der nächsten Gruppe von Datenpunkten, die alle denselben Typ haben. |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath)(GraphicsPath, out bool) | Ermittelt die nächste Figur (Unterpfad) aus dem zugehörigen Pfad dieses `GraphicsPathIterator`. |
| [NextSubpath](../../aspose.drawing.drawing2d/graphicspathiterator/nextsubpath/#nextsubpath_1)(out int, out int, out bool) | Verschiebt den `GraphicsPathIterator` zum nächsten Unterpfad im Pfad. Der Startindex und Endindex des nächsten Unterpfads sind in den [out]-Parametern enthalten. |
| [Rewind](../../aspose.drawing.drawing2d/graphicspathiterator/rewind/)() | Setzt diesen `GraphicsPathIterator` auf den Anfang seines zugehörigen Pfads zurück. |

### Siehe auch

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


