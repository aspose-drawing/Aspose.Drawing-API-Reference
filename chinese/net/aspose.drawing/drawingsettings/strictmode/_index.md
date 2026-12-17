---
title: "DrawingSettings.StrictMode"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "DrawingSettings 属性。获取或设置一个值，指示是否启用对未实现功能的更严格捕获。"
type: docs
weight: 10
url: /zh/net/aspose.drawing/drawingsettings/strictmode/
---
## DrawingSettings.StrictMode property

获取或设置一个值，指示是否启用对未实现功能的更严格捕获。

```csharp
public static bool StrictMode { get; set; }
```

## 备注

如果设置为 true，则在使用当前实现中无法正常工作的功能/参数时，库将抛出 NotImplementedException。如果设置为 false，某些参数可能会被忽略，以使用户程序有机会运行。在这种情况下，绘图结果可能与 GDI+ 的比较有所不同。

### 另请参阅

* class [DrawingSettings](../)
* namespace [Aspose.Drawing](../../drawingsettings/)
* assembly [Aspose.Drawing.Common](../../../)


