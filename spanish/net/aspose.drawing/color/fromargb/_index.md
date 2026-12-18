---
title: "Color.FromArgb"
second_title: "Referencia de API de Aspose.Drawing para .NET"
description: "Método Color. Crea una estructura Color a partir de un valor ARGB de 32 bits"
type: docs
weight: 1430
url: /es/net/aspose.drawing/color/fromargb/
---
## FromArgb(int) {#fromargb}

Crea una estructura Color a partir de un valor ARGB de 32 bits.

```csharp
public static Color FromArgb(int argb)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| argb | Int32 | Un valor que especifica el valor ARGB de 32 bits. |

### Valor de retorno

La estructura Color que este método crea.

### Ver también

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, Color) {#fromargb_1}

Crea una estructura Color a partir de la estructura Color especificada, pero con el nuevo valor alfa especificado. Aunque este método permite pasar un valor de 32 bits para el valor alfa, el valor está limitado a 8 bits.

```csharp
public static Color FromArgb(int alpha, Color baseColor)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| alpha | Int32 | El valor alfa para el nuevo Color. Los valores válidos son de 0 a 255. |
| baseColor | Color | El Color del cual crear el nuevo Color. |

### Valor de retorno

El Color que este método crea.

### Ver también

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int) {#fromargb_2}

Crea una estructura Color a partir de los valores de color de 8 bits especificados (rojo, verde y azul). El valor alfa es implícitamente 255 (totalmente opaco). Aunque este método permite pasar un valor de 32 bits para cada componente de color, el valor de cada componente está limitado a 8 bits.

```csharp
public static Color FromArgb(int red, int green, int blue)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| red | Int32 | El valor del componente rojo para el nuevo Color. Los valores válidos son de 0 a 255. |
| verde | Int32 | El valor del componente verde para el nuevo Color. Los valores válidos son de 0 a 255. |
| azul | Int32 | El valor del componente azul para el nuevo Color. Los valores válidos son de 0 a 255. |

### Valor de retorno

El Color que este método crea.

### Ver también

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)

---

## FromArgb(int, int, int, int) {#fromargb_3}

Crea una estructura Color a partir de los cuatro valores de componentes ARGB (alfa, rojo, verde y azul). Aunque este método permite pasar un valor de 32 bits para cada componente, el valor de cada componente está limitado a 8 bits.

```csharp
public static Color FromArgb(int alpha, int red, int green, int blue)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| alpha | Int32 | El componente alfa. Los valores válidos son de 0 a 255. |
| red | Int32 | El componente rojo. Los valores válidos son de 0 a 255. |
| verde | Int32 | El componente verde. Los valores válidos son de 0 a 255. |
| azul | Int32 | El componente azul. Los valores válidos son de 0 a 255. |

### Valor de retorno

El Color que este método crea.

### Ver también

* struct [Color](../)
* namespace [Aspose.Drawing](../../color/)
* assembly [Aspose.Drawing.Common](../../../)


