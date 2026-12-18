---
title: "GraphicsPath.Flatten"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Método GraphicsPath. Convierte cada curva en esta ruta en una secuencia de segmentos de línea conectados"
type: docs
weight: 250
url: /es/net/aspose.drawing.drawing2d/graphicspath/flatten/
---
## Flatten() {#flatten}

Convierte cada curva en esta ruta en una secuencia de segmentos de línea conectados.

```csharp
public void Flatten()
```

### Ver también

* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix) {#flatten_1}

Aplica la transformación especificada y luego convierte cada curva en este GraphicsPath.

```csharp
public void Flatten(Matrix matrix)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| matriz | Matrix | Una Matrix mediante la cual transformar este GraphicsPath antes de aplanarlo. |

### Ver también

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix, float) {#flatten_2}

Convierte cada curva en este GraphicsPath en una secuencia de segmentos de línea conectados.

```csharp
public void Flatten(Matrix matrix, float flatness)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| matriz | Matrix | Una Matrix mediante la cual transformar este GraphicsPath antes de aplanarlo. |
| flatness | Single | Especifica el error máximo permitido entre la curva y su aproximación aplanada. Un valor de 0.25 es el predeterminado. Reducir el valor de planitud aumentará la cantidad de segmentos de línea en la aproximación. |

### Ver también

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


