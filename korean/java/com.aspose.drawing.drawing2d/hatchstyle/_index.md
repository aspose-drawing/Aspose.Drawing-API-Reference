---
title: "HatchStyle"
second_title: "Java용 Aspose.Drawing API 참조"
description: "객체에 사용할 수 있는 다양한 패턴을 지정합니다."
type: docs
weight: 27
url: /ko/java/com.aspose.drawing.drawing2d/hatchstyle/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class HatchStyle extends System.Enum
```

객체에 사용할 수 있는 다양한 패턴을 지정합니다. [HatchBrush](../../com.aspose.drawing.drawing2d/hatchbrush) 객체용.
## 필드

| 필드 | 설명 |
| --- | --- |
| [Horizontal](#Horizontal) | 가로선 패턴입니다. |
| [Vertical](#Vertical) | 세로선 패턴입니다. |
| [ForwardDiagonal](#ForwardDiagonal) | 왼쪽 위에서 오른쪽 아래로 대각선 방향의 선 패턴. |
| [BackwardDiagonal](#BackwardDiagonal) | 오른쪽 위에서 왼쪽 아래로 대각선 방향의 선 패턴. |
| [Cross](#Cross) | 가로선과 세로선이 교차하도록 지정합니다. |
| [DiagonalCross](#DiagonalCross) | 교차 대각선 선 패턴. |
| [Percent05](#Percent05) | 5% 해치를 지정합니다. |
| [Percent10](#Percent10) | 10% 해치를 지정합니다. |
| [Percent20](#Percent20) | 20% 해치를 지정합니다. |
| [Percent25](#Percent25) | 25% 해치를 지정합니다. |
| [Percent30](#Percent30) | 30% 해치를 지정합니다. |
| [Percent40](#Percent40) | 40% 해치를 지정합니다. |
| [Percent50](#Percent50) | 50% 해치를 지정합니다. |
| [Percent60](#Percent60) | 60% 해치를 지정합니다. |
| [Percent70](#Percent70) | 70% 해치를 지정합니다. |
| [Percent75](#Percent75) | 75% 해치를 지정합니다. |
| [Percent80](#Percent80) | 80% 해치를 지정합니다. |
| [Percent90](#Percent90) | 90% 해치를 지정합니다. |
| [LightDownwardDiagonal](#LightDownwardDiagonal) | 위쪽 점에서 아래쪽 점으로 오른쪽으로 기울어진 대각선 선을 지정하며, `System.Drawing.drawing2d.HatchStyle.ForwardDiagonal`보다 50% 더 가깝게 배치하지만, 안티앨리어싱되지 않습니다. |
| [LightUpwardDiagonal](#LightUpwardDiagonal) | 위쪽 점에서 아래쪽 점으로 왼쪽으로 기울어진 대각선 선을 지정하며, `System.Drawing.drawing2d.HatchStyle.BackwardDiagonal`보다 50% 더 가깝게 배치하지만, 안티앨리어싱되지 않습니다. |
| [DarkDownwardDiagonal](#DarkDownwardDiagonal) | 위쪽 점에서 아래쪽 점으로 오른쪽으로 기울어진 대각선 선을 지정하고, `System.Drawing.drawing2d.HatchStyle.ForwardDiagonal`보다 50% 더 가깝게 배치되며, 두께가 두 배입니다. |
| [DarkUpwardDiagonal](#DarkUpwardDiagonal) | 위쪽 점에서 아래쪽 점으로 왼쪽으로 기울어진 대각선 선을 지정하고, `System.Drawing.drawing2d.HatchStyle.BackwardDiagonal`보다 50% 더 가깝게 배치되며, 두께가 두 배이지만, 선은 안티앨리어싱되지 않습니다. |
| [WideDownwardDiagonal](#WideDownwardDiagonal) | 위쪽 점에서 아래쪽 점으로 오른쪽으로 기울어진 대각선 선을 지정하고, 해시 스타일 `System.Drawing.drawing2d.HatchStyle.ForwardDiagonal`와 동일한 간격을 가지며, 두께가 세 배이지만, 안티앨리어싱되지 않습니다. |
| [WideUpwardDiagonal](#WideUpwardDiagonal) | 위쪽 점에서 아래쪽 점으로 왼쪽으로 기울어진 대각선 선을 지정하고, 해시 스타일 `System.Drawing.drawing2d.HatchStyle.BackwardDiagonal`와 동일한 간격을 가지며, 두께가 세 배이지만, 안티앨리어싱되지 않습니다. |
| [LightVertical](#LightVertical) | 세로선이 `System.Drawing.drawing2d.HatchStyle.Vertical`보다 50% 더 가깝게 배치되도록 지정합니다. |
| [LightHorizontal](#LightHorizontal) | 가로선이 `System.Drawing.drawing2d.HatchStyle.Horizontal`보다 50% 더 가깝게 배치되도록 지정합니다. |
| [NarrowVertical](#NarrowVertical) | 세로선이 해시 스타일 `System.Drawing.drawing2d.HatchStyle.Vertical`보다 75% 더 가깝게(또는 `System.Drawing.drawing2d.HatchStyle.LightVertical`보다 25% 더 가깝게) 배치되도록 지정합니다. |
| [NarrowHorizontal](#NarrowHorizontal) | 수평선으로, 해치 스타일 `System.Drawing.drawing2d.HatchStyle.Horizontal`보다 75% 더 가깝게 배치되며 (또는 `System.Drawing.drawing2d.HatchStyle.LightHorizontal`보다 25% 더 가깝게). |
| [DarkVertical](#DarkVertical) | 수직선으로, `System.Drawing.drawing2d.HatchStyle.Vertical`보다 50% 더 가깝게 배치되고 그 너비의 두 배입니다. |
| [DarkHorizontal](#DarkHorizontal) | 수평선으로, `System.Drawing.drawing2d.HatchStyle.Horizontal`보다 50% 더 가깝게 배치되고 `System.Drawing.drawing2d.HatchStyle.Horizontal`의 너비의 두 배입니다. |
| [DashedDownwardDiagonal](#DashedDownwardDiagonal) | 대시된 대각선 라인으로, 위쪽 점에서 아래쪽 점으로 오른쪽으로 기울어집니다. |
| [DashedUpwardDiagonal](#DashedUpwardDiagonal) | 대시된 대각선 라인으로, 위쪽 점에서 아래쪽 점으로 왼쪽으로 기울어집니다. |
| [DashedHorizontal](#DashedHorizontal) | 대시된 수평선. |
| [DashedVertical](#DashedVertical) | 대시된 수직선. |
| [SmallConfetti](#SmallConfetti) | 컨페티 모양의 해치를 지정합니다. |
| [LargeConfetti](#LargeConfetti) | 컨페티 모양의 해치를 지정하며, `System.Drawing.drawing2d.HatchStyle.SmallConfetti`보다 큰 조각으로 구성됩니다. |
| [ZigZag](#ZigZag) | 지그재그로 구성된 수평선. |
| [Wave](#Wave) | 틸드(~)로 구성된 수평선. |
| [DiagonalBrick](#DiagonalBrick) | 위쪽 점에서 아래쪽 점으로 왼쪽으로 기울어진 겹겹이 쌓인 벽돌 모양의 해치를 지정합니다. |
| [HorizontalBrick](#HorizontalBrick) | 수평으로 겹쳐진 벽돌 모양의 해치를 지정합니다. |
| [Weave](#Weave) | 직조된 재료 모양의 해치를 지정합니다. |
| [Plaid](#Plaid) | 격자무늬 재료 모양의 해치를 지정합니다. |
| [Divot](#Divot) | 凹인 모양의 해치를 지정합니다. |
| [DottedGrid](#DottedGrid) | 점으로 구성된 수평선과 수직선을 교차하도록 지정합니다. |
| [DottedDiamond](#DottedDiamond) | 점으로 구성된 전방 대각선과 후방 대각선 라인을 교차하도록 지정합니다. |
| [Shingle](#Shingle) | 위쪽 점에서 아래쪽 점으로 오른쪽으로 기울어진 대각선으로 겹쳐진 기와 모양의 해치를 지정합니다. |
| [Trellis](#Trellis) | 격자(트렐리스) 모양의 해치를 지정합니다. |
| [Sphere](#Sphere) | 인접하게 배치된 구체 모양의 해치를 지정합니다. |
| [SmallGrid](#SmallGrid) | 교차하는 수평선과 수직선으로, 해치 스타일 `System.Drawing.drawing2d.HatchStyle.Cross`보다 50% 더 가깝게 배치됩니다. |
| [SmallCheckerBoard](#SmallCheckerBoard) | 체커보드 모양의 해치를 지정합니다. |
| [LargeCheckerBoard](#LargeCheckerBoard) | `System.Drawing.drawing2d.HatchStyle.SmallCheckerBoard`보다 두 배 큰 사각형을 가진 체커보드 모양의 해치를 지정합니다. |
| [OutlinedDiamond](#OutlinedDiamond) | 교차하지만 안티앨리어싱되지 않은 전방 대각선과 후방 대각선 라인을 지정합니다. |
| [SolidDiamond](#SolidDiamond) | 대각선으로 배치된 체스판 모양의 해치를 지정합니다. |
| [LargeGrid](#LargeGrid) | `System.Drawing.drawing2d.HatchStyle.Cross` 해치 스타일을 지정합니다. |
| [Min](#Min) | `System.Drawing.drawing2d.HatchStyle.Horizontal` 해치 스타일을 지정합니다. |
| [Max](#Max) | `System.Drawing.drawing2d.HatchStyle.SolidDiamond` 해치 스타일을 지정합니다. |
### Horizontal {#Horizontal}
```
public static final int Horizontal
```


가로선 패턴입니다.

### Vertical {#Vertical}
```
public static final int Vertical
```


세로선 패턴입니다.

### ForwardDiagonal {#ForwardDiagonal}
```
public static final int ForwardDiagonal
```


왼쪽 위에서 오른쪽 아래로 대각선 방향의 선 패턴.

### BackwardDiagonal {#BackwardDiagonal}
```
public static final int BackwardDiagonal
```


오른쪽 위에서 왼쪽 아래로 대각선 방향의 선 패턴.

### Cross {#Cross}
```
public static final int Cross
```


가로선과 세로선이 교차하도록 지정합니다.

### DiagonalCross {#DiagonalCross}
```
public static final int DiagonalCross
```


교차 대각선 선 패턴.

### Percent05 {#Percent05}
```
public static final int Percent05
```


5% 해치를 지정합니다. 전경색과 배경색의 비율은 5:100입니다.

### Percent10 {#Percent10}
```
public static final int Percent10
```


10% 해치를 지정합니다. 전경색과 배경색의 비율은 10:100입니다.

### Percent20 {#Percent20}
```
public static final int Percent20
```


20% 해치를 지정합니다. 전경색과 배경색의 비율은 20:100입니다.

### Percent25 {#Percent25}
```
public static final int Percent25
```


25% 해치를 지정합니다. 전경색과 배경색의 비율은 25:100입니다.

### Percent30 {#Percent30}
```
public static final int Percent30
```


30% 해치를 지정합니다. 전경색과 배경색의 비율은 30:100입니다.

### Percent40 {#Percent40}
```
public static final int Percent40
```


40% 해치를 지정합니다. 전경색과 배경색의 비율은 40:100입니다.

### Percent50 {#Percent50}
```
public static final int Percent50
```


50% 해치를 지정합니다. 전경색과 배경색의 비율은 50:100입니다.

### Percent60 {#Percent60}
```
public static final int Percent60
```


60% 해치를 지정합니다. 전경색과 배경색의 비율은 60:100입니다.

### Percent70 {#Percent70}
```
public static final int Percent70
```


70% 해치를 지정합니다. 전경색과 배경색의 비율은 70:100입니다.

### Percent75 {#Percent75}
```
public static final int Percent75
```


75% 해치를 지정합니다. 전경색과 배경색의 비율은 75:100입니다.

### Percent80 {#Percent80}
```
public static final int Percent80
```


80% 해치를 지정합니다. 전경색과 배경색의 비율은 80:100입니다.

### Percent90 {#Percent90}
```
public static final int Percent90
```


90% 해치를 지정합니다. 전경색과 배경색의 비율은 90:100입니다.

### LightDownwardDiagonal {#LightDownwardDiagonal}
```
public static final int LightDownwardDiagonal
```


위쪽 점에서 아래쪽 점으로 오른쪽으로 기울어진 대각선 선을 지정하며, `System.Drawing.drawing2d.HatchStyle.ForwardDiagonal`보다 50% 더 가깝게 배치하지만, 안티앨리어싱되지 않습니다.

### LightUpwardDiagonal {#LightUpwardDiagonal}
```
public static final int LightUpwardDiagonal
```


위쪽 점에서 아래쪽 점으로 왼쪽으로 기울어진 대각선 선을 지정하며, `System.Drawing.drawing2d.HatchStyle.BackwardDiagonal`보다 50% 더 가깝게 배치하지만, 안티앨리어싱되지 않습니다.

### DarkDownwardDiagonal {#DarkDownwardDiagonal}
```
public static final int DarkDownwardDiagonal
```


`System.Drawing.drawing2d.HatchStyle.ForwardDiagonal`보다 50% 더 가깝게 배치되고 두께가 두 배인, 위쪽 점에서 아래쪽 점으로 오른쪽으로 기울어진 대각선 라인을 지정합니다. 이 해치 패턴은 안티앨리어싱되지 않습니다.

### DarkUpwardDiagonal {#DarkUpwardDiagonal}
```
public static final int DarkUpwardDiagonal
```


위쪽 점에서 아래쪽 점으로 왼쪽으로 기울어진 대각선 선을 지정하고, `System.Drawing.drawing2d.HatchStyle.BackwardDiagonal`보다 50% 더 가깝게 배치되며, 두께가 두 배이지만, 선은 안티앨리어싱되지 않습니다.

### WideDownwardDiagonal {#WideDownwardDiagonal}
```
public static final int WideDownwardDiagonal
```


위쪽 점에서 아래쪽 점으로 오른쪽으로 기울어진 대각선 선을 지정하고, 해시 스타일 `System.Drawing.drawing2d.HatchStyle.ForwardDiagonal`와 동일한 간격을 가지며, 두께가 세 배이지만, 안티앨리어싱되지 않습니다.

### WideUpwardDiagonal {#WideUpwardDiagonal}
```
public static final int WideUpwardDiagonal
```


위쪽 점에서 아래쪽 점으로 왼쪽으로 기울어진 대각선 선을 지정하고, 해시 스타일 `System.Drawing.drawing2d.HatchStyle.BackwardDiagonal`와 동일한 간격을 가지며, 두께가 세 배이지만, 안티앨리어싱되지 않습니다.

### LightVertical {#LightVertical}
```
public static final int LightVertical
```


세로선이 `System.Drawing.drawing2d.HatchStyle.Vertical`보다 50% 더 가깝게 배치되도록 지정합니다.

### LightHorizontal {#LightHorizontal}
```
public static final int LightHorizontal
```


가로선이 `System.Drawing.drawing2d.HatchStyle.Horizontal`보다 50% 더 가깝게 배치되도록 지정합니다.

### NarrowVertical {#NarrowVertical}
```
public static final int NarrowVertical
```


세로선이 해시 스타일 `System.Drawing.drawing2d.HatchStyle.Vertical`보다 75% 더 가깝게(또는 `System.Drawing.drawing2d.HatchStyle.LightVertical`보다 25% 더 가깝게) 배치되도록 지정합니다.

### NarrowHorizontal {#NarrowHorizontal}
```
public static final int NarrowHorizontal
```


수평선으로, 해치 스타일 `System.Drawing.drawing2d.HatchStyle.Horizontal`보다 75% 더 가깝게 배치되며 (또는 `System.Drawing.drawing2d.HatchStyle.LightHorizontal`보다 25% 더 가깝게).

### DarkVertical {#DarkVertical}
```
public static final int DarkVertical
```


수직선으로, `System.Drawing.drawing2d.HatchStyle.Vertical`보다 50% 더 가깝게 배치되고 그 너비의 두 배입니다.

### DarkHorizontal {#DarkHorizontal}
```
public static final int DarkHorizontal
```


수평선으로, `System.Drawing.drawing2d.HatchStyle.Horizontal`보다 50% 더 가깝게 배치되고 `System.Drawing.drawing2d.HatchStyle.Horizontal`의 너비의 두 배입니다.

### DashedDownwardDiagonal {#DashedDownwardDiagonal}
```
public static final int DashedDownwardDiagonal
```


대시된 대각선 라인으로, 위쪽 점에서 아래쪽 점으로 오른쪽으로 기울어집니다.

### DashedUpwardDiagonal {#DashedUpwardDiagonal}
```
public static final int DashedUpwardDiagonal
```


대시된 대각선 라인으로, 위쪽 점에서 아래쪽 점으로 왼쪽으로 기울어집니다.

### DashedHorizontal {#DashedHorizontal}
```
public static final int DashedHorizontal
```


대시된 수평선.

### DashedVertical {#DashedVertical}
```
public static final int DashedVertical
```


대시된 수직선.

### SmallConfetti {#SmallConfetti}
```
public static final int SmallConfetti
```


컨페티 모양의 해치를 지정합니다.

### LargeConfetti {#LargeConfetti}
```
public static final int LargeConfetti
```


컨페티 모양의 해치를 지정하며, `System.Drawing.drawing2d.HatchStyle.SmallConfetti`보다 큰 조각으로 구성됩니다.

### ZigZag {#ZigZag}
```
public static final int ZigZag
```


지그재그로 구성된 수평선.

### Wave {#Wave}
```
public static final int Wave
```


틸드(~)로 구성된 수평선.

### DiagonalBrick {#DiagonalBrick}
```
public static final int DiagonalBrick
```


위쪽 점에서 아래쪽 점으로 왼쪽으로 기울어진 겹겹이 쌓인 벽돌 모양의 해치를 지정합니다.

### HorizontalBrick {#HorizontalBrick}
```
public static final int HorizontalBrick
```


수평으로 겹쳐진 벽돌 모양의 해치를 지정합니다.

### Weave {#Weave}
```
public static final int Weave
```


직조된 재료 모양의 해치를 지정합니다.

### Plaid {#Plaid}
```
public static final int Plaid
```


격자무늬 재료 모양의 해치를 지정합니다.

### Divot {#Divot}
```
public static final int Divot
```


凹인 모양의 해치를 지정합니다.

### DottedGrid {#DottedGrid}
```
public static final int DottedGrid
```


점으로 구성된 수평선과 수직선을 교차하도록 지정합니다.

### DottedDiamond {#DottedDiamond}
```
public static final int DottedDiamond
```


점으로 구성된 전방 대각선과 후방 대각선 라인을 교차하도록 지정합니다.

### Shingle {#Shingle}
```
public static final int Shingle
```


위쪽 점에서 아래쪽 점으로 오른쪽으로 기울어진 대각선으로 겹쳐진 기와 모양의 해치를 지정합니다.

### Trellis {#Trellis}
```
public static final int Trellis
```


격자(트렐리스) 모양의 해치를 지정합니다.

### Sphere {#Sphere}
```
public static final int Sphere
```


인접하게 배치된 구체 모양의 해치를 지정합니다.

### SmallGrid {#SmallGrid}
```
public static final int SmallGrid
```


교차하는 수평선과 수직선으로, 해치 스타일 `System.Drawing.drawing2d.HatchStyle.Cross`보다 50% 더 가깝게 배치됩니다.

### SmallCheckerBoard {#SmallCheckerBoard}
```
public static final int SmallCheckerBoard
```


체커보드 모양의 해치를 지정합니다.

### LargeCheckerBoard {#LargeCheckerBoard}
```
public static final int LargeCheckerBoard
```


`System.Drawing.drawing2d.HatchStyle.SmallCheckerBoard`보다 두 배 큰 사각형을 가진 체커보드 모양의 해치를 지정합니다.

### OutlinedDiamond {#OutlinedDiamond}
```
public static final int OutlinedDiamond
```


교차하지만 안티앨리어싱되지 않은 전방 대각선과 후방 대각선 라인을 지정합니다.

### SolidDiamond {#SolidDiamond}
```
public static final int SolidDiamond
```


대각선으로 배치된 체스판 모양의 해치를 지정합니다.

### LargeGrid {#LargeGrid}
```
public static final int LargeGrid
```


`System.Drawing.drawing2d.HatchStyle.Cross` 해치 스타일을 지정합니다.

### Min {#Min}
```
public static final int Min
```


`System.Drawing.drawing2d.HatchStyle.Horizontal` 해치 스타일을 지정합니다.

### Max {#Max}
```
public static final int Max
```


`System.Drawing.drawing2d.HatchStyle.SolidDiamond` 해치 스타일을 지정합니다.

