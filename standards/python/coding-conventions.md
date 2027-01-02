# Python 코딩 규약

## Scope

- Python 소스 코드에 적용한다.
- Databricks/PySpark 전용 규칙과 배포 설정은 다루지 않는다.

## 이름과 타입

- 변수·매개변수·함수는 이름만 봐도 용도를 알 수 있게 짓는다.
- 이름을 임의로 줄여 쓰지 않는다. `evt_cnt` 대신 `event_count`, `cfg` 대신 `config`를 쓴다.
- `event_id`, `api_url`처럼 널리 쓰이는 기술 약어는 허용한다.
- 다른 모듈에서 쓰는 함수·메서드는 정의할 때 `host: str`처럼 각 매개변수에 타입을 적고, `-> Connection`처럼 반환 타입을 적는다. `self`, `cls`는 제외한다.
- 같은 모듈에서만 쓰는 보조 함수의 타입 표기는 선택 사항이다.

## 호출과 초기화

- 함수에 넘기는 값만 보고 용도나 단위를 알기 어려우면 이름을 붙여 호출한다.
  아래 예에서 `30`은 `timeout_seconds=30`으로 쓰고, 역할이 분명한 `"db.example.com"`은 그대로 넘긴다.

```python
def connect(host: str, timeout_seconds: int) -> Connection:
    ...

connect("db.example.com", timeout_seconds=30)
```

- 모듈을 import할 때 외부 시스템에 연결하거나 파일을 쓰거나 Job을 실행하지 않는다.
- 패키지 내부 참조와 외부 재노출은 [패키지 참조 규약](package-imports.md)을 따른다.

## 값과 예외

- 상수의 선정, 배치와 참조는 [상수 관리 규약](constants.md)을 따른다.
- `0`, `False`, 빈 값과 `None`을 구분해야 할 때는 `is None` 또는 `is not None`을 쓴다.
- `try` 블록은 처리하려는 예외가 발생할 수 있는 코드로 좁힌다.
- 다른 예외로 바꿔 던질 때는 `raise ... from error`로 원래 예외를 남긴다.

## 주석과 docstring

- 주석에는 코드만 보고 알기 어려운 이유나 제약을 적는다.
- 보충 설명은 `# =>`, 여러 조건에 따른 동작은 `# -`로 시작하는 목록을 권장한다.
- 구현 모듈의 역할은 파일 첫머리에 docstring으로 설명한다. 패키지 초기화 파일은 [패키지 참조 규약](package-imports.md)을 따른다.
- 모듈·클래스·함수의 docstring은 설명이 한 줄이어도 여는 `"""`와 닫는 `"""`를 각각 별도 줄에 둔다.
- docstring에는 타입 힌트에 명시한 매개변수와 반환값의 타입을 다시 적지 않는다.
- 타입 힌트만으로 알 수 없는 입력값의 허용 범위, 반환값의 의미, 함수가 변경하는 대상, 예외가 발생하는 조건을 필요한 경우 설명한다.

```python
def select_recipients(enabled: bool | None) -> list[str]:
    """
    알림 수신 설정에 따라 사용자 ID 조회

    Args:
        enabled:
            - True: 알림을 켠 사용자만 조회
            - False: 알림을 끈 사용자만 조회
            - None: 모든 사용자 조회
    """
    ...
```

## Verification

- Ruff를 쓰는 프로젝트에서는 로컬에서 `ruff check`와 `ruff format --check`를 실행한다.
- Ruff는 개발 전용 도구로 관리한다. 런타임 의존성이나 배포 패키지에 포함하지 않는다.
- 코드 리뷰에서는 이름만으로 용도를 알 수 있는지, 다른 모듈에서 쓰는 함수·메서드에 타입을 적었는지, 필요한 예외만 처리하는지 확인한다.

## References

- PEP 8 — Style Guide for Python Code
  - <https://peps.python.org/pep-0008/>
- PEP 257 — Docstring Conventions
  - <https://peps.python.org/pep-0257/>
- Python Typing Specification
  - <https://typing.python.org/en/latest/spec/>
- Ruff
  - <https://docs.astral.sh/ruff/>
