---
title: "GraphicsPath.AddCurve"
second_title: "Aspose.Drawing för .NET API-referens"
description: "GraphicsPath-metod. Lägger till en spline-kurva till den aktuella figuren. En kardinal spline-kurva används eftersom kurvan passerar genom varje punkt i arrayen."
type: docs
weight: 110
url: /sv/net/aspose.drawing.drawing2d/graphicspath/addcurve/
---
## AddCurve(Point[]) {#addcurve_3}

Lägger till en spline-kurva till den aktuella figuren. En kardinal spline-kurva används eftersom kurvan passerar genom varje punkt i arrayen.

```csharp
public void AddCurve(Point[] points)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| punkter | Point[] | En array av Point-strukturer som representerar de punkter som definierar kurvan. |

### Se även

* struct [Point](../../../aspose.drawing/point/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[]) {#addcurve}

Lägger till en spline-kurva till den aktuella figuren. En kardinal spline-kurva används eftersom kurvan passerar genom varje punkt i arrayen.

```csharp
public void AddCurve(PointF[] points)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| punkter | PointF[] | En array av PointF-strukturer som representerar de punkter som definierar kurvan. |

### Se även

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], float) {#addcurve_2}

Lägger till en spline-kurva till den aktuella figuren.

```csharp
public void AddCurve(PointF[] points, float tension)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| punkter | PointF[] | En array av PointF-strukturer som representerar de punkter som definierar kurvan. |
| spänning | Single | Ett värde som anger hur mycket kurvan böjer sig mellan kontrollpunkterna. Värden större än 1 ger oförutsägbara resultat. |

### Se även

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## AddCurve(PointF[], int, int, float) {#addcurve_1}

Lägger till en spline-kurva till den aktuella figuren.

```csharp
public void AddCurve(PointF[] points, int offset, int numberOfSegments, float tension)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| punkter | PointF[] | En array av PointF-strukturer som representerar de punkter som definierar kurvan. |
| offset | Int32 | Indexet för elementet i *points*-arrayen som används som den första punkten i kurvan. |
| numberOfSegments | Int32 | Antalet segment som används för att rita kurvan. Ett segment kan betraktas som en linje som förbinder två punkter. |
| spänning | Single | Ett värde som anger hur mycket kurvan böjer sig mellan kontrollpunkterna. Värden större än 1 ger oförutsägbara resultat. |

### Se även

* struct [PointF](../../../aspose.drawing/pointf/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


