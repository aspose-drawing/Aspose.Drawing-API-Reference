---
title: "Klasse Region"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Aspose.Drawing.Region class. Beschrijft het interieur van een grafische vorm die bestaat uit rechthoeken en paden. Deze class kan niet worden geërfd"
type: docs
weight: 1020
url: /nl/net/aspose.drawing/region/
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
| [Clone](../../aspose.drawing/region/clone/)() | Maakt een exacte kopie van deze Region. |
| [Complement](../../aspose.drawing/region/complement/#complement)(GraphicsPath) | Werk deze Region bij zodat deze het gedeelte van de opgegeven GraphicsPath bevat dat niet overlapt met deze Region. |
| [Complement](../../aspose.drawing/region/complement/#complement_1)(Rectangle) | Werk deze Region bij zodat deze het gedeelte van de opgegeven Rectangle-structuur bevat dat niet overlapt met deze Region. |
| [Complement](../../aspose.drawing/region/complement/#complement_2)(RectangleF) | Werk deze Region bij zodat deze het gedeelte van de opgegeven RectangleF-structuur bevat dat niet overlapt met deze Region. |
| [Complement](../../aspose.drawing/region/complement/#complement_3)(Region) | Werk deze Region bij zodat deze het gedeelte van de opgegeven Region bevat dat niet overlapt met deze Region. |
| [Dispose](../../aspose.drawing/region/dispose/)() | Vrijgeeft alle bronnen die door deze Region worden gebruikt. |
| [Equals](../../aspose.drawing/region/equals/#equals)(Region, Graphics) | Test of de opgegeven Region identiek is aan deze Region op het opgegeven tekenoppervlak. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude)(GraphicsPath) | Werk deze Region bij zodat deze alleen het gedeelte van zijn interieur bevat dat niet overlapt met de opgegeven GraphicsPath. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_1)(Rectangle) | Werk deze Region bij zodat deze alleen het gedeelte van zijn interieur bevat dat niet overlapt met de opgegeven Rectangle-structuur. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_2)(RectangleF) | Werk deze Region bij zodat deze alleen het gedeelte van zijn interieur bevat dat niet overlapt met de opgegeven RectangleF-structuur. |
| [Exclude](../../aspose.drawing/region/exclude/#exclude_3)(Region) | Werk deze Region bij zodat deze alleen het gedeelte van zijn interieur bevat dat niet overlapt met de opgegeven Region. |
| [GetBounds](../../aspose.drawing/region/getbounds/)(Graphics) | Haalt een RectangleF-structuur op die een rechthoek vertegenwoordigt die deze Region begrenst op het tekenoppervlak van een Graphics-object. |
| [GetRegionData](../../aspose.drawing/region/getregiondata/)() | Retourneert een RegionData die de informatie bevat die deze Region beschrijft. |
| [GetRegionScans](../../aspose.drawing/region/getregionscans/)(Matrix) | Retourneert een array van RectangleF-structuren die deze Region benaderen nadat de opgegeven matrixtransformatie is toegepast. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect)(GraphicsPath) | Werk deze Region bij naar de doorsnede van zichzelf met de opgegeven GraphicsPath. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_1)(Rectangle) | Werk deze Region bij naar de doorsnede van zichzelf met de opgegeven Rectangle-structuur. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_2)(RectangleF) | Bijwerkt dit Region naar de intersectie van zichzelf met de opgegeven RectangleF-structuur. |
| [Intersect](../../aspose.drawing/region/intersect/#intersect_3)(Region) | Bijwerkt dit Region naar de intersectie van zichzelf met de opgegeven Region. |
| [IsEmpty](../../aspose.drawing/region/isempty/)(Graphics) | Test of dit Region een lege binnenkant heeft op het opgegeven tekenoppervlak. |
| [IsInfinite](../../aspose.drawing/region/isinfinite/)(Graphics) | Test of dit Region een oneindige binnenkant heeft op het opgegeven tekenoppervlak. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible)(Point) | Test of de opgegeven Point-structuur zich binnen dit Region bevindt. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_2)(PointF) | Test of de opgegeven PointF-structuur zich binnen dit Region bevindt. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_4)(Rectangle) | Test of een deel van de opgegeven Rectangle-structuur zich binnen dit Region bevindt. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_6)(RectangleF) | Test of een deel van de opgegeven RectangleF-structuur zich binnen dit Region bevindt. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_11)(float, float) | Test of het opgegeven punt zich binnen dit Region bevindt. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_1)(Point, Graphics) | Test of de opgegeven Point-structuur zich binnen dit Region bevindt wanneer deze wordt getekend met de opgegeven Graphics. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_3)(PointF, Graphics) | Test of de opgegeven PointF-structuur zich binnen dit Region bevindt wanneer deze wordt getekend met de opgegeven Graphics. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_5)(Rectangle, Graphics) | Test of een deel van de opgegeven Rectangle-structuur zich binnen dit Region bevindt wanneer deze wordt getekend met de opgegeven Graphics. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_7)(RectangleF, Graphics) | Test of een deel van de opgegeven RectangleF-structuur zich binnen dit Region bevindt wanneer deze wordt getekend met de opgegeven Graphics. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_12)(float, float, Graphics) | Test of het opgegeven punt zich binnen dit Region bevindt wanneer deze wordt getekend met de opgegeven Graphics. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_8)(int, int, Graphics) | Test of het opgegeven punt zich binnen dit Region-object bevindt wanneer dit wordt getekend met het opgegeven Graphics-object. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_13)(float, float, float, float) | Test of een deel van de opgegeven rechthoek zich binnen dit Region bevindt. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_9)(int, int, int, int) | Test of een deel van de opgegeven rechthoek zich binnen dit Region bevindt. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_14)(float, float, float, float, Graphics) | Test of een deel van de opgegeven rechthoek zich binnen dit Region bevindt wanneer deze wordt getekend met de opgegeven Graphics. |
| [IsVisible](../../aspose.drawing/region/isvisible/#isvisible_10)(int, int, int, int, Graphics) | Test of een deel van de opgegeven rechthoek zich binnen dit Region bevindt wanneer deze wordt getekend met de opgegeven Graphics. |
| [MakeEmpty](../../aspose.drawing/region/makeempty/)() | Initialiseert dit Region naar een lege binnenkant. |
| [MakeInfinite](../../aspose.drawing/region/makeinfinite/)() | Initialiseert dit Region-object naar een oneindige binnenkant. |
| [Transform](../../aspose.drawing/region/transform/)(Matrix) | Transformeert dit Region met de opgegeven Matrix. |
| [Translate](../../aspose.drawing/region/translate/#translate_1)(float, float) | Verschuift de coördinaten van dit Region met de opgegeven hoeveelheid. |
| [Translate](../../aspose.drawing/region/translate/#translate)(int, int) | Verschuift de coördinaten van dit Region met de opgegeven hoeveelheid. |
| [Union](../../aspose.drawing/region/union/#union)(GraphicsPath) | Bijwerkt dit Region naar de unie van zichzelf en de opgegeven GraphicsPath. |
| [Union](../../aspose.drawing/region/union/#union_1)(Rectangle) | Bijwerkt dit Region naar de unie van zichzelf en de opgegeven Rectangle-structuur. |
| [Union](../../aspose.drawing/region/union/#union_2)(RectangleF) | Bijwerkt dit Region naar de unie van zichzelf en de opgegeven RectangleF-structuur. |
| [Union](../../aspose.drawing/region/union/#union_3)(Region) | Bijwerkt dit Region naar de unie van zichzelf en de opgegeven Region. |
| [Xor](../../aspose.drawing/region/xor/#xor)(GraphicsPath) | Werk dit Region bij naar de unie min de intersectie van zichzelf met het opgegeven GraphicsPath. |
| [Xor](../../aspose.drawing/region/xor/#xor_1)(Rectangle) | Werk dit Region bij naar de unie min de intersectie van zichzelf met de opgegeven Rectangle-structuur. |
| [Xor](../../aspose.drawing/region/xor/#xor_2)(RectangleF) | Werk dit Region bij naar de unie min de intersectie van zichzelf met de opgegeven RectangleF-structuur. |
| [Xor](../../aspose.drawing/region/xor/#xor_3)(Region) | Werk dit Region bij naar de unie min de intersectie van zichzelf met het opgegeven Region. |

### Zie ook

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


