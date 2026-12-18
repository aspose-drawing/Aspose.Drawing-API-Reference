---
title: "DrawingSettings.StrictMode"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Свойство DrawingSettings. Получает или задаёт значение, указывающее, включено ли более строгое обнаружение не реализованных функций"
type: docs
weight: 10
url: /ru/net/aspose.drawing/drawingsettings/strictmode/
---
## DrawingSettings.StrictMode property

Получает или задает значение, указывающее, включено ли более строгое отлавливание не реализованных функций.

```csharp
public static bool StrictMode { get; set; }
```

## Примечания

Если установить значение true, при использовании функций/параметров, которые не работают корректно в текущей реализации, библиотека выбросит NotImplementedException. Если установить значение false, некоторые параметры могут быть игнорированы, чтобы дать программе пользователя шанс работать. В этом случае результаты рисования могут выглядеть иначе по сравнению с GDI+.

### См. также

* class [DrawingSettings](../)
* namespace [Aspose.Drawing](../../drawingsettings/)
* assembly [Aspose.Drawing.Common](../../../)


