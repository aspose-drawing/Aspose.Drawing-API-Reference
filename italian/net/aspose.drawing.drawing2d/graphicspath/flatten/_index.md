---
title: "GraphicsPath.Flatten"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Metodo GraphicsPath. Converte ogni curva in questo percorso in una sequenza di segmenti di linea collegati"
type: docs
weight: 250
url: /it/net/aspose.drawing.drawing2d/graphicspath/flatten/
---
## Flatten() {#flatten}

Converte ogni curva in questo percorso in una sequenza di segmenti di linea connessi.

```csharp
public void Flatten()
```

### Vedi anche

* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix) {#flatten_1}

Applica la trasformazione specificata e poi converte ogni curva in questo GraphicsPath.

```csharp
public void Flatten(Matrix matrix)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| matrice | Matrix | Una Matrix con cui trasformare questo GraphicsPath prima di appiattire. |

### Vedi anche

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Flatten(Matrix, float) {#flatten_2}

Converte ogni curva in questo GraphicsPath in una sequenza di segmenti di linea connessi.

```csharp
public void Flatten(Matrix matrix, float flatness)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| matrice | Matrix | Una Matrix con cui trasformare questo GraphicsPath prima di appiattire. |
| piattezza | Single | Specifica l'errore massimo consentito tra la curva e la sua approssimazione appiattita. Un valore di 0.25 è quello predefinito. Ridurre il valore di appiattimento aumenterà il numero di segmenti di linea nell'approssimazione. |

### Vedi anche

* class [Matrix](../../matrix/)
* class [GraphicsPath](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspath/)
* assembly [Aspose.Drawing.Common](../../../)


