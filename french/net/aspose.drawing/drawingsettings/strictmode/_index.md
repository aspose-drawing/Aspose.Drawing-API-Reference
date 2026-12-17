---
title: "DrawingSettings.StrictMode"
second_title: "Aspose.Drawing pour .NET Référence de l'API"
description: "Propriété DrawingSettings. Obtient ou définit une valeur indiquant si la capture plus stricte des fonctionnalités non implémentées est activée"
type: docs
weight: 10
url: /fr/net/aspose.drawing/drawingsettings/strictmode/
---
## DrawingSettings.StrictMode property

Obtient ou définit une valeur indiquant si la capture plus stricte des fonctionnalités non implémentées est activée.

```csharp
public static bool StrictMode { get; set; }
```

## Remarques

Si défini sur true, dans le cas où des fonctionnalités/paramètres qui ne fonctionnent pas correctement dans l'implémentation actuelle sont utilisés, la bibliothèque lèvera NotImplementedException. Si défini sur false, certains paramètres peuvent être ignorés pour permettre au programme utilisateur de fonctionner. Dans ce cas, les résultats du dessin peuvent différer de ceux de GDI+.

### Voir aussi

* class [DrawingSettings](../)
* namespace [Aspose.Drawing](../../drawingsettings/)
* assembly [Aspose.Drawing.Common](../../../)


