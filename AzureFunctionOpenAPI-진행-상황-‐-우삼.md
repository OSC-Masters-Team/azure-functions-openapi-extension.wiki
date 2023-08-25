### 요구사항   
1. IOpenApiConfigurationOptions 인터페이스에 Boolean 타입의 UseFullName 속성 추가   
2. DefaultOpenApiConfigurationOptions 클래스에 위 속성 구현 및 정적 메소드,boolean 타입의 UseFullNamespace() 구현   
3. UseFullNamespace() 메소드는 Local.setting.json 파일에서 OpenApi__UseFullNamespace 값을 읽어   
True이면 True 반환, false 이면 false 반환하며 Default 값은 false 설정
4. 위 속성 값이 true이면 type.FullName을 반환하고 false이면 type.Name을 반환


### 2023-08-18 진행상황
1. /Abstractions/IOpenApiConfigurationOptions.cs 파일에서 UseFullName 속성 추가

```csharp
bool UseFullName { get; set; }
```   
2. /Configurations/DefaultOpenApiConfigurationOptions 클래스에서 속성 구현 및 정적 메소드 추가

```csharp
private const string FullnameKey = "OpenApi__UseFullNamespace";

public override bool UseFullName {get; set; }= UseFullNamespace();

public static bool UseFullNamespace(){
    var development = bool.TryParse(Environment.GetEnvironmentVariable(FullnameKey), out var rvvesult) ? result : false;
            
    return development;
}
```
bool.TryParse를 사용하여 local.settings.json파일에서 Fullname 값을 읽어오는 과정에서   
변수 development에 성공적으로 읽어올 경우 result에 해당 bool 값이 저장되어 result 값으로 설정, 아닐 경우 false 값으로 설정   
### 2023-08-19 진행상황
1. Dotnet build를 하기 위한 추가 정의 필요 확인
2. /Configuration/OpenApiSettings.cs에 UseFullName 속성 추가
```csharp
public bool UseFullName { get; set; }
```   
3. /Configuration/OpenApiConfigurationOptions.cs 추가
```csharp
public virtual bool UseFullName { get; set; }
```


### 2023-08-25 진행상황   
1. type.Name을 조건에 따라 Fullname or short Name으로 Return   
2. TypeExtensions.cs에 기존 Return type.Name 부분 존재   