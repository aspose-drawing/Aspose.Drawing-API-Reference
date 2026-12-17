---
title: "ImageAttributes.SetWrapMode"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Méthode ImageAttributes. Définit le mode d’enroulement utilisé pour déterminer comment répéter une texture sur une forme ou aux limites de la forme. Une texture est répétée sur une forme pour la remplir lorsque la texture est plus petite que la forme qu’elle remplit."
type: docs
weight: 240
url: /fr/net/aspose.drawing.imaging/imageattributes/setwrapmode/
---
## SetWrapMode(WrapMode) {#setwrapmode}

Définit le mode d’enveloppement utilisé pour déterminer comment répéter une texture sur une forme, ou aux limites de la forme. Une texture est répétée sur une forme pour la remplir lorsque la texture est plus petite que la forme qu’elle remplit.

```csharp
public void SetWrapMode(WrapMode mode)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| mode | WrapMode | Un élément de WrapMode qui spécifie comment les copies répétées d’une image sont utilisées pour couvrir une zone. |

### Voir aussi

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color) {#setwrapmode_1}

Définit le mode d'enroulement et la couleur utilisés pour déterminer comment répéter une texture sur une forme, ou aux limites de la forme. Une texture est répétée sur une forme pour la remplir lorsque la texture est plus petite que la forme qu'elle remplit.

```csharp
public void SetWrapMode(WrapMode mode, Color color)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| mode | WrapMode | Un élément de WrapMode qui spécifie comment les copies répétées d’une image sont utilisées pour couvrir une zone. |
| color | Color | Un objet Color qui spécifie la couleur des pixels situés en dehors d’une image rendue. Cette couleur est visible si le paramètre mode est réglé sur Clamp et que le rectangle source passé à [`DrawImage`](../../../aspose.drawing/graphics/drawimage/) est plus grand que l’image elle‑même. |

### Voir aussi

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)

---

## SetWrapMode(WrapMode, Color, bool) {#setwrapmode_2}

Définit le mode d'enroulement et la couleur utilisés pour déterminer comment répéter une texture sur une forme, ou aux limites de la forme. Une texture est répétée sur une forme pour la remplir lorsque la texture est plus petite que la forme qu'elle remplit.

```csharp
public void SetWrapMode(WrapMode mode, Color color, bool clamp)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| mode | WrapMode | Un élément de WrapMode qui spécifie comment les copies répétées d’une image sont utilisées pour couvrir une zone. |
| color | Color | Un objet couleur qui spécifie la couleur des pixels situés en dehors d’une image rendue. Cette couleur est visible si le paramètre mode est réglé sur Clamp et que le rectangle source passé à [`DrawImage`](../../../aspose.drawing/graphics/drawimage/) est plus grand que l’image elle‑même. |
| clamp | Boolean | Ce paramètre n’a aucun effet. Réglez‑le sur false. |

### Voir aussi

* enum [WrapMode](../../../aspose.drawing.drawing2d/wrapmode/)
* struct [Color](../../../aspose.drawing/color/)
* class [ImageAttributes](../)
* namespace [Aspose.Drawing.Imaging](../../imageattributes/)
* assembly [Aspose.Drawing.Common](../../../)


