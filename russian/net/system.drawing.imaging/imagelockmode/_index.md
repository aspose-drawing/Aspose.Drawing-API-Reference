---
title: "Перечисление ImageLockMode"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "System.Drawing.Imaging.ImageLockMode перечисление. Указывает флаги, которые передаются параметру flags метода LockBits. Метод LockBits блокирует часть изображения, чтобы вы могли читать или записывать данные пикселей."
type: docs
weight: 770
url: /ru/net/system.drawing.imaging/imagelockmode/
---
## ImageLockMode enumeration

Указывает флаги, которые передаются параметру flags метода [`LockBits`](../../system.drawing/bitmap/lockbits/). Метод [`LockBits`](../../system.drawing/bitmap/lockbits/) блокирует часть изображения, чтобы вы могли читать или записывать данные пикселей.

```csharp
public enum ImageLockMode
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| ReadOnly | `1` | Указывает, что часть изображения заблокирована для чтения. |
| WriteOnly | `2` | Указывает, что часть изображения заблокирована для записи. |
| ReadWrite | `3` | Указывает, что часть изображения заблокирована для чтения или записи. |
| UserInputBuffer | `4` | Указывает, что буфер, используемый для чтения или записи данных пикселей, выделяется пользователем. Если этот флаг установлен, параметр *flags* метода [`LockBits`](../../system.drawing/bitmap/lockbits/) служит входным параметром (и возможно выходным параметром). Если этот флаг сброшен, то параметр *flags* служит только выходным параметром. |

### См. также

* namespace [System.Drawing.Imaging](../../system.drawing.imaging/)
* assembly [Aspose.Drawing](../../)


