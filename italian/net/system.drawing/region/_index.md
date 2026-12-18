---
title: "Classe Region"
second_title: "Riferimento API di Aspose.Drawing per .NET"
description: "Classe System.Drawing.Region. Descrive l'interno di una forma grafica composta da rettangoli e percorsi. Questa classe non può essere ereditata"
type: docs
weight: 1020
url: /it/net/system.drawing/region/
---
## Region class

Descrive l'interno di una forma grafica composta da rettangoli e percorsi. Questa classe non può essere ereditata.

```csharp
public sealed class Region : IDisposable
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Region](region/#constructor)() | Inizializza una nuova istanza della classe `Region`. |
| [Region](region/#constructor_1)(GraphicsPath) | Inizializza una nuova istanza della classe `Region` con il GraphicsPath specificato. |
| [Region](region/#constructor_3)(Rectangle) | Inizializza una nuova istanza della classe `Region` dalla struttura Rectangle specificata. |
| [Region](region/#constructor_4)(RectangleF) | Inizializza una nuova istanza della classe `Region` dalla struttura RectangleF specificata. |
| [Region](region/#constructor_2)(RegionData) | Inizializza una nuova istanza della classe `Region` dai dati specificati. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Clone](../../system.drawing/region/clone/)() | Crea una copia esatta di questa Region. |
| [Complement](../../system.drawing/region/complement/#complement)(GraphicsPath) | Aggiorna questa Region per contenere la porzione del GraphicsPath specificato che non interseca questa Region. |
| [Complement](../../system.drawing/region/complement/#complement_1)(Rectangle) | Aggiorna questa Region per contenere la porzione della struttura Rectangle specificata che non interseca questa Region. |
| [Complement](../../system.drawing/region/complement/#complement_2)(RectangleF) | Aggiorna questa Region per contenere la porzione della struttura RectangleF specificata che non interseca questa Region. |
| [Complement](../../system.drawing/region/complement/#complement_3)(Region) | Aggiorna questa Region per contenere la porzione della Region specificata che non interseca questa Region. |
| [Dispose](../../system.drawing/region/dispose/)() | Rilascia tutte le risorse utilizzate da questa Region. |
| [Equals](../../system.drawing/region/equals/#equals)(Region, Graphics) | Verifica se la Region specificata è identica a questa Region sulla superficie di disegno specificata. |
| [Exclude](../../system.drawing/region/exclude/#exclude)(GraphicsPath) | Aggiorna questa Region per contenere solo la porzione del suo interno che non interseca il GraphicsPath specificato. |
| [Exclude](../../system.drawing/region/exclude/#exclude_1)(Rectangle) | Aggiorna questa Region per contenere solo la parte del suo interno che non interseca la struttura Rectangle specificata. |
| [Exclude](../../system.drawing/region/exclude/#exclude_2)(RectangleF) | Aggiorna questa Region per contenere solo la parte del suo interno che non interseca la struttura RectangleF specificata. |
| [Exclude](../../system.drawing/region/exclude/#exclude_3)(Region) | Aggiorna questa Region per contenere solo la parte del suo interno che non interseca la Region specificata. |
| [GetBounds](../../system.drawing/region/getbounds/)(Graphics) | Ottiene una struttura RectangleF che rappresenta un rettangolo che delimita questa Region sulla superficie di disegno di un oggetto Graphics. |
| [GetRegionData](../../system.drawing/region/getregiondata/)() | Restituisce un RegionData che rappresenta le informazioni che descrivono questa Region. |
| [GetRegionScans](../../system.drawing/region/getregionscans/)(Matrix) | Restituisce un array di strutture RectangleF che approssimano questa Region dopo l'applicazione della trasformazione matriciale specificata. |
| [Intersect](../../system.drawing/region/intersect/#intersect)(GraphicsPath) | Aggiorna questa Region all'intersezione di sé stessa con il GraphicsPath specificato. |
| [Intersect](../../system.drawing/region/intersect/#intersect_1)(Rectangle) | Aggiorna questa Region all'intersezione di sé stessa con la struttura Rectangle specificata. |
| [Intersect](../../system.drawing/region/intersect/#intersect_2)(RectangleF) | Aggiorna questa Region all'intersezione di sé stessa con la struttura RectangleF specificata. |
| [Intersect](../../system.drawing/region/intersect/#intersect_3)(Region) | Aggiorna questa Region all'intersezione di sé stessa con la Region specificata. |
| [IsEmpty](../../system.drawing/region/isempty/)(Graphics) | Verifica se questa Region ha un interno vuoto sulla superficie di disegno specificata. |
| [IsInfinite](../../system.drawing/region/isinfinite/)(Graphics) | Verifica se questa Region ha un interno infinito sulla superficie di disegno specificata. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_7)(Point) | Verifica se la struttura Point specificata è contenuta all'interno di questa Region. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_9)(PointF) | Verifica se la struttura PointF specificata è contenuta all'interno di questa Region. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_11)(Rectangle) | Verifica se qualche parte della struttura Rectangle specificata è contenuta all'interno di questa Region. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_13)(RectangleF) | Verifica se qualche parte della struttura RectangleF specificata è contenuta all'interno di questa Region. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_3)(float, float) | Verifica se il punto specificato è contenuto all'interno di questa Region. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_8)(Point, Graphics) | Verifica se la struttura Point specificata è contenuta in questa Region quando viene disegnata usando il Graphics specificato. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_10)(PointF, Graphics) | Verifica se la struttura PointF specificata è contenuta in questa Region quando viene disegnata usando il Graphics specificato. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_12)(Rectangle, Graphics) | Verifica se qualche parte della struttura Rectangle specificata è contenuta in questa Region quando viene disegnata usando il Graphics specificato. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_14)(RectangleF, Graphics) | Verifica se qualche parte della struttura RectangleF specificata è contenuta in questa Region quando viene disegnata usando il Graphics specificato. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_6)(float, float, Graphics) | Verifica se il punto specificato è contenuto in questa Region quando viene disegnata usando il Graphics specificato. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_2)(int, int, Graphics) | Verifica se il punto specificato è contenuto in questo oggetto Region quando viene disegnato usando l'oggetto Graphics specificato. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_4)(float, float, float, float) | Verifica se qualche parte del rettangolo specificato è contenuta in questa Region. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible)(int, int, int, int) | Verifica se qualche parte del rettangolo specificato è contenuta in questa Region. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_5)(float, float, float, float, Graphics) | Verifica se qualche parte del rettangolo specificato è contenuta in questa Region quando viene disegnata usando il Graphics specificato. |
| [IsVisible](../../system.drawing/region/isvisible/#isvisible_1)(int, int, int, int, Graphics) | Verifica se qualche parte del rettangolo specificato è contenuta in questa Region quando viene disegnata usando il Graphics specificato. |
| [MakeEmpty](../../system.drawing/region/makeempty/)() | Inizializza questa Region a un interno vuoto. |
| [MakeInfinite](../../system.drawing/region/makeinfinite/)() | Inizializza questo oggetto Region a un interno infinito. |
| [Transform](../../system.drawing/region/transform/)(Matrix) | Trasforma questa Region con la Matrix specificata. |
| [Translate](../../system.drawing/region/translate/#translate_1)(float, float) | Sposta le coordinate di questa Region dell'importo specificato. |
| [Translate](../../system.drawing/region/translate/#translate)(int, int) | Sposta le coordinate di questa Region dell'importo specificato. |
| [Union](../../system.drawing/region/union/#union)(GraphicsPath) | Aggiorna questa Region all'unione di sé stessa e del GraphicsPath specificato. |
| [Union](../../system.drawing/region/union/#union_1)(Rectangle) | Aggiorna questa Region all'unione di sé stessa e della struttura Rectangle specificata. |
| [Union](../../system.drawing/region/union/#union_2)(RectangleF) | Aggiorna questa Region all'unione di sé stessa e della struttura RectangleF specificata. |
| [Union](../../system.drawing/region/union/#union_3)(Region) | Aggiorna questa Region all'unione di sé stessa e della Region specificata. |
| [Xor](../../system.drawing/region/xor/#xor)(GraphicsPath) | Aggiorna questa Region all'unione meno l'intersezione di sé stessa con il GraphicsPath specificato. |
| [Xor](../../system.drawing/region/xor/#xor_1)(Rectangle) | Aggiorna questa Region all'unione meno l'intersezione di sé stessa con la struttura Rectangle specificata. |
| [Xor](../../system.drawing/region/xor/#xor_2)(RectangleF) | Aggiorna questa Region all'unione meno l'intersezione di sé stessa con la struttura RectangleF specificata. |
| [Xor](../../system.drawing/region/xor/#xor_3)(Region) | Aggiorna questa Region all'unione meno l'intersezione di sé stessa con la Region specificata. |

### Vedi anche

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


