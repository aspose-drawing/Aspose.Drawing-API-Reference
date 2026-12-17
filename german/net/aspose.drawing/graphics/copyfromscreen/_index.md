---
title: "Graphics.CopyFromScreen"
second_title: "Aspose.Drawing für .NET API-Referenz"
description: "Graphics-Methode. Führt einen Bitblock-Transfer von Farbdaten, die einem Rechteck von Pixeln entsprechen, vom Bildschirm zur Zeichenfläche des Graphics durch."
type: docs
weight: 240
url: /de/net/aspose.drawing/graphics/copyfromscreen/
---
## CopyFromScreen(Point, Point, Size) {#copyfromscreen}

Führt einen Bit‑Block‑Transfer von Farbdaten, der einem Rechteck von Pixeln entspricht, vom Bildschirm zur Zeichenfläche des Graphics durch.

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| upperLeftSource | Point | Der Punkt in der oberen linken Ecke des Quellrechtecks. |
| upperLeftDestination | Point | Der Punkt in der oberen linken Ecke des Zielrechtecks. |
| blockRegionSize | Size | Die Größe des zu übertragenden Bereichs. |

### Siehe auch

* struct [Point](../../point/)
* struct [Size](../../size/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(int, int, int, int, Size, CopyPixelOperation) {#copyfromscreen_2}

Führt einen Bit‑Block‑Transfer der Farbdaten, der einem Rechteck von Pixeln entspricht, vom Bildschirm zur Zeichenfläche des Graphics durch.

```csharp
public void CopyFromScreen(int sourceX, int sourceY, int destinationX, int destinationY, 
    Size blockRegionSize, CopyPixelOperation copyPixelOperation)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceX | Int32 | Die x‑Koordinate des Punktes in der oberen linken Ecke des Quellrechtecks. |
| sourceY | Int32 | Die y‑Koordinate des Punktes in der oberen linken Ecke des Quellrechtecks. |
| destinationX | Int32 | Die x‑Koordinate des Punktes in der oberen linken Ecke des Zielrechtecks. |
| destinationY | Int32 | Die y‑Koordinate des Punktes in der oberen linken Ecke des Zielrechtecks. |
| blockRegionSize | Size | Die Größe des zu übertragenden Bereichs. |
| copyPixelOperation | CopyPixelOperation | Einer der [`CopyPixelOperation`](../../copypixeloperation/) Werte. |

### Siehe auch

* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(Point, Point, Size, CopyPixelOperation) {#copyfromscreen_1}

Führt einen Bit‑Block‑Transfer von Farbdaten, der einem Rechteck von Pixeln entspricht, vom Bildschirm zur Zeichenfläche des Graphics durch.

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize, 
    CopyPixelOperation copyPixelOperation)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| upperLeftSource | Point | Der Punkt in der oberen linken Ecke des Quellrechtecks. |
| upperLeftDestination | Point | Der Punkt in der oberen linken Ecke des Zielrechtecks. |
| blockRegionSize | Size | Die Größe des zu übertragenden Bereichs.. |
| copyPixelOperation | CopyPixelOperation | ne der [`CopyPixelOperation`](../../copypixeloperation/) Werte. |

### Siehe auch

* struct [Point](../../point/)
* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


