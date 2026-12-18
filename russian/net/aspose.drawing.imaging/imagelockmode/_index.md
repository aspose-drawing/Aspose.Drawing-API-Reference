---
title: "Перечисление ImageLockMode"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Перечисление Aspose.Drawing.Imaging.ImageLockMode. Указывает флаги, передаваемые параметру flags метода LockBits. Метод LockBits блокирует часть изображения, чтобы можно было читать или записывать пиксельные данные."
type: docs
weight: 750
url: /ru/net/aspose.drawing.imaging/imagelockmode/
---
## ImageLockMode enumeration

Указывает флаги, передаваемые параметру flags метода [`LockBits`](../../aspose.drawing/bitmap/lockbits/). Метод [`LockBits`](../../aspose.drawing/bitmap/lockbits/) блокирует часть изображения, чтобы можно было читать или записывать пиксельные данные.

```csharp
public enum ImageLockMode
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| ReadOnly | `1` | Указывает, что часть изображения заблокирована для чтения. |
| WriteOnly | `2` | Указывает, что часть изображения заблокирована для записи. |
| ReadWrite | `3` | Указывает, что часть изображения заблокирована для чтения или записи. |
| UserInputBuffer | `4` | Указывает, что буфер, используемый для чтения или записи пиксельных данных, выделяется пользователем. Если этот флаг установлен, параметр *flags* метода [`LockBits`](../../aspose.drawing/bitmap/lockbits/) служит входным параметром (и возможно выходным). Если флаг сброшен, параметр *flags* служит только выходным параметром. |

### См. также

* namespace [Aspose.Drawing.Imaging](../../aspose.drawing.imaging/)
* assembly [Aspose.Drawing.Common](../../)


