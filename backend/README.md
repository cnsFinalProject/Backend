# 백엔드 로컬 실행

Java 17과 Gradle Wrapper를 사용합니다. `backend/`에서 다음 명령을 실행합니다.

```powershell
.\gradlew.bat projects
.\gradlew.bat build
.\gradlew.bat :gateway:bootRun
```

macOS·Linux에서는 `sh ./gradlew`로 같은 작업을 실행합니다. 다른 서비스는 `:gateway:bootRun`의 서비스명을 바꿔 별도 터미널에서 실행할 수 있습니다.

| 서비스 | 기본 포트 | 상태 확인 |
| --- | --- | --- |
| gateway | 8080 | `http://127.0.0.1:8080/actuator/health` |
| user | 8081 | `http://127.0.0.1:8081/actuator/health` |
| contract | 8082 | `http://127.0.0.1:8082/actuator/health` |
| document | 8086 | `http://127.0.0.1:8086/actuator/health` |
| payment | 8083 | `http://127.0.0.1:8083/actuator/health` |
| notification | 8084 | `http://127.0.0.1:8084/actuator/health` |
| admin | 8085 | `http://127.0.0.1:8085/actuator/health` |

각 서비스는 기본적으로 루프백 주소에서 실행합니다. 포트는 `SERVER_PORT`로 바꿀 수 있습니다.

초기 범위는 서비스별 기동, 개별 빌드와 상태 확인입니다. 업무 API, gateway의 실제 경로와 인증, DB·Kafka·모의 오픈뱅킹 연동은 후속 구현 범위입니다. 현재 설정은 로컬 검증용입니다.

서비스 경계는 [아키텍처 문서](../docs/architecture/overview.md)를 참고하세요.
