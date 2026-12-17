---
title: "Struktur Point"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.Point struct. Stellt ein geordnetes Paar von ganzzahligen x- und y-Koordinaten dar, das einen Punkt in einer zweidimensionalen Ebene definiert."
type: docs
weight: 900
url: /de/net/aspose.drawing/point/
---
## Point structure

Stellt ein geordnetes Paar von ganzzahligen x- und y-Koordinaten dar, das einen Punkt in einer zweidimensionalen Ebene definiert.

```csharp
public struct Point : IEquatable<Point>
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Point](point/#constructor_1)(int) | Initialisiert eine neue Instanz der `Point`-Struktur mit Koordinaten, die durch einen ganzzahligen Wert angegeben werden. |
| [Point](point/#constructor)(Size) | Initialisiert eine neue Instanz der `Point`-Struktur aus einer [`Size`](../size/)-Instanz. |
| [Point](point/#constructor_2)(int, int) | Initialisiert eine neue Instanz der `Point`-Struktur mit den angegebenen Koordinaten. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [IsEmpty](../../aspose.drawing/point/isempty/) { get; } | Gibt einen Wert zurück, der angibt, ob dieser Punkt leer ist. |
| [X](../../aspose.drawing/point/x/) { get; set; } | Liest oder setzt die x-Koordinate dieses Punktes. |
| [Y](../../aspose.drawing/point/y/) { get; set; } | Liest oder setzt die y-Koordinate dieses Punktes. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| static [Add](../../aspose.drawing/point/add/)(Point, Size) | Addiert die angegebene Size zum angegebenen Point. |
| static [Ceiling](../../aspose.drawing/point/ceiling/)(PointF) | Konvertiert ein [`PointF`](../pointf/) zu einem `Point`, indem für alle Koordinaten eine Aufrundungsoperation (Ceiling) durchgeführt wird. |
| static [Round](../../aspose.drawing/point/round/)(PointF) | Konvertiert das angegebene PointF in ein Point-Objekt, indem die Point-Werte auf die nächste ganze Zahl gerundet werden. |
| static [Subtract](../../aspose.drawing/point/subtract/)(Point, Size) | Verschiebt ein `Point` um das Negative einer angegebenen [`Size`](../size/). |
| static [Truncate](../../aspose.drawing/point/truncate/)(PointF) | Konvertiert ein PointF in ein Point, indem für alle Koordinaten eine Abschneideoperation (Truncate) durchgeführt wird. |
| override [Equals](../../aspose.drawing/point/equals/#equals_1)(object) | Gibt an, ob dieser Point dieselben Koordinaten wie das angegebene Objekt enthält. |
| [Equals](../../aspose.drawing/point/equals/#equals)(Point) | Prüft, ob die andere `Point`-Struktur dieselbe Position wie diese `Point`-Struktur hat. |
| override [GetHashCode](../../aspose.drawing/point/gethashcode/)() | Gibt einen Hashcode für dieses Point zurück. |
| [Offset](../../aspose.drawing/point/offset/#offset)(Point) | Verschiebt dieses Point um das angegebene Point. |
| [Offset](../../aspose.drawing/point/offset/#offset_1)(int, int) | Verschiebt dieses Point um den angegebenen Betrag. |
| override [ToString](../../aspose.drawing/point/tostring/)() | Konvertiert die Attribute dieses `Point` in einen menschenlesbaren String. |
| [operator +](../../aspose.drawing/point/op_addition/) | Verschiebt ein `Point` um eine gegebene [`Size`](../size/) . |
| [operator ==](../../aspose.drawing/point/op_equality/) | Vergleicht zwei Point-Objekte. Das Ergebnis gibt an, ob die Werte der X- und Y-Eigenschaften der beiden Point-Objekte gleich sind. |
| [explicit operator](../../aspose.drawing/point/op_explicit/) | Erstellt ein [`Size`](../size/) mit den Koordinaten des angegebenen `Point`. |
| [implicit operator](../../aspose.drawing/point/op_implicit/) | Konvertiert die angegebene Point-Struktur in eine PointF-Struktur. |
| [operator !=](../../aspose.drawing/point/op_inequality/) | Vergleicht zwei Point-Objekte. Das Ergebnis gibt an, ob die Werte der X- oder Y-Eigenschaften der beiden Point-Objekte ungleich sind. |
| [operator -](../../aspose.drawing/point/op_subtraction/) | Verschiebt ein `Point` um das Negative einer angegebenen [`Size`](../size/). |

## Felder

| Name | Beschreibung |
| --- | --- |
| static readonly [Empty](../../aspose.drawing/point/empty/) | Stellt ein Point dar, dessen X- und Y-Werte auf Null gesetzt sind. |

### Siehe auch

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


