---
title: "Matrix.Matrix"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Matrix‑konstruktor. Initierar en ny instans av Matrix‑klassen som identitetsmatrisen."
type: docs
weight: 10
url: /sv/net/system.drawing.drawing2d/matrix/matrix/
---
## Matrix() {#constructor}

Initierar en ny instans av Matrix-klassen som identitetsmatris.

```csharp
public Matrix()
```

### Se även

* class [Matrix](../)
* namespace [System.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing](../../../)

---

## Matrix(float, float, float, float, float, float) {#constructor_1}

Initierar en ny instans av Matrix-klassen med de angivna elementen.

```csharp
public Matrix(float m11, float m12, float m21, float m22, float dx, float dy)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| m11 | Single | Värdet i den första raden och första kolumnen i den nya Matrix. |
| m12 | Single | Värdet i den första raden och andra kolumnen i den nya Matrix. |
| m21 | Single | Värdet i den andra raden och första kolumnen i den nya matrisen. |
| m22 | Single | Värdet i den andra raden och andra kolumnen i den nya matrisen. |
| dx | Single | Värdet i den tredje raden och första kolumnen i den nya matrisen. |
| dy | Single | Värdet i den tredje raden och andra kolumnen i den nya matrisen. |

### Se även

* class [Matrix](../)
* namespace [System.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing](../../../)

---

## Matrix(Rectangle, Point[]) {#constructor_2}

Initierar en ny instans av [`Matrix`](../)-klassen till den geometriska transformation som definieras av den angivna rektangeln och arrayen av punkter.

```csharp
public Matrix(Rectangle rect, Point[] plgpts)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| rect | Rectangle | En Rectangle‑struktur som representerar den rektangel som ska transformeras. |
| plgpts | Point[] | En array med tre Point‑strukturer som representerar punkterna i ett parallellogram till vilket den övre vänstra, övre högra och nedre vänstra hörnet av rektangeln ska transformeras. Det nedre högra hörnet av parallellogrammet är underförstått av de första tre hörnen. |

### Se även

* struct [Rectangle](../../../system.drawing/rectangle/)
* struct [Point](../../../system.drawing/point/)
* class [Matrix](../)
* namespace [System.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing](../../../)

---

## Matrix(RectangleF, PointF[]) {#constructor_3}

Initierar en ny instans av [`Matrix`](../)-klassen till den geometriska transformation som definieras av den angivna rektangeln och arrayen av punkter.

```csharp
public Matrix(RectangleF rect, PointF[] plgpts)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| rect | RectangleF | En RectangleF‑struktur som representerar den rektangel som ska transformeras. |
| plgpts | PointF[] | En array med tre PointF‑strukturer som representerar punkterna i ett parallellogram till vilket den övre vänstra, övre högra och nedre vänstra hörnet av rektangeln ska transformeras. Det nedre högra hörnet av parallellogrammet är underförstått av de första tre hörnen. |

### Se även

* struct [RectangleF](../../../system.drawing/rectanglef/)
* struct [PointF](../../../system.drawing/pointf/)
* class [Matrix](../)
* namespace [System.Drawing.Drawing2D](../../matrix/)
* assembly [Aspose.Drawing](../../../)


