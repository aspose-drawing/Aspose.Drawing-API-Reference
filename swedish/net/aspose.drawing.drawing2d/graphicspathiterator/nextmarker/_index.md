---
title: "GraphicsPathIterator.NextMarker"
second_title: "Aspose.Drawing för .NET API-referens"
description: "GraphicsPathIterator-metod. Ökar GraphicsPathIterator till nästa markör i vägen och returnerar start- och stoppindex via utparametrarna."
type: docs
weight: 80
url: /sv/net/aspose.drawing.drawing2d/graphicspathiterator/nextmarker/
---
## NextMarker(out int, out int) {#nextmarker_1}

Ökar [`GraphicsPathIterator`](../) till nästa markör i vägen och returnerar start- och stoppindex via [out]-parametrarna.

```csharp
public int NextMarker(out int startIndex, out int endIndex)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| startIndex | Int32& | [out] Det heltalsreferens som tillhandahålls till denna parameter får indexet för den punkt som startar en delväg. |
| endIndex | Int32& | [out] Det heltalsreferens som tillhandahålls till denna parameter får indexet för den punkt som avslutar delvägen som startIndex pekar på. |

### Returvärde

Antalet punkter mellan denna markör och nästa.

### Se även

* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)

---

## NextMarker(GraphicsPath) {#nextmarker}

Detta [`GraphicsPathIterator`](../)-objekt har ett associerat [`GraphicsPath`](../../graphicspath/)-objekt. Denna metod ökar det associerade [`GraphicsPath`](../../graphicspath/) till nästa markör i dess väg och kopierar alla punkter som finns mellan den aktuella markören och nästa markör (eller vägens slut) till ett andra [`GraphicsPath`](../../graphicspath/)-objekt som skickas in som parameter.

```csharp
public int NextMarker(GraphicsPath path)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| path | GraphicsPath | Det [`GraphicsPath`](../../graphicspath/)-objekt som punkterna kommer att kopieras till. |

### Returvärde

Antalet punkter mellan denna markör och nästa.

### Se även

* class [GraphicsPath](../../graphicspath/)
* class [GraphicsPathIterator](../)
* namespace [Aspose.Drawing.Drawing2D](../../graphicspathiterator/)
* assembly [Aspose.Drawing.Common](../../../)


