# Agent OS 하네스 설정

## 공통 설정

- 대상 하네스 디렉터리는 실행할 때 지정한다.
- `STANDARDS_DOCUMENTS_DIR`: 표준 Markdown 문서가 있는 디렉터리.
- `STANDARDS_INDEX_FILE`: 표준 인덱스 파일. `STANDARDS_DOCUMENTS_DIR` 아래의 `index.yml`을 가리킨다.

## 설정 작업

### 표준 경로 변수화

**실행 시점:** 기존 경로가 하드코딩된 하네스를 변수 기반으로 전환할 때 한 번 실행한다.

| 기존 표기 | 변경 표기 |
| --- | --- |
| `agent-os/standards/index.yml` | `${STANDARDS_INDEX_FILE}` |
| `agent-os/standards/` | `${STANDARDS_DOCUMENTS_DIR}/` |
| `@agent-os/standards/<파일>` | `${STANDARDS_DOCUMENTS_DIR}/<파일>` |

Markdown의 `@`는 변수를 확장하지 않는다. 하네스를 사용하는 환경에서 변수를 해석하고, 참조에는 실제 파일 경로를 사용한다.

**실행 방법:** `/path/to/harness`를 대상 Markdown 파일 3개가 있는 디렉터리로 바꾼 뒤 실행한다.

```sh
python3 - "/path/to/harness" <<'PY'
from pathlib import Path
import sys

harness_dir = Path(sys.argv[1])
files = (
    harness_dir / "discover-standards.md",
    harness_dir / "index-standards.md",
    harness_dir / "inject-standards.md",
)
originals = {path: path.read_bytes() for path in files}
replacements = (
    (b"agent-os/standards/index.yml", b"${STANDARDS_INDEX_FILE}"),
    (b"@agent-os/standards/", b"${STANDARDS_DOCUMENTS_DIR}/"),
    (b"agent-os/standards/", b"${STANDARDS_DOCUMENTS_DIR}/"),
    (b"Add @ file paths", b"List file paths"),
)

for path, original in originals.items():
    updated = original
    for old, new in replacements:
        updated = updated.replace(old, new)
    if updated != original:
        path.write_bytes(updated)
PY
```
