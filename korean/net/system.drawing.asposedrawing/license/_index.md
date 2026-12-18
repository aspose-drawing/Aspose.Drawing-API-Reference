---
title: "클래스 라이선스"
second_title: "Aspose.Drawing for .NET API 참조"
description: "System.Drawing.AsposeDrawing.License 클래스. 구성 요소에 라이선스를 적용하는 메서드를 제공합니다"
type: docs
weight: 20
url: /ko/net/system.drawing.asposedrawing/license/
---
## License class

구성 요소에 대한 라이선스를 부여하는 메서드를 제공합니다.

```csharp
public class License
```

## Constructors

| Name | 설명 |
| --- | --- |
| [License](license/)() | 기본 생성자입니다. |

## 메서드

| Name | 설명 |
| --- | --- |
| [SetLicense](../../system.drawing.asposedrawing/license/setlicense/#setlicense)(Stream) | 구성 요소에 라이선스를 적용합니다. |
| [SetLicense](../../system.drawing.asposedrawing/license/setlicense/#setlicense_1)(string) | 구성 요소에 라이선스를 적용합니다. |

## 예제

이 예제에서는 구성 요소가 포함된 폴더, 호출 어셈블리가 포함된 폴더, 진입 어셈블리 폴더, 그리고 호출 어셈블리의 임베디드 리소스에서 MyLicense.lic 라는 라이선스 파일을 찾으려고 시도합니다.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");

```

### See Also

* namespace [System.Drawing.AsposeDrawing](../../system.drawing.asposedrawing/)
* assembly [Aspose.Drawing](../../)


