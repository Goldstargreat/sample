# sample

한빛 강의 실습용 Java 예제 프로젝트입니다. Gradle(Wrapper 9.8.0)로 빌드합니다.

## 구성

| 파일 | 내용 |
| --- | --- |
| `src/main/java/FirstSpringApp.java` | `Hello, SpringBoot!`를 출력하는 첫 예제 |
| `src/main/java/org/example/Main.java` | 인사말과 1부터 5까지의 반복 출력 예제 |
| `build.gradle` | Java 플러그인, JUnit 테스트 설정 |

## 빌드

```bash
./gradlew build        # Windows: gradlew.bat build
```

## 실행

IntelliJ IDEA에서 각 클래스의 `main` 메서드 옆 실행 버튼을 누르면 됩니다.

터미널에서 실행하려면 먼저 빌드한 뒤 클래스 경로를 지정합니다.

```bash
./gradlew build
java -cp build/classes/java/main FirstSpringApp
java -cp build/classes/java/main org.example.Main
```
