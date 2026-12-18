---
title: "Klasse Region"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "System.Drawing.Region klasse. Beschrijft het interieur van een grafische vorm samengesteld uit rechthoeken en paden. Deze klasse kan niet worden geërfd."
type: docs
weight: 1020
url: /nl/net/system.drawing/region/
---
## Region class

Beschrijft het interieur van een grafische vorm die bestaat uit rechthoeken en paden. Deze klasse kan niet worden geërfd.

```csharp
public sealed class Region : IDisposable
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Region](region/#constructor)() | Initialiseert een nieuw exemplaar van de `Region` klasse. |
| [Region](region/#constructor_1)(GraphicsPath) | Initialiseert een nieuw exemplaar van de `Region` klasse met de opgegeven GraphicsPath. |
| [Region](region/#constructor_3)(Rectangle) | Initialiseert een nieuw exemplaar van de `Region` klasse vanuit de opgegeven Rectangle-structuur. |
| [Region](region/#constructor_4)(RectangleF) | Initialiseert een nieuw exemplaar van de `Region` klasse vanuit de opgegeven RectangleF-structuur. |
| [Region](region/#constructor_2)(RegionData) | Initialiseert een nieuw exemplaar van de `Region` klasse vanuit de opgegeven gegevens. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Clone](../../system.drawing/region/clone/)() | Maakt een exacte kopie van deze Region. |
| [Complement](../../system.drawing/region/complement/#complement)(GraphicsPath) | Werk deze Region bij zodat deze het gedeelte van de opgegeven GraphicsPath bevat dat niet overlapt met deze Region. |
| [Complement](../../system.drawing/region/complement/#complement_1)(Rectangle) | Werk deze Region bij zodat deze het gedeelte van de opgegeven Rectangle-structuur bevat dat niet overlapt met deze Region. |
| [Complement](../../system.drawing/region/complement/#complement_2)(RectangleF) | Werk deze Region bij zodat deze het gedeelte van de opgegeven RectangleF-structuur bevat dat niet overlapt met deze Region. |
| [Complement](../../system.drawing/region/complement/#complement_3)(Region) | Werk deze Region bij zodat deze het gedeelte van de opgegeven Region bevat dat niet overlapt met deze Region. |
| [Dispose](../../system.drawing/region/dispose/)() | Vrijgeeft alle bronnen die door deze Region worden gebruikt. |
| [Equals](../../system.drawing/region/equals/#equals)(Region, Graphics) | Test of de opgegeven Region identiek is aan deze Region op het opgegeven tekenoppervlak. |
| [Exclude](../../system.drawing/region/exclude/#exclude)(GraphicsPath) | Werk deze Region bij zodat deze alleen het gedeelte van zijn interieur bevat dat niet overlapt met de opgegeven GraphicsPath. |
| [Exclude](../../system.drawing/region/exclude/#exclude_1)(Rectangle) | Werk deze Region bij zodat deze alleen het gedeelte van zijn interieur bevat dat niet overlapt met de opgegeven Rectangle-structuur. |
| [Exclude](../../system.drawing/region/exclude/#exclude_2)(RectangleF) | Werk deze Region bij zodat deze alleen het gedeelte van zijn interieur bevat dat niet overlapt met de opgegeven RectangleF-structuur. |
| [Exclude](../../system.drawing/region/exclude/#exclude_3)(Region) | Werk deze Region bij zodat deze alleen het gedeelte van zijn interieur bevat dat niet overlapt met de opgegeven Region. |
| [GetBounds](../../system.drawing/region/getbounds/)(Graphics) | Haalt een RectangleF-structuur op die een rechthoek vertegenwoordigt die deze Region begrenst op het tekenoppervlak van een Graphics-object. |
| [GetRegionData](../../system.drawing/region/getregiondata/)() | Retourneert een RegionData die de informatie bevat die deze Region beschrijft. |
| [GetRegionScans](../../system.drawing/region/getregionscans/)(Matrix) | Retourneert een array van RectangleF-structuren die deze Region benaderen nadat de opgegeven matrixtransformatie is toegepast. |
| [Intersect](../../system.drawing/region/intersect/#intersect)(GraphicsPath) | Werk deze Region bij naar de doorsnede van zichzelf met de opgegeven GraphicsPath. |
| [Intersect](../../system.drawing/region/intersect/#intersect_1)(Rectangle) | Werk deze Region bij naar de doorsnede van zichzelf met de opgegeven Rectangle-structuur. |
| [Intersect](../../system.drawing/region/intersect/#intersect_2)(RectangleF) | Bijwerkt dit Region naar de intersectie van zichzelf met de opgegeven RectangleF-structuur. |
| [Intersect](../../system.drawing/region/intersect/#intersect_3)(Region) | Bijwerkt dit Region naar de intersectie van zichzelf met de opgegeven Region. |
| [IsEmpty](../../system.drawing/region/isempty/)(Graphics) | Test of dit Region een lege binnenkant heeft op het opgegeven tekenoppervlak. |
| [IsInfinite](../../system.drawing/region/isinfinite/)(Graphics) | Test of dit Region een oneindige binnenkant heeft op het opgegeven tekenoppervlak. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_7)(Point) | Test of de opgegeven Point-structuur zich binnen dit Region bevindt. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_9)(PointF) | Test of de opgegeven PointF-structuur zich binnen dit Region bevindt. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_11)(Rectangle) | Test of een deel van de opgegeven Rectangle-structuur zich binnen dit Region bevindt. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_13)(RectangleF) | Test of een deel van de opgegeven RectangleF-structuur zich binnen dit Region bevindt. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_3)(float, float) | Test of het opgegeven punt zich binnen dit Region bevindt. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_8)(Point, Graphics) | Test of de opgegeven Point-structuur zich binnen dit Region bevindt wanneer deze wordt getekend met de opgegeven Graphics. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_10)(PointF, Graphics) | Test of de opgegeven PointF-structuur zich binnen dit Region bevindt wanneer deze wordt getekend met de opgegeven Graphics. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_12)(Rectangle, Graphics) | Test of een deel van de opgegeven Rectangle-structuur zich binnen dit Region bevindt wanneer deze wordt getekend met de opgegeven Graphics. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_14)(RectangleF, Graphics) | Test of een deel van de opgegeven RectangleF-structuur zich binnen dit Region bevindt wanneer deze wordt getekend met de opgegeven Graphics. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_6)(float, float, Graphics) | Test of het opgegeven punt zich binnen dit Region bevindt wanneer deze wordt getekend met de opgegeven Graphics. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_2)(int, int, Graphics) | Test of het opgegeven punt zich binnen dit Region-object bevindt wanneer dit wordt getekend met het opgegeven Graphics-object. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_4)(float, float, float, float) | Test of een deel van de opgegeven rechthoek zich binnen dit Region bevindt. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible)(int, int, int, int) | Test of een deel van de opgegeven rechthoek zich binnen dit Region bevindt. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_5)(float, float, float, float, Graphics) | Test of een deel van de opgegeven rechthoek zich binnen dit Region bevindt wanneer deze wordt getekend met de opgegeven Graphics. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_1)(int, int, int, int, Graphics) | Test of een deel van de opgegeven rechthoek zich binnen dit Region bevindt wanneer deze wordt getekend met de opgegeven Graphics. |
| [MakeEmpty](../../system.drawing/region/makeempty/)() | Initialiseert dit Region naar een lege binnenkant. |
| [MakeInfinite](../../system.drawing/region/makeinfinite/)() | Initialiseert dit Region-object naar een oneindige binnenkant. |
| [Transform](../../system.drawing/region/transform/)(Matrix) | Transformeert dit Region met de opgegeven Matrix. |
| [Translate](../../system.drawing/region/translate/#translate_1)(float, float) | Verschuift de coördinaten van dit Region met de opgegeven hoeveelheid. |
| [Translate](../../system.drawing/region/translate/#translate)(int, int) | Verschuift de coördinaten van dit Region met de opgegeven hoeveelheid. |
| [Union](../../system.drawing/region/union/#union)(GraphicsPath) | Bijwerkt dit Region naar de unie van zichzelf en de opgegeven GraphicsPath. |
| [Union](../../system.drawing/region/union/#union_1)(Rectangle) | Bijwerkt dit Region naar de unie van zichzelf en de opgegeven Rectangle-structuur. |
| [Union](../../system.drawing/region/union/#union_2)(RectangleF) | Bijwerkt dit Region naar de unie van zichzelf en de opgegeven RectangleF-structuur. |
| [Union](../../system.drawing/region/union/#union_3)(Region) | Bijwerkt dit Region naar de unie van zichzelf en de opgegeven Region. |
| [Xor](../../system.drawing/region/xor/#xor)(GraphicsPath) | Werk dit Region bij naar de unie min de intersectie van zichzelf met het opgegeven GraphicsPath. |
| [Xor](../../system.drawing/region/xor/#xor_1)(Rectangle) | Werk dit Region bij naar de unie min de intersectie van zichzelf met de opgegeven Rectangle-structuur. |
| [Xor](../../system.drawing/region/xor/#xor_2)(RectangleF) | Werk dit Region bij naar de unie min de intersectie van zichzelf met de opgegeven RectangleF-structuur. |
| [Xor](../../system.drawing/region/xor/#xor_3)(Region) | Werk dit Region bij naar de unie min de intersectie van zichzelf met het opgegeven Region. |

### Zie ook

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


