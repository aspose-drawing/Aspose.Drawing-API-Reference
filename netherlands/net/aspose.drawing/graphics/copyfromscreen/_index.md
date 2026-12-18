---
title: "Graphics.CopyFromScreen"
second_title: "Aspose.Drawing voor .NET API-referentie"
description: "Graphics-methode. Voert een bitblock-overdracht uit van kleurgegevens die overeenkomen met een rechthoek van pixels van het scherm naar het tekenoppervlak van de Graphics."
type: docs
weight: 240
url: /nl/net/aspose.drawing/graphics/copyfromscreen/
---
## CopyFromScreen(Point, Point, Size) {#copyfromscreen}

Voert een bit‑block‑overdracht uit van kleurgegevens, overeenkomend met een rechthoek van pixels, van het scherm naar het tekenoppervlak van de Graphics.

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| upperLeftSource | Point | Het punt in de linkerbovenhoek van de bronrechthoek. |
| upperLeftDestination | Point | Het punt in de linkerbovenhoek van de bestemmingsrechthoek. |
| blockRegionSize | Size | De grootte van het gebied dat moet worden overgedragen. |

### Zie ook

* struct [Point](../../point/)
* struct [Size](../../size/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(int, int, int, int, Size, CopyPixelOperation) {#copyfromscreen_2}

Voert een bit‑block‑overdracht uit van kleurgegevens, overeenkomend met een rechthoek van pixels, van het scherm naar het tekenoppervlak van de Graphics.

```csharp
public void CopyFromScreen(int sourceX, int sourceY, int destinationX, int destinationY, 
    Size blockRegionSize, CopyPixelOperation copyPixelOperation)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| sourceX | Int32 | De x-coördinaat van het punt in de linkerbovenhoek van de bronrechthoek. |
| sourceY | Int32 | De y-coördinaat van het punt in de linkerbovenhoek van de bronrechthoek. |
| destinationX | Int32 | De x-coördinaat van het punt in de linkerbovenhoek van de bestemmingsrechthoek. |
| destinationY | Int32 | De y-coördinaat van het punt in de linkerbovenhoek van de bestemmingsrechthoek. |
| blockRegionSize | Size | De grootte van het gebied dat moet worden overgedragen. |
| copyPixelOperation | CopyPixelOperation | Een van de [`CopyPixelOperation`](../../copypixeloperation/) waarden. |

### Zie ook

* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(Point, Point, Size, CopyPixelOperation) {#copyfromscreen_1}

Voert een bit‑block‑overdracht uit van kleurgegevens, overeenkomend met een rechthoek van pixels, van het scherm naar het tekenoppervlak van de Graphics.

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize, 
    CopyPixelOperation copyPixelOperation)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| upperLeftSource | Point | Het punt in de linkerbovenhoek van de bronrechthoek. |
| upperLeftDestination | Point | Het punt in de linkerbovenhoek van de bestemmingsrechthoek. |
| blockRegionSize | Size | De grootte van het gebied dat moet worden overgedragen.. |
| copyPixelOperation | CopyPixelOperation | Een van de [`CopyPixelOperation`](../../copypixeloperation/) waarden. |

### Zie ook

* struct [Point](../../point/)
* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


