---
title: "类 License"
second_title: "Aspose.Drawing 适用于 .NET API 参考"
description: "System.Drawing.AsposeDrawing.License 类。提供对组件进行授权的方法"
type: docs
weight: 20
url: /zh/net/system.drawing.asposedrawing/license/
---
## License class

提供对组件进行授权的方法。

```csharp
public class License
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [License](license/)() | 默认构造函数。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [SetLicense](../../system.drawing.asposedrawing/license/setlicense/#setlicense)(Stream) | 对组件进行授权。 |
| [SetLicense](../../system.drawing.asposedrawing/license/setlicense/#setlicense_1)(string) | 对组件进行授权。 |

## 示例

在此示例中，将尝试在包含组件的文件夹、包含调用程序集的文件夹、入口程序集的文件夹以及调用程序集的嵌入资源中查找名为 MyLicense.lic 的许可证文件。

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");

```

### 另请参阅

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


