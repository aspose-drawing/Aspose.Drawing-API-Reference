---
title: "类 Metered"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "Aspose.Drawing.Metered 类。提供设置计量密钥的方法。"
type: docs
weight: 870
url: /zh/net/aspose.drawing/metered/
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
| [Dispose](../../aspose.drawing/metered/dispose/)() | 执行与释放、释放或重置非托管资源相关的应用程序定义任务。 |
| [SetMeteredKey](../../aspose.drawing/metered/setmeteredkey/)(string, string) | 设置计量公钥和私钥 |
| static [GetConsumptionCredit](../../aspose.drawing/metered/getconsumptioncredit/)() | 获取消耗积分。 |
| static [GetConsumptionQuantity](../../aspose.drawing/metered/getconsumptionquantity/)() | 获取消耗文件大小。 |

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

组件 jar 文件：

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### 另请参阅

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


