---
title: "Enum InterpolationMode"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Enumeración Aspose.Drawing.Drawing2D.InterpolationMode. La enumeración InterpolationMode especifica el algoritmo que se usa cuando las imágenes se escalan o rotan"
type: docs
weight: 280
url: /es/net/aspose.drawing.drawing2d/interpolationmode/
---
## InterpolationMode enumeration

La enumeración InterpolationMode especifica el algoritmo que se usa cuando las imágenes se escalan o rotan.

```csharp
public enum InterpolationMode
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| Invalid | `-1` | Equivalente al elemento Invalid de la enumeración QualityMode. |
| Default | `0` | Especifica el modo predeterminado. |
| Low | `1` | Especifica interpolación de baja calidad. |
| High | `2` | Especifica interpolación de alta calidad. |
| Bilinear | `3` | Especifica interpolación bilineal. No se realiza prefiltrado. Este modo no es adecuado para reducir una imagen por debajo del 50 % de su tamaño original. |
| Bicubic | `4` | Especifica interpolación bicúbica. No se realiza prefiltrado. Este modo no es adecuado para reducir una imagen por debajo del 25 % de su tamaño original. |
| NearestNeighbor | `5` | Especifica interpolación del vecino más cercano. |
| HighQualityBilinear | `6` | Especifica interpolación bilineal de alta calidad. Se realiza un prefiltrado para garantizar una reducción de alta calidad. |
| HighQualityBicubic | `7` | Especifica interpolación bicúbica de alta calidad. Se realiza un prefiltrado para garantizar una reducción de alta calidad. Este modo produce las imágenes transformadas de mayor calidad. |

### Ver también

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


