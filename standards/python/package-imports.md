# Python 패키지 참조 규약

## Scope

- Python 패키지 내부의 모듈 참조와 외부 소비자에게 제공하는 import 경로에 적용한다.
- `__init__.py` 작성 규칙은 일반 패키지에 적용한다. Namespace package에 초기화 파일을 일괄 추가하지 않는다.

## Principles

- 내부 구현이 자신을 재노출하는 패키지에 의존하지 않도록 해 순환 참조를 방지한다.
- 한 기능을 가져올 때 사용하지 않는 다른 기능의 의존성까지 로딩하지 않도록 한다.
- 구현 파일의 이름이나 위치가 바뀌어도 외부 소비자가 수정할 import 경로를 최소화한다.

## 참조 방향

- **내부:** 같은 기능을 구현하는 모듈끼리는 필요한 이름을 정의한 모듈에서 직접 가져온다. 상대 import를 권장한다.
- **외부:** 해당 기능을 제공하는 패키지의 `__init__.py`에서 재노출한 이름을 절대 import로 가져오는 방식을 권장한다. 재노출로 불필요한 의존성이 생기면 모듈을 직접 참조할 수 있다.
- [공유 상수](constants.md)는 개별 이름을 재노출하지 않고 `constants` 모듈을 직접 참조하는 방식을 권장한다.

```python
# common/config/yaml/model.py 내부
from .loader import load_yaml
```

```python
# common/config/yaml/__init__.py
from .model import ConfigModel

__all__ = ["ConfigModel"]
```

```python
# 외부 소비자
from common.config.yaml import ConfigModel
```

## `__init__.py` 작성

- 외부 제공 대상이 없으면 비워 두거나 모듈 docstring만 작성한다.
- 설명, 명시적 재노출, `__all__` 선언만 둔다. 함수와 클래스는 구현 모듈에 정의한다.
- 재노출할 때는 제공하는 이름을 `__all__`에 모두 명시한다. 재노출하지 않으면 빈 목록을 작성할 필요가 없다.
- `__all__`은 `import *`로 가져올 이름을 정한다. 명시적 import를 차단하지 않는다. 소비자 코드에서는 `import *`를 피한다.
- 기능을 직접 소유하는 패키지에서 재노출하는 것을 권장한다. 같은 이름을 여러 상위 패키지에서 반복해서 재노출하지 않는 것을 원칙으로 한다.

## 의존성 로딩

- 일반 패키지의 하위 모듈을 직접 가져와도 상위 `__init__.py`가 먼저 실행된다. 위 예시에서 `common.config.constants`를 독립적으로 사용하려면 `common`과 `common.config`에서 YAML 구현을 가져오지 않는다.
- import는 모듈 상단에 둔다. 선택적 라이브러리나 특정 실행 환경에서만 필요한 의존성은 해당 기능을 호출할 때 가져올 수 있다.
- 순환 참조가 발생하면 import 순서를 바꾸거나 함수 안으로 옮기기 전에 참조 방향을 바로잡는다.
- import 시 실행 작업에 관한 기준은 [Python 코딩 규약](coding-conventions.md)을 따른다.

## References

- Python — The import system
  - <https://docs.python.org/3/reference/import.html#regular-packages>
- Python — Importing * From a Package
  - <https://docs.python.org/3/tutorial/modules.html#importing-from-a-package>
