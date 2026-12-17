---
title: "类 Metered"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "System.Drawing.AsposeDrawing.Metered 类。提供设置计量密钥的方法"
type: docs
weight: 30
url: /zh/net/system.drawing.asposedrawing/metered/
---
## Metered class

提供设置计量密钥的方法。

```csharp
public sealed class Metered : IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Metered](metered/)() | 初始化 `Metered` 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Dispose](../../system.drawing.asposedrawing/metered/dispose/)() | 执行与释放、释放或重置非托管资源相关的应用程序定义任务。 |
| [SetMeteredKey](../../system.drawing.asposedrawing/metered/setmeteredkey/)(string, string) | 设置计量公钥和私钥 |
| static [GetConsumptionCredit](../../system.drawing.asposedrawing/metered/getconsumptioncredit/)() | 获取消耗积分。 |
| static [GetConsumptionQuantity](../../system.drawing.asposedrawing/metered/getconsumptionquantity/)() | 获取消耗文件大小。 |

## 示例

在此示例中，将尝试设置计量公钥和私钥

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

### 另请参阅

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


