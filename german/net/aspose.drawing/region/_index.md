---
title: "Klasse Region"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Aspose.Drawing.Region-Klasse. Beschreibt das Innere einer Grafikform, die aus Rechtecken und Pfaden besteht. Diese Klasse kann nicht abgeleitet werden"
type: docs
weight: 1020
url: /de/net/aspose.drawing/region/
---
## Region class

Beschreibt das Innere einer Grafikform, die aus Rechtecken und Pfaden besteht. Diese Klasse kann nicht abgeleitet werden.

```csharp
public sealed class Region : IDisposable
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Region](region/#constructor)() | Initialisiert eine neue Instanz der `Region`-Klasse. |
| [Region](region/#constructor_1)(GraphicsPath) | Initialisiert eine neue Instanz der `Region`-Klasse mit dem angegebenen GraphicsPath. |
| [Region](region/#constructor_3)(Rectangle) | Initialisiert eine neue Instanz der `Region`-Klasse aus der angegebenen Rectangle-Struktur. |
| [Region](region/#constructor_4)(RectangleF) | Initialisiert eine neue Instanz der `Region`-Klasse aus der angegebenen RectangleF-Struktur. |
| [Region](region/#constructor_2)(RegionData) | Initialisiert eine neue Instanz der `Region`-Klasse aus den angegebenen Daten. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [Clone](../../aspose.drawing/region/clone/)() | Erstellt eine exakte Kopie dieser Region. |
| [Complement](../../aspose.drawing/region/complement/#complement)(GraphicsPath) | Aktualisiert diese Region, sodass sie den Teil des angegebenen GraphicsPath enthält, der nicht mit dieser Region überschneidet. |
| [Complement](../../aspose.drawing/region/complement/#complement_1)(Rectangle) | Aktualisiert diese Region, sodass sie den Teil der angegebenen Rectangle-Struktur enthält, der nicht mit dieser Region überschneidet. |
| [Complement](../../aspose.drawing/region/complement/#complement_2)(RectangleF) | Aktualisiert diese Region, sodass sie den Teil der angegebenen RectangleF-Struktur enthält, der nicht mit dieser Region überschneidet. |
| [Complement](../../aspose.drawing/region/complement/#complement_3)(Region) | Aktualisiert diese Region, sodass sie den Teil der angegebenen Region enthält, der nicht mit dieser Region überschneidet. |
| [Dispose](../../aspose.drawing/region/dispose/)() | Gibt alle von dieser Region verwendeten Ressourcen frei. |
| [Equals](../../aspose.drawing/region/equals/#equals)(Region, Graphics) | Prüft, ob die angegebene Region auf der angegebenen Zeichenfläche identisch mit dieser Region ist. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude)(GraphicsPath) | Aktualisiert diese Region, sodass sie nur den Teil ihres Inneren enthält, der nicht mit dem angegebenen GraphicsPath überschneidet. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_1)(Rectangle) | Aktualisiert diese Region, sodass sie nur den Teil ihres Inneren enthält, der nicht mit der angegebenen Rectangle-Struktur überschneidet. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_2)(RectangleF) | Aktualisiert diese Region, sodass sie nur den Teil ihres Inneren enthält, der nicht mit der angegebenen RectangleF-Struktur überschneidet. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_3)(Region) | Aktualisiert diese Region, sodass sie nur den Teil ihres Inneren enthält, der nicht mit der angegebenen Region überschneidet. |
| [GetBounds](../../aspose.drawing/region/getbounds/)(Graphics) | Gibt eine RectangleF-Struktur zurück, die ein Rechteck darstellt, das diese Region auf der Zeichenfläche eines Graphics-Objekts begrenzt. |
| [GetRegionData](../../aspose.drawing/region/getregiondata/)() | Gibt ein RegionData zurück, das die Informationen darstellt, die diese Region beschreiben. |
| [GetRegionScans](../../aspose.drawing/region/getregionscans/)(Matrix) | Gibt ein Array von RectangleF-Strukturen zurück, das diese Region annähert, nachdem die angegebene Matrixtransformation angewendet wurde. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect)(GraphicsPath) | Aktualisiert diese Region auf die Schnittmenge mit dem angegebenen GraphicsPath. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_1)(Rectangle) | Aktualisiert diese Region auf die Schnittmenge mit der angegebenen Rectangle-Struktur. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_2)(RectangleF) | Aktualisiert diese Region auf die Schnittmenge mit der angegebenen RectangleF-Struktur. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_3)(Region) | Aktualisiert diese Region auf die Schnittmenge mit der angegebenen Region. |
| [IsEmpty](../../aspose.drawing/region/isempty/)(Graphics) | Prüft, ob diese Region auf der angegebenen Zeichenfläche ein leeres Inneres hat. |
| [IsInfinite](../../aspose.drawing/region/isinfinite/)(Graphics) | Prüft, ob diese Region auf der angegebenen Zeichenfläche ein unendliches Inneres hat. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible)(Point) | Prüft, ob die angegebene Point-Struktur innerhalb dieser Region liegt. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_2)(PointF) | Prüft, ob die angegebene PointF-Struktur innerhalb dieser Region liegt. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_4)(Rectangle) | Prüft, ob ein Teil der angegebenen Rectangle-Struktur innerhalb dieser Region liegt. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_6)(RectangleF) | Prüft, ob ein Teil der angegebenen RectangleF-Struktur innerhalb dieser Region liegt. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_11)(float, float) | Prüft, ob der angegebene Punkt innerhalb dieser Region liegt. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_1)(Point, Graphics) | Prüft, ob die angegebene Point-Struktur innerhalb dieser Region liegt, wenn sie mit dem angegebenen Graphics gezeichnet wird. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_3)(PointF, Graphics) | Prüft, ob die angegebene PointF-Struktur innerhalb dieser Region liegt, wenn sie mit dem angegebenen Graphics gezeichnet wird. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_5)(Rectangle, Graphics) | Prüft, ob ein Teil der angegebenen Rectangle-Struktur innerhalb dieser Region liegt, wenn sie mit dem angegebenen Graphics gezeichnet wird. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_7)(RectangleF, Graphics) | Prüft, ob ein Teil der angegebenen RectangleF-Struktur innerhalb dieser Region liegt, wenn sie mit dem angegebenen Graphics gezeichnet wird. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_12)(float, float, Graphics) | Prüft, ob der angegebene Punkt innerhalb dieser Region liegt, wenn er mit dem angegebenen Graphics gezeichnet wird. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_8)(int, int, Graphics) | Prüft, ob der angegebene Punkt innerhalb dieses Region-Objekts liegt, wenn er mit dem angegebenen Graphics-Objekt gezeichnet wird. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_13)(float, float, float, float) | Prüft, ob ein Teil des angegebenen Rechtecks innerhalb dieser Region liegt. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_9)(int, int, int, int) | Prüft, ob ein Teil des angegebenen Rechtecks innerhalb dieser Region liegt. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_14)(float, float, float, float, Graphics) | Prüft, ob ein Teil des angegebenen Rechtecks innerhalb dieser Region liegt, wenn es mit dem angegebenen Graphics gezeichnet wird. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_10)(int, int, int, int, Graphics) | Prüft, ob ein Teil des angegebenen Rechtecks innerhalb dieser Region liegt, wenn es mit dem angegebenen Graphics gezeichnet wird. |
| [MakeEmpty](../../aspose.drawing/region/makeempty/)() | Initialisiert diese Region mit einem leeren Inneren. |
| [MakeInfinite](../../aspose.drawing/region/makeinfinite/)() | Initialisiert dieses Region-Objekt mit einem unendlichen Inneren. |
| [Transform](../../aspose.drawing/region/transform/)(Matrix) | Transformiert diese Region mit der angegebenen Matrix. |
| [Translate](../../aspose.drawing/region/translate/#translate_1)(float, float) | Verschiebt die Koordinaten dieser Region um den angegebenen Betrag. |
| [Translate](../../aspose.drawing/region/translate/#translate)(int, int) | Verschiebt die Koordinaten dieser Region um den angegebenen Betrag. |
| [Union](../../aspose.drawing/region/union/#union)(GraphicsPath) | Aktualisiert diese Region zur Vereinigung mit dem angegebenen GraphicsPath. |
| [Union](../../aspose.drawing/region/union/#union_1)(Rectangle) | Aktualisiert diese Region zur Vereinigung von sich selbst und der angegebenen Rectangle-Struktur. |
| [Union](../../aspose.drawing/region/union/#union_2)(RectangleF) | Aktualisiert diese Region zur Vereinigung von sich selbst und der angegebenen RectangleF-Struktur. |
| [Union](../../aspose.drawing/region/union/#union_3)(Region) | Aktualisiert diese Region zur Vereinigung von sich selbst und der angegebenen Region. |
| [Xor](../../aspose.drawing/region/xor/#xor)(GraphicsPath) | Aktualisiert diese Region zur Vereinigung minus der Schnittmenge von sich selbst mit dem angegebenen GraphicsPath. |
| [Xor](../../aspose.drawing/region/xor/#xor_1)(Rectangle) | Aktualisiert diese Region zur Vereinigung minus der Schnittmenge von sich selbst mit der angegebenen Rectangle-Struktur. |
| [Xor](../../aspose.drawing/region/xor/#xor_2)(RectangleF) | Aktualisiert diese Region zur Vereinigung minus der Schnittmenge von sich selbst mit der angegebenen RectangleF-Struktur. |
| [Xor](../../aspose.drawing/region/xor/#xor_3)(Region) | Aktualisiert diese Region zur Vereinigung minus der Schnittmenge von sich selbst mit der angegebenen Region. |

### Siehe auch

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


