---
title: "Struktur RectangleF"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.RectangleF-Struktur. Speichert einen Satz von vier Gleitkommazahlen, die den Ort und die Größe eines Rechtecks darstellen. Für fortgeschrittene Regionsfunktionen verwenden Sie ein Region-Objekt."
type: docs
weight: 1010
url: /de/net/aspose.drawing/rectanglef/
---
## RectangleF structure

Speichert einen Satz von vier Gleitkommazahlen, die den Ort und die Größe eines Rechtecks darstellen. Für fortgeschrittene Regionsfunktionen verwenden Sie ein Region-Objekt.

```csharp
public struct RectangleF : IEquatable<RectangleF>
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [RectangleF](rectanglef/#constructor)(PointF, SizeF) | Initialisiert eine neue Instanz der RectangleF-Struktur mit dem angegebenen Ort und der Größe. |
| [RectangleF](rectanglef/#constructor_1)(float, float, float, float) | Initialisiert eine neue Instanz der RectangleF-Struktur mit dem angegebenen Ort und der Größe. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Bottom](../../aspose.drawing/rectanglef/bottom/) { get; } | Ermittelt die y-Koordinate, die die Summe aus Y und Höhe dieser RectangleF-Struktur ist. |
| [Height](../../aspose.drawing/rectanglef/height/) { get; set; } | Ermittelt oder legt die Höhe dieser RectangleF-Struktur fest. |
| [IsEmpty](../../aspose.drawing/rectanglef/isempty/) { get; } | Ermittelt einen Wert, der angibt, ob die Breite- oder Höhe-Eigenschaft dieser RectangleF den Wert null hat. |
| [Left](../../aspose.drawing/rectanglef/left/) { get; } | Ermittelt die x-Koordinate der linken Kante dieser RectangleF-Struktur. |
| [Location](../../aspose.drawing/rectanglef/location/) { get; set; } | Liest oder setzt die Koordinaten der oberen linken Ecke dieser RectangleF-Struktur. |
| [Right](../../aspose.drawing/rectanglef/right/) { get; } | Liest die x-Koordinate, die die Summe aus X und Width dieser RectangleF-Struktur ist. |
| [Size](../../aspose.drawing/rectanglef/size/) { get; set; } | Liest oder setzt die Größe dieser RectangleF. |
| [Top](../../aspose.drawing/rectanglef/top/) { get; } | Liest die y-Koordinate der oberen Kante dieser RectangleF-Struktur. |
| [Width](../../aspose.drawing/rectanglef/width/) { get; set; } | Liest oder setzt die Breite dieser RectangleF-Struktur. |
| [X](../../aspose.drawing/rectanglef/x/) { get; set; } | Liest oder setzt die x-Koordinate der oberen linken Ecke dieser RectangleF-Struktur. |
| [Y](../../aspose.drawing/rectanglef/y/) { get; set; } | Liest oder setzt die x-Koordinate der oberen linken Ecke dieser RectangleF-Struktur. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| static [FromLTRB](../../aspose.drawing/rectanglef/fromltrb/)(float, float, float, float) | Erstellt eine RectangleF-Struktur mit der oberen linken und unteren rechten Ecke an den angegebenen Positionen. |
| static [Inflate](../../aspose.drawing/rectanglef/inflate/)(RectangleF, float, float) | Erstellt und gibt eine aufgeblähte Kopie der angegebenen RectangleF-Struktur zurück. Die Kopie wird um den angegebenen Betrag aufgebläht. Das ursprüngliche Rechteck bleibt unverändert. |
| static [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF, RectangleF) | Gibt eine RectangleF-Struktur zurück, die die Schnittmenge zweier Rechtecke darstellt. Wenn es keine Schnittmenge gibt, wird ein leeres RectangleF zurückgegeben. |
| static [Union](../../aspose.drawing/rectanglef/union/)(RectangleF, RectangleF) | Erstellt das kleinste mögliche dritte Rechteck, das beide der beiden Rechtecke, die eine Vereinigung bilden, enthalten kann. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains)(PointF) | Bestimmt, ob der angegebene Punkt innerhalb dieser RectangleF-Struktur liegt. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_1)(RectangleF) | Bestimmt, ob der durch *rect* dargestellte rechteckige Bereich vollständig innerhalb dieser RectangleF-Struktur liegt. |
| [Contains](../../aspose.drawing/rectanglef/contains/#contains_2)(float, float) | Bestimmt, ob der angegebene Punkt innerhalb dieser RectangleF-Struktur liegt. |
| override [Equals](../../aspose.drawing/rectanglef/equals/#equals_1)(object) | Bestimmt, ob das angegebene Objekt dieser Instanz gleich ist. |
| [Equals](../../aspose.drawing/rectanglef/equals/#equals)(RectangleF) | Prüft, ob eine andere `RectangleF`-Struktur dieselbe Position und Größe wie diese `RectangleF`-Struktur hat. |
| override [GetHashCode](../../aspose.drawing/rectanglef/gethashcode/)() | Gibt einen Hashcode für diese Instanz zurück. |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate)(SizeF) | Bläht dieses RectangleF um den angegebenen Betrag auf. |
| [Inflate](../../aspose.drawing/rectanglef/inflate/#inflate_1)(float, float) | Bläht diese RectangleF-Struktur um den angegebenen Betrag auf. |
| [Intersect](../../aspose.drawing/rectanglef/intersect/)(RectangleF) | Ersetzt diese RectangleF-Struktur durch die Schnittmenge von ihr selbst und der angegebenen RectangleF-Struktur. |
| [IntersectsWith](../../aspose.drawing/rectanglef/intersectswith/)(RectangleF) | Bestimmt, ob dieses Rechteck mit *rect* schneidet. |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset)(PointF) | Verschiebt die Position dieses Rechtecks um den angegebenen Betrag. |
| [Offset](../../aspose.drawing/rectanglef/offset/#offset_1)(float, float) | Verschiebt die Position dieses Rechtecks um den angegebenen Betrag. |
| override [ToString](../../aspose.drawing/rectanglef/tostring/)() | Konvertiert die Attribute dieses [`Rectangle`](../rectangle/) in einen menschenlesbaren String. |
| [operator ==](../../aspose.drawing/rectanglef/op_equality/) | Prüft, ob zwei RectangleF-Strukturen dieselbe Position und Größe haben. |
| [implicit operator](../../aspose.drawing/rectanglef/op_implicit/) | Konvertiert die angegebene Rectangle-Struktur in eine RectangleF-Struktur. |
| [operator !=](../../aspose.drawing/rectanglef/op_inequality/) | Prüft, ob sich zwei RectangleF-Strukturen in Position oder Größe unterscheiden. |

## Felder

| Name | Beschreibung |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectanglef/empty/) | Stellt eine Instanz der RectangleF-Klasse dar, deren Mitglieder nicht initialisiert sind. |

### Siehe auch

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


