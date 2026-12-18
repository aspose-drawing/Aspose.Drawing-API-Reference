---
title: "Delegate Graphics.DrawImageAbort"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Предоставляет метод обратного вызова, определяющий, когда метод DrawImage должен преждевременно отменить выполнение и прекратить отрисовку изображения"
type: docs
weight: 530
url: /ru/net/system.drawing/graphics.drawimageabort/
---
## Graphics.DrawImageAbort delegate

Предоставляет метод обратного вызова, определяющий, когда метод [`DrawImage`](../graphics/drawimage/) должен преждевременно отменить выполнение и прекратить отрисовку изображения.

```csharp
public delegate bool DrawImageAbort(IntPtr callbackdata);
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| callbackdata | IntPtr | Внутренний указатель, указывающий данные для метода обратного вызова. Этот параметр не передаётся всеми перегрузками [`DrawImage`](../graphics/drawimage/). Вы можете проверить его отсутствие, проверив значение Zero. |

### Возвращаемое значение

Этот метод возвращает true, если он решает, что метод [`DrawImage`](../graphics/drawimage/) должен преждевременно остановить выполнение. В противном случае он возвращает false, указывая, что метод [`DrawImage`](../graphics/drawimage/) должен продолжить выполнение.

### См. также

* class [Graphics](../graphics/)
* namespace [System.Drawing](../../system.drawing/)
* assembly [Aspose.Drawing](../../)


