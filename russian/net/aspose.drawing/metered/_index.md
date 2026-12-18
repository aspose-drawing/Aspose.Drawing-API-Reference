---
title: "Класс Metered"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс Aspose.Drawing.Metered. Предоставляет методы для установки метричного ключа."
type: docs
weight: 870
url: /ru/net/aspose.drawing/metered/
---
## Metered class

Предоставляет методы для установки метрированного ключа.

```csharp
public sealed class Metered : IDisposable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Metered](metered/)() | Инициализирует новый экземпляр класса `Metered`. |

## Методы

| Имя | Описание |
| --- | --- |
| [Dispose](../../aspose.drawing/metered/dispose/)() | Выполняет определяемые приложением задачи, связанные с освобождением, выпуском или сбросом неуправляемых ресурсов. |
| [SetMeteredKey](../../aspose.drawing/metered/setmeteredkey/)(string, string) | Устанавливает метрированный публичный и приватный ключ |
| static [GetConsumptionCredit](../../aspose.drawing/metered/getconsumptioncredit/)() | Получает кредит потребления. |
| static [GetConsumptionQuantity](../../aspose.drawing/metered/getconsumptionquantity/)() | Получает размер файла потребления. |

## Примеры

В этом примере будет предпринята попытка установить метрированный публичный и приватный ключ

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

файл jar компонента:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### См. также

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


