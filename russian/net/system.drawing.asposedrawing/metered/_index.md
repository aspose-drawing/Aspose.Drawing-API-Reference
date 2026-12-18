---
title: "Класс Metered"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Класс System.Drawing.AsposeDrawing.Metered. Предоставляет методы для установки метрированного ключа"
type: docs
weight: 30
url: /ru/net/system.drawing.asposedrawing/metered/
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
| [Dispose](../../system.drawing.asposedrawing/metered/dispose/)() | Выполняет определяемые приложением задачи, связанные с освобождением, выпуском или сбросом неуправляемых ресурсов. |
| [SetMeteredKey](../../system.drawing.asposedrawing/metered/setmeteredkey/)(string, string) | Устанавливает метрированный публичный и приватный ключ |
| static [GetConsumptionCredit](../../system.drawing.asposedrawing/metered/getconsumptioncredit/)() | Получает кредит потребления. |
| static [GetConsumptionQuantity](../../system.drawing.asposedrawing/metered/getconsumptionquantity/)() | Получает размер файла потребления. |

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

### См. также

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


