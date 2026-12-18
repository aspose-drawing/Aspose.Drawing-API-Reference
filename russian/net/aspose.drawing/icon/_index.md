---
title: "Класс Icon"
second_title: "Aspose.Drawing для .NET Справочник API"
description: "Aspose.Drawing.Icon class. Представляет значок Windows, который является небольшим растровым изображением, используемым для представления объекта. Значки можно рассматривать как прозрачные битмапы, хотя их размер определяется системой"
type: docs
weight: 540
url: /ru/net/aspose.drawing/icon/
---
## Icon class

Представляет значок Windows, который представляет собой небольшое растровое изображение, используемое для представления объекта. Значки можно рассматривать как прозрачные битмапы, хотя их размер определяется системой.

```csharp
public sealed class Icon : ICloneable, IDisposable, ISerializable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Icon](icon/#constructor_2)(Stream) | Инициализирует новый экземпляр класса `Icon` из указанного потока данных. |
| [Icon](icon/#constructor_5)(string) | Инициализирует новый экземпляр класса `Icon` из указанного имени файла. |
| [Icon](icon/#constructor)(Icon, Size) | Инициализирует новый экземпляр класса `Icon` и пытается найти версию значка, соответствующую запрошенному размеру. |
| [Icon](icon/#constructor_3)(Stream, Size) | Инициализирует новый экземпляр класса `Icon` указанного размера из указанного потока. |
| [Icon](icon/#constructor_6)(string, Size) | Инициализирует новый экземпляр класса `Icon` указанного размера из указанного файла. |
| [Icon](icon/#constructor_8)(Type, string) | Инициализирует новый экземпляр класса `Icon` из ресурса в указанной сборке. |
| [Icon](icon/#constructor_1)(Icon, int, int) | Инициализирует новый экземпляр класса `Icon` и пытается найти версию значка, соответствующую запрошенному размеру.. |
| [Icon](icon/#constructor_4)(Stream, int, int) | Инициализирует новый экземпляр класса `Icon` из указанного потока данных и с указанными шириной и высотой. |
| [Icon](icon/#constructor_7)(string, int, int) | Инициализирует новый экземпляр класса `Icon` с указанными шириной и высотой из указанного файла. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Handle](../../aspose.drawing/icon/handle/) { get; } | Получает дескриптор этого Icon. Это не копия дескриптора; не освобождайте его. |
| [Height](../../aspose.drawing/icon/height/) { get; } | Получает высоту этого Icon. |
| [Size](../../aspose.drawing/icon/size/) { get; } | Получает размер этого Icon. |
| [Width](../../aspose.drawing/icon/width/) { get; } | Получает ширину этого Icon. |

## Методы

| Имя | Описание |
| --- | --- |
| static [ExtractAssociatedIcon](../../aspose.drawing/icon/extractassociatedicon/)(string) | Возвращает представление значка изображения, содержащегося в указанном файле. |
| static [FromHandle](../../aspose.drawing/icon/fromhandle/)(IntPtr) | Создаёт GDI+ Icon из указанного дескриптора Windows к значку (HICON). |
| [Clone](../../aspose.drawing/icon/clone/)() | Клонирует Icon, создавая дублирующее изображение. |
| [Dispose](../../aspose.drawing/icon/dispose/)() | Выполняет определяемые приложением задачи, связанные с освобождением, выпуском или сбросом неуправляемых ресурсов. |
| [Save](../../aspose.drawing/icon/save/)(Stream) | Сохраняет этот Icon в указанный выходной поток Stream. |
| [ToBitmap](../../aspose.drawing/icon/tobitmap/)() | Преобразует этот Icon в GDI+ Bitmap. |
| override [ToString](../../aspose.drawing/icon/tostring/)() | Получает человекочитаемую строку, описывающую Icon. |

### См. также

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


