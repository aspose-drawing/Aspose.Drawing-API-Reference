---
title: "Graphics.CopyFromScreen"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Méthode Graphics. Effectue un transfert de bloc de bits des données couleur correspondant à un rectangle de pixels de l'écran vers la surface de dessin du Graphics"
type: docs
weight: 240
url: /fr/net/aspose.drawing/graphics/copyfromscreen/
---
## CopyFromScreen(Point, Point, Size) {#copyfromscreen}

Effectue un transfert de blocs de bits des données de couleur, correspondant à un rectangle de pixels, de l'écran vers la surface de dessin du Graphics.

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| upperLeftSource | Point | Le point au coin supérieur gauche du rectangle source. |
| upperLeftDestination | Point | Le point au coin supérieur gauche du rectangle de destination. |
| blockRegionSize | Size | La taille de la zone à transférer. |

### Voir aussi

* struct [Point](../../point/)
* struct [Size](../../size/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(int, int, int, int, Size, CopyPixelOperation) {#copyfromscreen_2}

Effectue un transfert de blocs de bits des données de couleur, correspondant à un rectangle de pixels, de l'écran vers la surface de dessin du Graphics.

```csharp
public void CopyFromScreen(int sourceX, int sourceY, int destinationX, int destinationY, 
    Size blockRegionSize, CopyPixelOperation copyPixelOperation)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| sourceX | Int32 | La coordonnée x du point au coin supérieur gauche du rectangle source. |
| sourceY | Int32 | La coordonnée y du point au coin supérieur gauche du rectangle source. |
| destinationX | Int32 | La coordonnée x du point au coin supérieur gauche du rectangle de destination. |
| destinationY | Int32 | La coordonnée y du point au coin supérieur gauche du rectangle de destination. |
| blockRegionSize | Size | La taille de la zone à transférer. |
| copyPixelOperation | CopyPixelOperation | Une des valeurs de [`CopyPixelOperation`](../../copypixeloperation/). |

### Voir aussi

* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)

---

## CopyFromScreen(Point, Point, Size, CopyPixelOperation) {#copyfromscreen_1}

Effectue un transfert de blocs de bits des données de couleur, correspondant à un rectangle de pixels, de l'écran vers la surface de dessin du Graphics.

```csharp
public void CopyFromScreen(Point upperLeftSource, Point upperLeftDestination, Size blockRegionSize, 
    CopyPixelOperation copyPixelOperation)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| upperLeftSource | Point | Le point au coin supérieur gauche du rectangle source. |
| upperLeftDestination | Point | Le point au coin supérieur gauche du rectangle de destination. |
| blockRegionSize | Size | La taille de la zone à transférer.. |
| copyPixelOperation | CopyPixelOperation | Une des valeurs de [`CopyPixelOperation`](../../copypixeloperation/). |

### Voir aussi

* struct [Point](../../point/)
* struct [Size](../../size/)
* enum [CopyPixelOperation](../../copypixeloperation/)
* class [Graphics](../)
* namespace [Aspose.Drawing](../../graphics/)
* assembly [Aspose.Drawing.Common](../../../)


