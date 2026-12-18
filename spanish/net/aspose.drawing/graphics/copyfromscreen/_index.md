---
title: "Graphics.CopyFromScreen"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Método Graphics. Realiza una transferencia de bloque de bits de datos de color correspondientes a un rectángulo de píxeles desde la pantalla a la superficie de dibujo del Graphics"
type: docs
weight: 240
url: /es/net/aspose.drawing/graphics/copyfromscreen/
---
## CopyFromScreen(Point, Point, Size) {#copyfromscreen}

Realiza una transferencia de bloque de bits de datos de color, correspondiente a un rectángulo de píxeles, desde la pantalla a la superficie de dibujo del Graphics.

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| upperLeftSource | Point | El punto en la esquina superior izquierda del rectángulo de origen. |
| upperLeftDestination | Point | El punto en la esquina superior izquierda del rectángulo de destino. |
| blockRegionSize | Size | El tamaño del área a transferir. |

### Ver también

* struct [Point](../../point/)
* struct [Size](../../size/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(int, int, int, int, Size, CopyPixelOperation) {#copyfromscreen_2}

Realiza una transferencia de bloque de bits de los datos de color, correspondiente a un rectángulo de píxeles, desde la pantalla a la superficie de dibujo del Graphics.

```csharp
public void CopyFromScreen(int sourceX, int sourceY, int destinationX, int destinationY, 
    Size blockRegionSize, CopyPixelOperation copyPixelOperation)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| sourceX | Int32 | La coordenada x del punto en la esquina superior izquierda del rectángulo de origen. |
| sourceY | Int32 | La coordenada y del punto en la esquina superior izquierda del rectángulo de origen. |
| destinationX | Int32 | La coordenada x del punto en la esquina superior izquierda del rectángulo de destino. |
| destinationY | Int32 | La coordenada y del punto en la esquina superior izquierda del rectángulo de destino. |
| blockRegionSize | Size | El tamaño del área a transferir. |
| copyPixelOperation | CopyPixelOperation | Uno de los valores de [`CopyPixelOperation`](../../copypixeloperation/). |

### Ver también

* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(Point, Point, Size, CopyPixelOperation) {#copyfromscreen_1}

Realiza una transferencia de bloque de bits de datos de color, correspondiente a un rectángulo de píxeles, desde la pantalla a la superficie de dibujo del Graphics.

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize, 
    CopyPixelOperation copyPixelOperation)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| upperLeftSource | Point | El punto en la esquina superior izquierda del rectángulo de origen. |
| upperLeftDestination | Point | El punto en la esquina superior izquierda del rectángulo de destino. |
| blockRegionSize | Size | El tamaño del área a transferir.. |
| copyPixelOperation | CopyPixelOperation | Uno de los valores de [`CopyPixelOperation`](../../copypixeloperation/). |

### Ver también

* struct [Point](../../point/)
* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


