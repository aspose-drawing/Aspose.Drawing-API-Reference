---
title: "Graphics.SetClip"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Graphics-methode. Stelt de knipregio van deze Graphics in op de Clip-eigenschap van de opgegeven Graphics."
type: docs
weight: 710
url: /nl/net/system.drawing/graphics/setclip/
---
## SetClip(Graphics) {#setclip_2}

Stelt de knipregio van deze [`Graphics`](../) in op de Clip-eigenschap van de opgegeven [`Graphics`](../)

```csharp
public void SetClip(Graphics g)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| g | Graphics | De [`Graphics`](../) - om de Clip-eigenschap te leveren. |

### Zie ook

* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## SetClip(Graphics, CombineMode) {#setclip_3}

Stelt de knipregio van deze [`Graphics`](../) in op het resultaat van de opgegeven combineeroperatie van de huidige knipregio en de Clip-eigenschap van de opgegeven [`Graphics`](../).

```csharp
public void SetClip(Graphics g, CombineMode combineMode)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| g | Graphics | De [`Graphics`](../) die de te combineren knipregio specificeert. |
| combineMode | CombineMode | Het lid van de [`CombineMode`](../../../system.drawing.drawing2d/combinemode/) enumeratie dat de te gebruiken combineeroperatie specificeert. |

### Zie ook

* enum [CombineMode](../../../system.drawing.drawing2d/combinemode/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## SetClip(Rectangle) {#setclip_4}

Stelt de knipregio van deze [`Graphics`](../) in op het resultaat van de opgegeven bewerking die de huidige knipregio combineert met het rechthoek dat wordt gespecificeerd door een [`Rectangle`](../../rectangle/) structuur.

```csharp
public void SetClip(Rectangle rect)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| rect | Rectangle | De [`Rectangle`](../../rectangle/) structuur om te combineren. |

### Zie ook

* struct [Rectangle](../../rectangle/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## SetClip(Rectangle, CombineMode) {#setclip_5}

Stelt de knipregio van deze [`Graphics`](../) in op het resultaat van de opgegeven bewerking die de huidige knipregio combineert met het rechthoek dat wordt gespecificeerd door een [`Rectangle`](../../rectangle/) structuur.

```csharp
public void SetClip(Rectangle rect, CombineMode combineMode)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| rect | Rectangle | De [`Rectangle`](../../rectangle/) structuur om te combineren. |
| combineMode | CombineMode | Het Lid van de [`CombineMode`](../../../system.drawing.drawing2d/combinemode/) enumeratie dat de te gebruiken combineeroperatie specificeert. |

### Zie ook

* struct [Rectangle](../../rectangle/)
* enum [CombineMode](../../../system.drawing.drawing2d/combinemode/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## SetClip(RectangleF) {#setclip_6}

Stelt de knipregio van deze [`Graphics`](../) in op het resultaat van de opgegeven bewerking die de huidige knipregio combineert met het rechthoek dat wordt gespecificeerd door een [`RectangleF`](../../rectanglef/) structuur.

```csharp
public void SetClip(RectangleF rect)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| rect | RectangleF | De [`RectangleF`](../../rectanglef/) structuur om te combineren. |

### Zie ook

* struct [RectangleF](../../rectanglef/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## SetClip(RectangleF, CombineMode) {#setclip_7}

Stelt de knipregio van deze [`Graphics`](../) in op het resultaat van de opgegeven bewerking die de huidige knipregio combineert met het rechthoek dat wordt gespecificeerd door een [`RectangleF`](../../rectanglef/) structuur.

```csharp
public void SetClip(RectangleF rect, CombineMode combineMode)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| rect | RectangleF | De [`Rectangle`](../../rectangle/) structuur om te combineren. |
| combineMode | CombineMode | De combineermodus. |

### Zie ook

* struct [RectangleF](../../rectanglef/)
* enum [CombineMode](../../../system.drawing.drawing2d/combinemode/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## SetClip(GraphicsPath) {#setclip}

Stelt het knipgebied van deze [`Graphics`](../) in op het opgegeven [`GraphicsPath`](../../../system.drawing.drawing2d/graphicspath/) .

```csharp
public void SetClip(GraphicsPath path)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| path | GraphicsPath | De [`GraphicsPath`](../../../system.drawing.drawing2d/graphicspath/) die het nieuwe knipgebied vertegenwoordigt. |

### Zie ook

* class [GraphicsPath](../../../system.drawing.drawing2d/graphicspath/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## SetClip(GraphicsPath, CombineMode) {#setclip_1}

Stelt het knipgebied van deze [`Graphics`](../) in op het resultaat van de opgegeven bewerking die het huidige knipgebied combineert met het opgegeven [`GraphicsPath`](../../../system.drawing.drawing2d/graphicspath/).

```csharp
public void SetClip(GraphicsPath path, CombineMode combineMode)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| path | GraphicsPath | De [`GraphicsPath`](../../../system.drawing.drawing2d/graphicspath/) om te combineren.. |
| combineMode | CombineMode | Het lid van de [`CombineMode`](../../../system.drawing.drawing2d/combinemode/) enumeratie dat de te gebruiken combineerbewerking specificeert.. |

### Zie ook

* class [GraphicsPath](../../../system.drawing.drawing2d/graphicspath/)
* enum [CombineMode](../../../system.drawing.drawing2d/combinemode/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)

---

## SetClip(Region, CombineMode) {#setclip_8}

Stelt de clipregio van deze Graphics in op het resultaat van de opgegeven bewerking die de huidige clipregio combineert met de opgegeven Region.

```csharp
public void SetClip(Region region, CombineMode combineMode)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| regio | Region | Regio om te combineren. |
| combineMode | CombineMode | Lid van de CombineMode-enumeratie dat de te gebruiken combineerbewerking specificeert. |

### Zie ook

* class [Region](../../region/)
* enum [CombineMode](../../../system.drawing.drawing2d/combinemode/)
* class [Graphics](../)
* namespace [System.Drawing](../../graphics/)
* assembly [Aspose.Drawing](../../../)


