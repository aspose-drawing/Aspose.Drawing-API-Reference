---
title: "Graphics.CopyFromScreen"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Metodo Graphics. Esegue un trasferimento bitblock dei dati di colore corrispondenti a un rettangolo di pixel dallo schermo alla superficie di disegno del Graphics"
type: docs
weight: 240
url: /it/net/aspose.drawing/graphics/copyfromscreen/
---
## CopyFromScreen(Point, Point, Size) {#copyfromscreen}

Esegue un trasferimento bit‑block dei dati di colore, corrispondente a un rettangolo di pixel, dallo schermo alla superficie di disegno del Graphics.

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| upperLeftSource | Point | Il punto nell'angolo in alto a sinistra del rettangolo di origine. |
| upperLeftDestination | Point | Il punto nell'angolo in alto a sinistra del rettangolo di destinazione. |
| blockRegionSize | Size | La dimensione dell'area da trasferire. |

### Vedi anche

* struct [Point](../../point/)
* struct [Size](../../size/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(int, int, int, int, Size, CopyPixelOperation) {#copyfromscreen_2}

Esegue un trasferimento bit‑block dei dati di colore, corrispondente a un rettangolo di pixel, dallo schermo alla superficie di disegno del Graphics.

```csharp
public void CopyFromScreen(int sourceX, int sourceY, int destinationX, int destinationY, 
    Size blockRegionSize, CopyPixelOperation copyPixelOperation)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| sourceX | Int32 | La coordinata x del punto nell'angolo in alto a sinistra del rettangolo di origine. |
| sourceY | Int32 | La coordinata y del punto nell'angolo in alto a sinistra del rettangolo di origine. |
| destinationX | Int32 | La coordinata x del punto nell'angolo in alto a sinistra del rettangolo di destinazione. |
| destinationY | Int32 | La coordinata y del punto nell'angolo in alto a sinistra del rettangolo di destinazione. |
| blockRegionSize | Size | La dimensione dell'area da trasferire. |
| copyPixelOperation | CopyPixelOperation | Uno dei valori di [`CopyPixelOperation`](../../copypixeloperation/). |

### Vedi anche

* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(Point, Point, Size, CopyPixelOperation) {#copyfromscreen_1}

Esegue un trasferimento bit‑block dei dati di colore, corrispondente a un rettangolo di pixel, dallo schermo alla superficie di disegno del Graphics.

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize, 
    CopyPixelOperation copyPixelOperation)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| upperLeftSource | Point | Il punto nell'angolo in alto a sinistra del rettangolo di origine. |
| upperLeftDestination | Point | Il punto nell'angolo in alto a sinistra del rettangolo di destinazione. |
| blockRegionSize | Size | La dimensione dell'area da trasferire.. |
| copyPixelOperation | CopyPixelOperation | ne di [`CopyPixelOperation`](../../copypixeloperation/) valori. |

### Vedi anche

* struct [Point](../../point/)
* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


