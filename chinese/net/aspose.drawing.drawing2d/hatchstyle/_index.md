---
title: "枚举 HatchStyle"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Drawing2D.HatchStyle 枚举。指定 HatchBrush 对象可用的不同图案。"
type: docs
weight: 270
url: /zh/net/aspose.drawing.drawing2d/hatchstyle/
---
## HatchStyle enumeration

指定 HatchBrush 对象可用的不同图案。

```csharp
public enum HatchStyle
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| Horizontal | `0` | 水平线图案。 |
| Vertical | `1` | 垂直线图案。 |
| ForwardDiagonal | `2` | 从左上到右下的对角线图案。 |
| BackwardDiagonal | `3` | 从右上到左下的对角线图案。 |
| Cross | `4` | 指定交叉的水平和垂直线。 |
| DiagonalCross | `5` | 交叉对角线图案。 |
| Percent05 | `6` | 指定 5% 的填充。前景色与背景色的比例为 5:100。 |
| Percent10 | `7` | 指定 10% 的填充。前景色与背景色的比例为 10:100。 |
| Percent20 | `8` | 指定 20% 的填充。前景色与背景色的比例为 20:100。 |
| Percent25 | `9` | 指定 25% 的填充。前景色与背景色的比例为 25:100。 |
| Percent30 | `10` | 指定 30% 的填充。前景色与背景色的比例为 30:100。 |
| Percent40 | `11` | 指定 40% 的填充图案。前景色与背景色的比例为 40:100。 |
| Percent50 | `12` | 指定 50% 的填充图案。前景色与背景色的比例为 50:100。 |
| Percent60 | `13` | 指定 60% 的填充图案。前景色与背景色的比例为 60:100。 |
| Percent70 | `14` | 指定 70% 的填充图案。前景色与背景色的比例为 70:100。 |
| Percent75 | `15` | 指定 75% 的填充图案。前景色与背景色的比例为 75:100。 |
| Percent80 | `16` | 指定 80% 的填充图案。前景色与背景色的比例为 80:100。 |
| Percent90 | `17` | 指定 90% 的填充图案。前景色与背景色的比例为 90:100。 |
| LightDownwardDiagonal | `18` | 指定从顶部点到底部点向右倾斜的对角线，并且间距比 ForwardDiagonal 小 50%，但未进行抗锯齿处理。 |
| LightUpwardDiagonal | `19` | 指定从顶部点到底部点向左倾斜的对角线，并且间距比 BackwardDiagonal 小 50%，但未进行抗锯齿处理。 |
| DarkDownwardDiagonal | `20` | 指定从顶部点到底部点向右倾斜的对角线，间距比 ForwardDiagonal 小 50%，且宽度是 ForwardDiagonal 的两倍。此填充图案未进行抗锯齿处理。 |
| DarkUpwardDiagonal | `21` | 指定从顶部点到底部点向左倾斜的对角线，间距比 BackwardDiagonal 小 50%，且宽度是其两倍，但这些线条未进行抗锯齿处理。 |
| WideDownwardDiagonal | `22` | 指定从顶部点到底部点向右倾斜的对角线，间距与填充样式 ForwardDiagonal 相同，且宽度是其三倍，但未进行抗锯齿处理。 |
| WideUpwardDiagonal | `23` | 指定从顶部点到底部点向左倾斜的对角线，间距与填充样式 BackwardDiagonal 相同，且宽度是其三倍，但未进行抗锯齿处理。 |
| LightVertical | `24` | 指定垂直线，其间距比 Vertical 小 50%。 |
| LightHorizontal | `25` | 指定水平线，其间距比 Horizontal 小 50%。 |
| NarrowVertical | `26` | 指定垂直线，其间距比填充样式 Vertical 小 75%（或比 LightVertical 小 25%）。 |
| NarrowHorizontal | `27` | 指定水平线，其间距比填充样式 Horizontal 小 75%（或比 LightHorizontal 小 25%）。 |
| DarkVertical | `28` | 指定垂直线，其间距比 Vertical 小 50%，且宽度是其两倍。 |
| DarkHorizontal | `29` | 指定水平线，其间距比 Horizontal 小 50%，且宽度是 Horizontal 的两倍。 |
| DashedDownwardDiagonal | `30` | 指定从顶部点到底部点向右倾斜的虚线对角线。 |
| DashedUpwardDiagonal | `31` | 指定从顶部点到底部点向左倾斜的虚线对角线。 |
| DashedHorizontal | `32` | 指定虚线水平线。 |
| DashedVertical | `33` | 指定虚线垂直线。 |
| SmallConfetti | `34` | 指定一种外观类似于五彩纸屑的填充图案。 |
| LargeConfetti | `35` | 指定一种外观类似于五彩纸屑的填充图案，并且其组成的碎片比 SmallConfetti 更大。 |
| ZigZag | `36` | 指定由锯齿线组成的水平线。 |
| Wave | `37` | 指定由波浪线组成的水平线。 |
| DiagonalBrick | `38` | 指定一种填充图案，其外观为从上端点到下端点向左倾斜的层叠砖块。 |
| HorizontalBrick | `39` | 指定一种填充图案，其外观为水平层叠的砖块。 |
| Weave | `40` | 指定一种填充图案，其外观为编织材料。 |
| Plaid | `41` | 指定一种填充图案，其外观为格子材料。 |
| Divot | `42` | 指定一种填充图案，其外观为凹坑。 |
| DottedGrid | `43` | 指定水平线和垂直线，每条均由点组成，并相交。 |
| DottedDiamond | `44` | 指定正向对角线和反向对角线，每条均由点组成，并相交。 |
| Shingle | `45` | 指定一种填充图案，其外观为从上端点到下端点向右倾斜的对角层叠瓦片。 |
| Trellis | `46` | 指定一种填充图案，其外观为格子架。 |
| Sphere | `47` | 指定一种填充图案，其外观为相邻排列的球体。 |
| SmallGrid | `48` | 指定水平线和垂直线相交，且间距比填充样式 Cross 小 50%。 |
| SmallCheckerBoard | `49` | 指定一种填充图案，其外观为棋盘格。 |
| LargeCheckerBoard | `50` | 指定一种填充图案，其外观为棋盘格，方格大小是 SmallCheckerBoard 的两倍。 |
| OutlinedDiamond | `51` | 指定正向对角线和反向对角线相交，但未进行抗锯齿处理。 |
| SolidDiamond | `52` | 指定一种填充图案，其外观为对角放置的棋盘格。 |
| LargeGrid | `4` | 指定填充样式 Cross。 |
| Min | `0` | 指定填充样式 Horizontal。 |
| Max | `4` | 指定填充样式 SolidDiamond。 |

### 另请参阅

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


