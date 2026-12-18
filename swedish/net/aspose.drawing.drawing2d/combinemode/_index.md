---
title: "Enum CombineMode"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Aspose.Drawing.Drawing2D.CombineMode-enum. Anger hur olika klippningsregioner kan kombineras"
type: docs
weight: 130
url: /sv/net/aspose.drawing.drawing2d/combinemode/
---
## CombineMode enumeration

Anger hur olika beskärningsregioner kan kombineras.

```csharp
public enum CombineMode
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| Replace | `0` | En beskärningsregion ersätts av en annan. |
| Intersect | `1` | Två beskärningsregioner kombineras genom att ta deras skärningsmängd. |
| Union | `2` | Två beskärningsregioner kombineras genom att ta unionen av båda. |
| Xor | `3` | Två beskärningsregioner kombineras genom att ta endast de områden som omsluts av den ena eller den andra regionen, men inte båda. |
| Exclude | `4` | Anger att den befintliga regionen ersätts med resultatet av att den nya regionen tas bort från den befintliga regionen. Med andra ord exkluderas den nya regionen från den befintliga regionen. |
| Complement | `5` | Anger att den befintliga regionen ersätts med resultatet av att den befintliga regionen tas bort från den nya regionen. Med andra ord exkluderas den befintliga regionen från den nya regionen. |

### Se även

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


