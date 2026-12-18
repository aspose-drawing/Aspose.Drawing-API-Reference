---
title: "GraphicsPath.Widen"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "GraphicsPath method. Aggiunge un contorno aggiuntivo al percorso."
type: docs
weight: 360
url: /it/net/aspose.drawing.drawing2d/graphicspath/widen/
---
## Widen(Pen) {#widen}

Aggiunge un contorno aggiuntivo al percorso.

```csharp
public void Widen(Pen pen)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| pen | Pen | Una Pen che specifica la larghezza tra il contorno originale del percorso e il nuovo contorno creato da questo metodo. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| NotImplementedException | Metodo non implementato. |

### Vedi anche

* class [Pen](../../../aspose.drawing/pen/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix) {#widen_1}

Aggiunge un contorno aggiuntivo al GraphicsPath.

```csharp
public void Widen(Pen pen, Matrix matrix)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| pen | Pen | Una Pen che specifica la larghezza tra il contorno originale del percorso e il nuovo contorno creato da questo metodo. |
| matrice | Matrix | Una Matrix che specifica una trasformazione da applicare al percorso prima dell'allargamento. |

### Vedi anche

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Widen(Pen, Matrix, float) {#widen_2}

Sostituisce questo GraphicsPath con curve che racchiudono l'area che viene riempita quando questo percorso è disegnato con la Pen specificata.

```csharp
public void Widen(Pen pen, Matrix matrix, float flatness)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| pen | Pen | Una Pen che specifica la larghezza tra il contorno originale del percorso e il nuovo contorno creato da questo metodo. |
| matrice | Matrix | Una Matrix che specifica una trasformazione da applicare al percorso prima dell'allargamento. |
| piattezza | Single | Un valore che specifica la piattezza per le curve. |

## Note

L'implementazione MS System.Drawing chiama Flatten() all'interno di Widen() o utilizza lo stesso algoritmo. L'implementazione Aspose.Drawing utilizza l'algoritmo Skia senza sostituire le curve con segmenti di linea. Ignora il parametro `flatness`.

### Vedi anche

* class [Pen](../../../aspose.drawing/pen/)
* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


