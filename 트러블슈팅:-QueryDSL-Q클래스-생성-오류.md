### **1. 문제정의**

- **문제**:
QueryDSL Q클래스 생성 실패
    
    ```
    javax.annotation.processing.FilerException: Attempt to recreate a file for type ...
    
    ```
    
- **문제라고 생각한 이유**:
    - Java 17로 프로젝트를 설정했지만 QueryDSL과의 호환성 문제가 발생
    - QueryDSL이 **jakarta EE**와 **javax.annotation** 패키지 차이로 인해 충돌

### **2. 해결과정**

### **1단계: QueryDSL 버전 확인 및 의존성 명시**

- **원인**: Java 17 환경에서는 `javax.annotation` 대신 `jakarta.annotation`을 사용해야 함
- **해결**: QueryDSL 5.x 버전은 `jakarta` 패키지를 지원하므로 버전을 명시적으로 설정

**build.gradle** 수정:

```groovy
dependencies {
    implementation 'com.querydsl:querydsl-jpa:5.0.0:jakarta'
    annotationProcessor 'com.querydsl:querydsl-apt:5.0.0:jakarta'
    annotationProcessor 'jakarta.persistence:jakarta.persistence-api'
    annotationProcessor 'jakarta.annotation:jakarta.annotation-api'
}

```

### **2단계: Gradle 빌드 옵션 추가**

- **목표**: Q클래스 생성 경로를 명시하여 빌드 충돌을 방지
- **해결**: QueryDSL 빌드 옵션 추가

```groovy
def querydslSrcDir = 'src/main/generated'
clean {
    delete file(querydslSrcDir)
}
tasks.withType(JavaCompile) {
    options.annotationProcessorGeneratedSourcesDirectory = file(querydslSrcDir)
}

```

### **3단계: Gradle 버전 확인**

- **원인**: Gradle 7.x 이상부터 Java 17이 정식 지원됨
- **해결**: Gradle 버전을 7.3 이상으로 설정

**gradle-wrapper.properties** 수정:

```
distributionUrl=https\://services.gradle.org/distributions/gradle-7.6-bin.zip

```

### **3. 결과**

- **AS-IS**:
    - QueryDSL Q클래스 생성 실패 및 빌드 오류 발생
- **TO-BE**:
    - QueryDSL 5.x 버전을 사용하고, `jakarta.annotation`으로 변경
    - Gradle 빌드 경로 설정 및 버전 업그레이드로 문제 해결