---
title: "Enum StringFormatFlags"
second_title: "Aspose.Drawing för .NET API-referens"
description: "Aspose.Drawing.StringFormatFlags-enum. Anger visnings- och layoutinformation för textsträngar"
type: docs
weight: 1100
url: /sv/net/aspose.drawing/stringformatflags/
---
## StringFormatFlags enumeration

Anger visnings- och layoutinformation för textsträngar.

```csharp
[Flags]
public enum StringFormatFlags
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| DirectionRightToLeft | `1` | Text visas från höger till vänster. |
| DirectionVertical | `2` | Text är vertikalt justerad. |
| FitBlackBox | `4` | Delar av tecken får hänga utanför strängens layoutrektangel. Som standard omplaceras tecken för att undvika hängande delar. |
| DisplayFormatControl | `20` | Kontrolltecken såsom vänster-till-höger-märket visas i utdata med ett representativt tecken. |
| NoFontFallback | `400` | Reserv till alternativa typsnitt för tecken som inte stöds i det begärda typsnittet är inaktiverad. Alla saknade tecken visas med typsnittets saknade tecken, vanligtvis en öppen ruta. |
| MeasureTrailingSpaces | `800` | Inkluderar efterföljande mellanslag i slutet av varje rad. Som standard exkluderar rektangeln som returneras av MeasureString‑metoden mellanslaget i slutet av varje rad. Ställ in detta flagg för att inkludera det mellanslaget i mätningen. |
| NoWrap | `1000` | Textbrytning mellan rader vid formatering inom en rektangel är inaktiverad. Detta flagg antas när en punkt skickas istället för en rektangel, eller när den angivna rektangeln har en linjelängd på noll. |
| LineLimit | `2000` | Endast hela rader läggs ut i formateringsrektangeln. Som standard fortsätter layouten tills slutet av texten, eller tills inga fler rader är synliga på grund av beskärning, beroende på vilket som inträffar först. Observera att standardinställningarna tillåter den sista raden att delvis döljas av en formateringsrektangel som inte är ett helt multipel av radens höjd. För att säkerställa att endast hela rader visas, ange detta värde och var noga med att tillhandahålla en formateringsrektangel som är minst lika hög som höjden på en rad. |
| NoClip | `4000` | Upphängande delar av glyfer och oinsvept text som sträcker sig utanför formateringsrektangeln får visas. Som standard klipps all text och glyfdelar som når utanför formateringsrektangeln. |

### Se även

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


