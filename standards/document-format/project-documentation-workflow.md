# 프로젝트 문서 작성 및 갱신 절차

## Scope

프로젝트 Markdown 문서의 작성과 갱신에 적용한다.

## 문서 배치와 파일명

프로젝트 문서는 해당 프로젝트 루트의 `docs/` 디렉터리에서 관리한다.

| Path | Requirement | Purpose | Description |
| --- | --- | --- | --- |
| `docs/DOCUMENTATION.md` | 필수 | 프로젝트 문서 안내 | |
| `docs/00-requirements/` | 필수 | 프로젝트 요구사항, 목표, 범위 등을 명시  | |
| `docs/01-*` ~ `docs/29-*` | 필요 시 생성 | 프로젝트 기준 문서 | 실제 구현과는 독립적인 내용 위주로 정리 |
| `docs/30-*` ~ | 필요 시 생성 | 실제 구현 내용을 정리한 문서 | 변경 가능성이 높은 내용 위주로 정리 |

- `docs/01-*` ~ `docs/29-*` 는 상세 구현에 의존성이 없는 독립적인 성격의 문서들을 정의한다.
- `docs/30-*` ~ 는 실제 구현된 구조와 동작 등을 문서화한다.
- Markdown 파일명은 `UPPER_SNAKE_CASE`, 확장자는 `.md`로 쓴다. 예: `CONFIGURATION_CONTRACT.md`.

## `00-requirements/` 문서 구성 예시

아래 목록은 예시이며, 실제 구성은 각 프로젝트에서 정한다.

| File | Purpose |
| --- | --- |
| `SPEC.md` | 제품 기능, 범위 및 제약 조건 |
| `AUTHENTICATION.md` | 인증 원칙 및 운영 환경의 인증 정책 |
| `CONFIGURATION.md` | 런타임 설정 원칙과 설정을 읽는 방식 |
| `DEPENDENCIES.md` | 의존성 및 패키지 관리 정책 |
| `ENVIRONMENTS.md` | 개발 환경 및 애플리케이션 실행 환경의 기준 |

## 문서 목록 관리

프로젝트 문서 전체 목록은 `docs/DOCUMENTATION.md`에서 관리한다.

### `docs/DOCUMENTATION.md` 예시

DOCUMENTATION.md 는 아래 샘플과 같이 구성한다.
DOCUMENTATION.md 내에 `문서 중복 방지, 변경 반영`, `문서 배치 기준` 지침이 반드시 정의되어야 한다.
샘플 내 문서 목록은 예시이며 실제 구성은 각 프로젝트에서 정한다.

```markdown
# 프로젝트 문서 안내

이 문서는 `(프로젝트 명)` 관련 문서 목록과 각 문서의 역할을 정의한다.

## 문서 중복 방지, 변경 반영

- 동일한 규칙 또는 정보는 각 문서별로 중복 정의하지 않고 하나의 문서에서 단일 기준으로 관리한다.
- 구현 변경은 관련 문서에 반영하고, 문서 목록은 실제 문서와 일치하도록 관리한다.

## 문서 배치 기준

- `docs/00-requirements/`: 필수 경로. 프로젝트 목표, 범위, 요구사항을 정리한다.
- `docs/01-*` ~ `docs/29-*`: 필요시 생성. 상세 구현과 독립적인 프로젝트 기준을 정리한다.
- `docs/30-*` 이상: 필요시 생성. 실제 구현의 구조와 동작 등 구현에 따라 달라지는 상세 내용을 정리한다.

## 문서 목록

### `00-requirements/`

- `SPEC.md`: 제품 기능, 범위 및 제약 조건
- `AUTHENTICATION.md`: 인증 원칙 및 운영 인증 정책
- `CONFIGURATION.md`: 런타임 설정 원칙 및 설정을 불러오는 규칙
- `DEPENDENCIES.md`: 의존성 및 패키지 관리 정책
- `ENVIRONMENTS.md`: 개발 및 실행 환경의 기준

### `30-application/`

- `APPLICATION_DESIGN.md`: 애플리케이션 구조와 구성 요소별 역할
- `CODING_CONVENTION.md`: 로그 메시지와 오류 처리 작성 규칙

### 31-data/`

- `DATA_MODEL.md`: 문서 처리 결과와 상태를 저장하는 데이터 구조

### `32-dependencies/`

- `PYTHON_PACKAGING.md`: Python 의존성 파일의 역할과 오프라인 패키징 절차
- `UPDATE_WHEELS.md`: 의존성 변경 시 wheel 파일을 갱신하는 절차

### `33-runtime/`

- `AUTHENTICATION_PROFILES.md`: 환경과 서비스별 인증 방식
- `CONFIGURATION_CONTRACT.md`: 설정 키, 허용 값 및 기본값

### `40-ai/`

- `AI_FEATURES.md`: 지원하는 임베딩 서비스와 요청 처리 방식

### `50-validation/`

- `ACCEPTANCE.md`: 문서 처리, 설정, 실행 및 배포의 검증 기준
```
