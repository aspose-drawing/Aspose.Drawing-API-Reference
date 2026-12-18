---
title: "클래스 Metered"
second_title: "Aspose.Drawing for .NET API 참조"
description: "Aspose.Drawing.Metered 클래스. 메터링 키를 설정하는 메서드를 제공합니다."
type: docs
weight: 870
url: /ko/net/aspose.drawing/metered/
---
## Metered class

계량 키를 설정하는 메서드를 제공합니다.

```csharp
public sealed class Metered : IDisposable
```

## Constructors

| Name | 설명 |
| --- | --- |
| [Metered](metered/)() | `Metered` 클래스의 새 인스턴스를 초기화합니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| [Dispose](../../aspose.drawing/metered/dispose/)() | 비관리 리소스를 해제, 릴리스 또는 재설정과 관련된 애플리케이션 정의 작업을 수행합니다. |
| [SetMeteredKey](../../aspose.drawing/metered/setmeteredkey/)(string, string) | 메터링 공개 키와 개인 키를 설정합니다 |
| static [GetConsumptionCredit](../../aspose.drawing/metered/getconsumptioncredit/)() | 소비 크레딧을 가져옵니다. |
| static [GetConsumptionQuantity](../../aspose.drawing/metered/getconsumptionquantity/)() | 소비 파일 크기를 가져옵니다. |

## 예제

이 예제에서는 메터링 공개 키와 개인 키를 설정하려고 시도합니다.

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

구성 요소 jar 파일:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### See Also

* namespace [Aspose.Drawing](../../aspose.drawing/)
* assembly [Aspose.Drawing.Common](../../)


