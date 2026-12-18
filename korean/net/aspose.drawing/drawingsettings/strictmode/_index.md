---
title: "DrawingSettings.StrictMode"
second_title: "Aspose.Drawing for .NET API 참조"
description: "DrawingSettings 속성. 구현되지 않은 기능에 대한 보다 엄격한 감지를 활성화할지 여부를 나타내는 값을 가져오거나 설정합니다"
type: docs
weight: 10
url: /ko/net/aspose.drawing/drawingsettings/strictmode/
---
## DrawingSettings.StrictMode property

구현되지 않은 기능에 대한 보다 엄격한 감지를 활성화할지 여부를 나타내는 값을 가져오거나 설정합니다.

```csharp
public static bool StrictMode { get; set; }
```

## 비고

true로 설정하면 현재 구현에서 올바르게 작동하지 않는 기능/매개변수를 사용할 경우 라이브러리가 NotImplementedException을 발생시킵니다. false로 설정하면 일부 매개변수가 무시되어 사용자가 프로그램을 실행할 수 있게 합니다. 이 경우 그리기 결과가 GDI+와 비교하여 다르게 보일 수 있습니다.

### See Also

* class [DrawingSettings](../)
* namespace [Aspose.Drawing](../../drawingsettings/)
* assembly [Aspose.Drawing.Common](../../../)


