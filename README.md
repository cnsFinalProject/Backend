# 바로바로 Backend

바로바로(Borrow, 코드명 BR)는 개인 간 차용의 합의·서명·송금·상환을 문서번호 하나로 잇는 서비스입니다.

| 경로 | 내용 |
| --- | --- |
| `backend/` | 7개 Spring Boot 애플리케이션과 Gradle Wrapper |
| `docs/` | 프로젝트 기준, 서비스 경계, 협업 규칙 |
| `infra/` | 로컬 통합 실행과 배포 작업 위치 |
| `data/` | 모의 데이터와 DB 작업 위치 |

[프로젝트 기준](docs/project-context.md)과 [서비스 경계](docs/architecture/overview.md)를 먼저 읽으세요. [백엔드 실행 방법](backend/README.md)에는 서비스별 명령과 포트가 있습니다.

작업은 `develop`에서 분기하고 리뷰를 거쳐 합칩니다. 브랜치·커밋·PR 형식은 [협업 규칙](docs/협업규칙.md)을 따릅니다.
