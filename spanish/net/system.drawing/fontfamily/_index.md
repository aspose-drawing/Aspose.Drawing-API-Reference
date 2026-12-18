---
title: "Clase FontFamily"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Clase System.Drawing.FontFamily. Define un grupo de tipografías que tienen un diseño básico similar y ciertas variaciones en los estilos. Esta clase no puede heredarse."
type: docs
weight: 500
url: /es/net/system.drawing/fontfamily/
---
## FontFamily class

Define un grupo de tipografías que comparten un diseño básico similar y ciertas variaciones en los estilos. Esta clase no puede heredarse.

```csharp
public sealed class FontFamily : IDisposable
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [FontFamily](fontfamily/#constructor)(string) | Inicializa una nueva instancia de la clase `FontFamily` con el nombre especificado. |
| [FontFamily](fontfamily/#constructor_1)(string, FontCollection) | Inicializa una nueva instancia de la clase `FontFamily`. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| static [GenericMonospace](../../system.drawing/fontfamily/genericmonospace/) { get; } | Obtiene una FontFamily monoespaciada genérica. |
| static [GenericSansSerif](../../system.drawing/fontfamily/genericsansserif/) { get; } | Obtiene un objeto FontFamily sans serif genérico. |
| static [GenericSerif](../../system.drawing/fontfamily/genericserif/) { get; } | Obtiene una FontFamily serif genérica. |
| [Name](../../system.drawing/fontfamily/name/) { get; } | Obtiene el nombre de esta FontFamily. |
| static [Families](../../system.drawing/fontfamily/families/) { get; } | Obtiene una matriz que contiene todos los objetos FontFamily asociados con el contexto gráfico actual. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [Dispose](../../system.drawing/fontfamily/dispose/)() | Libera todos los recursos utilizados por esta FontFamily. |
| override [Equals](../../system.drawing/fontfamily/equals/)(object) | Indica si el objeto especificado es una FontFamily y es idéntico a esta FontFamily. |
| [GetCellAscent](../../system.drawing/fontfamily/getcellascent/)(FontStyle) | Devuelve la ascensión de la celda, en unidades de diseño, de la FontFamily del estilo especificado. |
| [GetCellDescent](../../system.drawing/fontfamily/getcelldescent/)(FontStyle) | Devuelve el descenso de la celda, en unidades de diseño, de la FontFamily del estilo especificado. |
| [GetEmHeight](../../system.drawing/fontfamily/getemheight/)(FontStyle) | Obtiene la altura, en unidades de diseño de fuente, del cuadrado EM para el estilo especificado. |
| override [GetHashCode](../../system.drawing/fontfamily/gethashcode/)() | Obtiene un código hash para esta FontFamily. |
| [GetLineSpacing](../../system.drawing/fontfamily/getlinespacing/)(FontStyle) | Devuelve el interlineado, en unidades de diseño, de la FontFamily del estilo especificado. El interlineado es la distancia vertical entre las líneas base de dos líneas consecutivas de texto. |
| [GetName](../../system.drawing/fontfamily/getname/)(int) | Devuelve el nombre, en el idioma especificado, de esta FontFamily. |
| [IsStyleAvailable](../../system.drawing/fontfamily/isstyleavailable/)(FontStyle) | Indica si la enumeración FontStyle especificada está disponible. |

### Ver también

* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


