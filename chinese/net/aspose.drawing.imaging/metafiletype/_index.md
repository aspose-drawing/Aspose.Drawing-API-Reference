---
title: "枚举 MetafileType"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Imaging.MetafileType 枚举。指定元文件的类型。"
type: docs
weight: 800
url: /zh/net/aspose.drawing.imaging/metafiletype/
---
## MetafileType enumeration

指定元文件的类型。

```csharp
public enum MetafileType
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| Invalid | `0` | 指定在 GDI+ 中未识别的 metafile 格式。 |
| Wmf | `1` | 指定 WMF（Windows Metafile）文件。此类文件仅包含 GDI 记录。 |
| WmfPlaceable | `2` | 指定在前面带有可放置 metafile 头的 WMF（Windows Metafile）文件。 |
| Emf | `3` | 指定增强 Metafile（EMF）文件。此类文件仅包含 GDI 记录。 |
| EmfPlusOnly | `4` | 指定 EMF+ 文件。此类文件仅包含 GDI+ 记录，必须使用 GDI+ 显示。使用 GDI 显示这些记录可能导致不可预测的结果。 |
| EmfPlusDual | `5` | 指定 EMF+ Dual 文件。此类文件包含 GDI+ 记录以及替代的 GDI 记录，可使用 GDI 或 GDI+ 任意一种方式显示。使用 GDI 显示这些记录可能导致一定的质量下降。 |

### 另请参阅

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


