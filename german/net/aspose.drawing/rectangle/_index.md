---
title: "Struktur Rectangle"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.Rectangle-Struktur. Speichert ein Set von vier Ganzzahlen, die den Ort und die Größe eines Rechtecks darstellen"
type: docs
weight: 1000
url: /de/net/aspose.drawing/rectangle/
---
## Rectangle structure

Speichert ein Set von vier Ganzzahlen, die den Ort und die Größe eines Rechtecks darstellen.

```csharp
public struct Rectangle : IEquatable<Rectangle>
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Rectangle](rectangle/#constructor)(Point, Size) | Initialisiert eine neue Instanz der `Rectangle`-Struktur mit dem angegebenen Ort und der angegebenen Größe. |
| [Rectangle](rectangle/#constructor_1)(int, int, int, int) | Initialisiert eine neue Instanz der Rectangle-Struktur mit dem angegebenen Ort und der angegebenen Größe. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Bottom](../../aspose.drawing/rectangle/bottom/) { get; } | Gibt die y-Koordinate zurück, die die Summe der Y- und Height-Eigenschaftswerte dieser Rectangle-Struktur ist. |
| [Height](../../aspose.drawing/rectangle/height/) { get; set; } | Liest oder setzt die Höhe dieser Rectangle-Struktur. |
| [IsEmpty](../../aspose.drawing/rectangle/isempty/) { get; } | Gibt einen Wert zurück, der angibt, ob alle numerischen Eigenschaften dieses `Rectangle` den Wert Null haben. |
| [Left](../../aspose.drawing/rectangle/left/) { get; } | Gibt die x-Koordinate der linken Kante dieser Rectangle-Struktur zurück. |
| [Location](../../aspose.drawing/rectangle/location/) { get; set; } | Liest oder setzt die Koordinaten der oberen linken Ecke dieser Rectangle-Struktur. |
| [Right](../../aspose.drawing/rectangle/right/) { get; } | Gibt die x-Koordinate zurück, die die Summe der X- und Width-Eigenschaftswerte dieser Rectangle-Struktur ist. |
| [Size](../../aspose.drawing/rectangle/size/) { get; set; } | Liest oder setzt die Größe dieses Rectangle. |
| [Top](../../aspose.drawing/rectangle/top/) { get; } | Gibt die y-Koordinate der oberen Kante dieser Rectangle-Struktur zurück. |
| [Width](../../aspose.drawing/rectangle/width/) { get; set; } | Liest oder setzt die Breite dieser Rectangle-Struktur. |
| [X](../../aspose.drawing/rectangle/x/) { get; set; } | Liest oder setzt die x-Koordinate der oberen linken Ecke dieser Rectangle-Struktur. |
| [Y](../../aspose.drawing/rectangle/y/) { get; set; } | Liest oder setzt die y-Koordinate der oberen linken Ecke dieser Rectangle-Struktur. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| static [Ceiling](../../aspose.drawing/rectangle/ceiling/)(RectangleF) | Konvertiert die angegebene RectangleF-Struktur in eine Rectangle-Struktur, indem die RectangleF-Werte auf die nächsthöheren Ganzzahlen gerundet werden. |
| static [FromLTRB](../../aspose.drawing/rectangle/fromltrb/)(int, int, int, int) | Erstellt eine Rectangle-Struktur mit den angegebenen Kantenpositionen. |
| static [Inflate](../../aspose.drawing/rectangle/inflate/)(Rectangle, int, int) | Erstellt ein `Rectangle`, das um den angegebenen Betrag erweitert wird. |
| static [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle, Rectangle) | Gibt eine dritte Rectangle-Struktur zurück, die die Schnittmenge zweier anderer Rectangle-Strukturen darstellt. Wenn keine Schnittmenge vorhanden ist, wird ein leeres Rectangle zurückgegeben. |
| static [Round](../../aspose.drawing/rectangle/round/)(RectangleF) | Konvertiert das angegebene RectangleF in ein Rectangle, indem die RectangleF-Werte auf die nächsten Ganzzahlen gerundet werden. |
| static [Truncate](../../aspose.drawing/rectangle/truncate/)(RectangleF) | Konvertiert das angegebene RectangleF in ein Rectangle, indem die RectangleF-Werte abgeschnitten werden. |
| static [Union](../../aspose.drawing/rectangle/union/)(Rectangle, Rectangle) | Gibt eine Rectangle-Struktur zurück, die die Vereinigung von zwei Rectangle-Strukturen enthält. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains)(Point) | Bestimmt, ob der angegebene Punkt innerhalb dieser Rectangle-Struktur liegt. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_1)(Rectangle) | Bestimmt, ob der durch *rect* dargestellte rechteckige Bereich vollständig innerhalb des durch dieses `Rectangle` dargestellten rechteckigen Bereichs liegt. |
| [Contains](../../aspose.drawing/rectangle/contains/#contains_2)(int, int) | Bestimmt, ob der angegebene Punkt innerhalb dieser Rectangle-Struktur liegt. |
| override [Equals](../../aspose.drawing/rectangle/equals/#equals_1)(object) | Prüft, ob obj eine Rectangle-Struktur mit derselben Position und Größe wie diese Rectangle-Struktur ist. |
| [Equals](../../aspose.drawing/rectangle/equals/#equals)(Rectangle) | Prüft, ob die andere `Rectangle`-Struktur dieselbe Position und Größe wie diese `Rectangle`-Struktur hat. |
| override [GetHashCode](../../aspose.drawing/rectangle/gethashcode/)() | Gibt den Hashcode für diese Rectangle-Struktur zurück. Informationen zur Verwendung von Hashcodes finden Sie unter GetHashCode. |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate)(Size) | Vergrößert dieses Rectangle um den angegebenen Betrag. |
| [Inflate](../../aspose.drawing/rectangle/inflate/#inflate_1)(int, int) | Vergrößert dieses Rectangle um den angegebenen Betrag. |
| [Intersect](../../aspose.drawing/rectangle/intersect/)(Rectangle) | Ersetzt dieses Rectangle durch die Schnittmenge von sich selbst und dem angegebenen Rectangle. |
| [IntersectsWith](../../aspose.drawing/rectangle/intersectswith/)(Rectangle) | Bestimmt, ob dieses Rechteck mit *rect* schneidet. |
| [Offset](../../aspose.drawing/rectangle/offset/#offset)(Point) | Verschiebt die Position dieses Rechtecks um den angegebenen Betrag. |
| [Offset](../../aspose.drawing/rectangle/offset/#offset_1)(int, int) | Verschiebt die Position dieses Rechtecks um den angegebenen Betrag. |
| override [ToString](../../aspose.drawing/rectangle/tostring/)() | Konvertiert die Attribute dieses `Rectangle` in eine menschenlesbare Zeichenkette. |
| [operator ==](../../aspose.drawing/rectangle/op_equality/) | Prüft, ob zwei Rectangle-Strukturen dieselbe Position und Größe haben. |
| [operator !=](../../aspose.drawing/rectangle/op_inequality/) | Prüft, ob sich zwei Rectangle-Strukturen in Position oder Größe unterscheiden. |

## Felder

| Name | Beschreibung |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/rectangle/empty/) | Stellt eine Rectangle-Struktur dar, deren Eigenschaften nicht initialisiert sind. |

### Siehe auch

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


