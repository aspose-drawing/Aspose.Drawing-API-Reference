---
title: "Rectangle.Contains"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Rectangle metod. Avgör om den angivna punkten finns inom denna Rectangle-struktur."
type: docs
weight: 210
url: /sv/net/aspose.drawing/rectangle/contains/
---
## Contains(int, int) {#contains_2}

Bestämmer om den angivna punkten finns inom denna Rectangle-struktur.

```csharp
public bool Contains(int x, int y)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| x | Int32 | x-koordinaten för punkten som ska testas. |
| y | Int32 | y-koordinaten för punkten som ska testas. |

### Returvärde

Denna metod returnerar `true` om punkten definierad av *x* och *y* finns inom denna Rectangle-struktur; annars `false`.

### Se även

* struct [Rectangle](../)
* namespace [Aspose.Drawing](../../rectangle/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Contains(Point) {#contains}

Bestämmer om den angivna punkten finns inom denna Rectangle-struktur.

```csharp
public bool Contains(Point pt)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| pt | Point | Punkten som ska testas. |

### Returvärde

Denna metod returnerar `true` om punkten som representeras av *pt* finns inom denna Rectangle-struktur; annars `false`.

### Se även

* struct [Point](../../point/)
* struct [Rectangle](../)
* namespace [Aspose.Drawing](../../rectangle/)
* assembly [Aspose.Drawing.Common](../../../)

---

## Contains(Rectangle) {#contains_1}

Bestämmer om det rektangulära området som representeras av *rect* är helt innehållet inom det rektangulära området som representeras av denna [`Rectangle`](../).

```csharp
public bool Contains(Rectangle rect)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| rect | Rectangle | Den [`Rectangle`](../) att testa. |

### Returvärde

Denna metod returnerar `true` om rektangeln som representeras av *rect* är helt innehållet inom det rektangulära området som representeras av denna [`Rectangle`](../); annars `false`.

### Se även

* struct [Rectangle](../)
* namespace [Aspose.Drawing](../../rectangle/)
* assembly [Aspose.Drawing.Common](../../../)


