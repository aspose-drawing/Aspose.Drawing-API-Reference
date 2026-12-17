---
title: "枚举 CombineMode"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Drawing2D.CombineMode 枚举。指定不同剪裁区域如何组合。"
type: docs
weight: 130
url: /zh/net/aspose.drawing.drawing2d/combinemode/
---
## CombineMode enumeration

指定如何组合不同的裁剪区域。

```csharp
public enum CombineMode
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| Replace | `0` | 一个裁剪区域被另一个替换。 |
| Intersect | `1` | 两个裁剪区域通过取交集进行组合。 |
| Union | `2` | 两个裁剪区域通过取两者的并集进行组合。 |
| Xor | `3` | 两个裁剪区域通过仅取被其中一个区域包围的面积（而非两者都包含的）进行组合。 |
| Exclude | `4` | 指定将现有区域替换为从现有区域中移除新区域后的结果。换句话说，新区域从现有区域中被排除。 |
| Complement | `5` | 指定将现有区域替换为从新区域中移除现有区域后的结果。换句话说，现有区域从新区域中被排除。 |

### 另请参阅

* namespace [Aspose.Drawing.Drawing2D](../../aspose.drawing.drawing2d/)
* assembly [Aspose.Drawing.Common](../../)


