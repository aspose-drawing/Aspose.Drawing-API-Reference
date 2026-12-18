---
title: "GraphicsPath.Widen"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Método GraphicsPath. Añade un contorno adicional a la ruta."
type: docs
weight: 360
url: /es/net/aspose.drawing.drawing2d/graphicspath/widen/
---
## Widen(Pen) {#widen}

Añade un contorno adicional a la ruta.

```csharp
public void Widen(Pen pen)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| pen | Pen | Un Pen que especifica el ancho entre el contorno original de la ruta y el nuevo contorno que crea este método. |

### Excepciones

| excepción | condición |
| --- | --- |
| NotImplementedException | Método no implementado. |

### Ver también

* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix) {#widen_1}

Añade un contorno adicional al GraphicsPath.

```csharp
public void Widen(Pen pen, Matrix matrix)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| pen | Pen | Un Pen que especifica el ancho entre el contorno original de la ruta y el nuevo contorno que crea este método. |
| matriz | Matrix | Una matriz que especifica una transformación para aplicar a la ruta antes de ensancharla. |

### Ver también

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix, float) {#widen_2}

Reemplaza este GraphicsPath con curvas que encierran el área que se rellena cuando esta ruta se dibuja con la pen especificada.

```csharp
public void Widen(Pen pen, Matrix matrix, float flatness)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| pen | Pen | Un Pen que especifica el ancho entre el contorno original de la ruta y el nuevo contorno que crea este método. |
| matriz | Matrix | Una matriz que especifica una transformación para aplicar a la ruta antes de ensancharla. |
| flatness | Single | Un valor que especifica la flatness para curvas. |

## Observaciones

La implementación de MS System.Drawing llama a Flatten() dentro de Widen() o usa el mismo algoritmo. La implementación de Aspose.Drawing utiliza el algoritmo Skia sin reemplazar las curvas por segmentos de línea. Ignora el parámetro `flatness`.

### Ver también

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


