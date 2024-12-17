### 문제상황
서비스 호출 중 에러 로그가 찍혔다. 

```
@GetMapping("/{userId}")
public ApiResponse<Void> findUser(@PathVariable Long userId) {
        return ApiResponse.success();
}
```

`[ERROR] Name for argument of type [java.lang.Long] not specified, and parameter name information not available via reflection. Ensure that the compiler uses the '-parameters' flag. java.lang.IllegalArgumentException`

### 원인
스프링 부트 3.2부터 매개변수의 이름을 인식하지 못하는 문제가 있다. 주로 `@RequestParam, @PathVariable` 어노테이션 발생한고 한다. 
<p> 근본적인 원인은 스프링 부트 3.2 이전에는 자바 컴파일러가 생성한 자바 바이트코드(.class)를 파싱해서 매개변수 이름을 추출했지만, 스프링부트 3.2 이후에는 그 시도를 안 한다고 한다. </p>
<p> 또한 프로젝트 빌드 설정을  IntelliJ IDEA로 선택한 경우 발생한다. </p>


### 해결방안
가장 쉬운 해결방안은 이름을 같이 명시하는 방법이다. 각자 세팅에 따라 개발환경은 상이하니, 이 방법이 제일 안전할것 같다는 생각이 든다. 
```
@GetMapping("/{userId}")
public ApiResponse<Void> findUser(@PathVariable("userId") Long userId) {
        return ApiResponse.success();
}
```

두번째 방법은 Gradle로 프로젝트를 빌드한다. 
<p> 이 방법은 왜 유효한가? 빌드 스크립트(task: javaCompile)에 매개변수를 읽는 옵션이 기본으로 설정되어 있다고 한다. </p>

![image](https://github.com/user-attachments/assets/ae0cf477-b61c-494c-aa63-feec2c98a19d)

마지막 방법은, 컴파일 시점에 -parameters 옵션을 적용하는 방법이다. 
이 옵션을 통해 자바 컴파일 시점에 매개변수 이름을 읽을 수 있다. 


![image](https://github.com/user-attachments/assets/21cb844f-0044-4386-98f7-ef93ae470d11)

