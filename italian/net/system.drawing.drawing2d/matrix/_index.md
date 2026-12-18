---
title: "Classe Matrix"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "System.Drawing.Drawing2D.Matrix class. Incapsula una matrice affine 3x3 che rappresenta una trasformazione geometrica. Questa classe non può essere ereditata"
type: docs
weight: 360
url: /it/net/system.drawing.drawing2d/matrix/
---
## Matrix class

Incapsula una matrice affine 3x3 che rappresenta una trasformazione geometrica. Questa classe non può essere ereditata.

```csharp
public sealed class Matrix : IDisposable
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Matrix](matrix/#constructor)() | Inizializza una nuova istanza della classe Matrix come matrice identità. |
| [Matrix](matrix/#constructor_2)(Rectangle, Point[]) | Inizializza una nuova istanza della classe `Matrix` alla trasformazione geometrica definita dal rettangolo specificato e dall'array di punti. |
| [Matrix](matrix/#constructor_3)(RectangleF, PointF[]) | Inizializza una nuova istanza della classe `Matrix` alla trasformazione geometrica definita dal rettangolo specificato e dall'array di punti. |
| [Matrix](matrix/#constructor_1)(float, float, float, float, float, float) | Inizializza una nuova istanza della classe Matrix con gli elementi specificati. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Elements](../../system.drawing.drawing2d/matrix/elements/) { get; } | Restituisce un array di valori a virgola mobile che rappresenta gli elementi di questa Matrix. |
| [IsIdentity](../../system.drawing.drawing2d/matrix/isidentity/) { get; } | Restituisce un valore che indica se questa Matrix è la matrice identità. |
| [IsInvertible](../../system.drawing.drawing2d/matrix/isinvertible/) { get; } | Restituisce un valore che indica se questa Matrix è invertibile. |
| [OffsetX](../../system.drawing.drawing2d/matrix/offsetx/) { get; } | Restituisce il valore di traslazione x (il valore dx, o l'elemento nella terza riga e prima colonna) di questa Matrix. |
| [OffsetY](../../system.drawing.drawing2d/matrix/offsety/) { get; } | Restituisce il valore di traslazione y (il valore `dy`, o l'elemento nella terza riga e seconda colonna) di questa Matrix. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Clone](../../system.drawing.drawing2d/matrix/clone/)() | Crea una copia esatta di questa Matrix. |
| [Dispose](../../system.drawing.drawing2d/matrix/dispose/)() | Rilascia tutte le risorse utilizzate da questa Matrix. |
| [Invert](../../system.drawing.drawing2d/matrix/invert/)() | Inverte questa Matrix, se è invertibile. |
| [Multiply](../../system.drawing.drawing2d/matrix/multiply/#multiply)(Matrix) | Moltiplica questa Matrix per la matrice specificata nel parametro *matrix*, anteponendo la Matrix specificata. |
| [Multiply](../../system.drawing.drawing2d/matrix/multiply/#multiply_1)(Matrix, MatrixOrder) | Moltiplica questa Matrix per la matrice specificata nel parametro *matrix*, e nell'ordine specificato nel parametro *order*. |
| [Reset](../../system.drawing.drawing2d/matrix/reset/)() | Reimposta questa Matrix per avere gli elementi della matrice identità. |
| [Rotate](../../system.drawing.drawing2d/matrix/rotate/#rotate)(float) | Anteponi a questa Matrix una rotazione in senso orario, attorno all'origine e di un angolo specificato. |
| [Rotate](../../system.drawing.drawing2d/matrix/rotate/#rotate_1)(float, MatrixOrder) | Applica una rotazione in senso orario di un valore specificato nel parametro angolo, attorno all'origine (coordinate x e y zero) per questa Matrix. |
| [RotateAt](../../system.drawing.drawing2d/matrix/rotateat/#rotateat)(float, PointF) | Applica una rotazione in senso orario a questa Matrix attorno al punto specificato nel parametro point, e pre‑pendendo la rotazione. |
| [RotateAt](../../system.drawing.drawing2d/matrix/rotateat/#rotateat_1)(float, PointF, MatrixOrder) | Applica una rotazione in senso orario attorno al punto specificato a questa Matrix nell'ordine specificato. |
| [Scale](../../system.drawing.drawing2d/matrix/scale/#scale)(float, float) | Applica il vettore di scala specificato a questa Matrix pre‑pendendo il vettore di scala. |
| [Scale](../../system.drawing.drawing2d/matrix/scale/#scale_1)(float, float, MatrixOrder) | Applica il vettore di scala specificato (scaleX e scaleY) a questa Matrix usando l'ordine specificato. |
| [Shear](../../system.drawing.drawing2d/matrix/shear/#shear)(float, float) | Applica il vettore di taglio specificato a questa Matrix pre‑pendendo la trasformazione di taglio. |
| [Shear](../../system.drawing.drawing2d/matrix/shear/#shear_1)(float, float, MatrixOrder) | Applica il vettore di taglio specificato a questa Matrix nell'ordine specificato. |
| [TransformPoints](../../system.drawing.drawing2d/matrix/transformpoints/#transformpoints)(PointF[]) | Applica la trasformazione geometrica rappresentata da questa Matrix a un array specificato di punti. |
| [TransformPoints](../../system.drawing.drawing2d/matrix/transformpoints/#transformpoints_1)(Point[]) | Applica la trasformazione geometrica rappresentata da questa Matrix a un array specificato di punti. |
| [TransformVectors](../../system.drawing.drawing2d/matrix/transformvectors/)(PointF[]) | Moltiplica ogni vettore in un array per la matrix. Gli elementi di traslazione di questa matrix (terza riga) sono ignorati. |
| [Translate](../../system.drawing.drawing2d/matrix/translate/#translate)(float, float) | Applica il vettore di traslazione specificato (offsetX e offsetY) a questa Matrix pre‑pendendo il vettore di traslazione. |
| [Translate](../../system.drawing.drawing2d/matrix/translate/#translate_1)(float, float, MatrixOrder) | Applica il vettore di traslazione specificato a questa Matrix nell'ordine specificato. |

### Vedi anche

* namespace [System.Drawing.Drawing2D](../../system.drawing.drawing2d/)
* assembly [Aspose.Drawing](../../)


