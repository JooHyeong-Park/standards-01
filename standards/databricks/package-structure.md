# Databricks 패키지 구조 표준

## Scope

- Databricks Job의 실행 스크립트와 Python 패키지의 배치에 적용한다.
- 패키지 간 참조 방향은 이 표준에서 정한다. Job 이름, Wheel 빌드 방법, 커넥터 선택은 범위에서 제외한다.

## 소스와 의존성

- Python 소스, Job 실행 스크립트, 테스트는 모두 `src/` 아래에 둔다.
- 테스트는 배포 Wheel에 포함하지 않는다.
- 다른 Databricks 프로젝트가 재사용할 코드는 `databricks_base`에 둔다.
- `databricks_base`는 업무 패키지에 의존하지 않는다. 업무 패키지는 `databricks_base`를 참조할 수 있다.

## 코드 배치 기준

### `databricks_base`

| Path | Responsibility | Description |
| --- | --- | --- |
| `config/` | YAML 파일을 읽고 병합한 뒤 검증 모델에 전달 | |
| `contracts/` | 여러 Databricks 프로젝트에서 사용하는 설정 모델과 검증 규칙(트리거, 실행 주기, 체크포인트 등) | |
| `infrastructure/` | 여러 Databricks 프로젝트가 재사용하는 외부 시스템 연결, 인증 및 데이터 송수신 | |

### 업무 패키지

| Path | Responsibility | Description |
| --- | --- | --- |
| `contracts/` | 여러 Job이 공유하는 메시지 형식과 메타데이터 정의 | |
| `infrastructure/` | 외부 시스템 연결, 인증 및 데이터 송수신 | `databricks_base` 에 구현되어 있지 않거나 프로젝트 고유의 외부 연동 방식이 있을 때만 추가 |
| `jobs/<소스 식별자>/` | Job별 실행 스크립트, 처리 흐름, 설정 모델과 검증 규칙 | |
| `service/` | 여러 Job이 공유하는 처리 흐름 | 선택 사항. 같은 처리 순서와 정책을 공유할 때만 추가 |

- **Job 간 의존성**
  - Job은 다른 Job의 모듈을 직접 참조하지 않는다.
  - 공통 모듈은 개별 Job을 참조하지 않는다.
- **Job 실행 진입점**
  - 각 Python script task는 해당 Job 디렉터리 안의 실행 스크립트를 지정한다.

## 적용 예시: `databricks-stream`

```text
databricks-stream/
├── bundle/
│   ├── config/
│   └── resources/
├── src/
│   ├── databricks_base/
│   │   ├── config/
│   │   ├── contracts/
│   │   └── infrastructure/
│   │       └── event_hub/
│   └── databricks_stream/
│       ├── contracts/
│       └── jobs/
│           ├── eh_ingest_sample_01/
│           └── eh_publish_sample_01/
├── databricks.yml
├── pyproject.toml
└── README.md
```
