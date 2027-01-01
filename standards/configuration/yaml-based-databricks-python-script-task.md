# Databricks Python Script Task YAML 기반 설정 표준

## Scope

- Databricks Bundle에서 배포하는 Python Script Task의 YAML 실행 설정에 적용한다.
- Notebook Task, Python Wheel Task, Bundle 자체의 설정 스키마와 DB 기반 설정 조회에는 적용하지 않는다.

## 설정 파일 배치

- **필수:** Bundle target별로 실행 설정을 구분한다. 각 target에 지정한 설정 경로는 실제 배포된 파일과 일치해야 한다.
- **권장:** `bundle/config/<target>/<job-key>.yml`에 배치한다. `<job-key>`는 `resources.jobs`의 키를 사용한다. 디렉터리 구조, 파일명, `.yml` 확장자는 권장 사항이다.

## 설정 파라미터 전달

- 설정용 Job 파라미터와 Python 옵션 이름은 `--`를 제외하고 일치시킨다.
- Python Script Task에는 Job 파라미터가 자동 전달되지 않는다. `spark_python_task.parameters`에서 `{{job.parameters.<name>}}`으로 명시적으로 참조한다.

| Job Parameter | Python Option | Requirement | Value |
| --- | --- | --- | --- |
| `config_location` | `--config_location` | 필수 | 기본 YAML 경로. 여러 경로는 쉼표로 구분하고 입력 순서를 유지한다. |
| `config_override_location` | `--config_override_location` | 실행별 변경을 지원할 때 사용 | Override YAML 경로 하나. 값이 비어 있으면 적용하지 않는다. |

아래 예시에서 `${workspace.file_path}`와 `${bundle.target}`은 Bundle 치환식이며 YAML 로더가 처리하는 표현식이 아니다.

```yaml
# Job 정의 일부
parameters:
  - name: config_location
    default: ${workspace.file_path}/bundle/config/${bundle.target}/example_job.yml
  - name: config_override_location
    default: ""
tasks:
  - task_key: run
    spark_python_task:
      parameters:
        - "--config_location={{job.parameters.config_location}}"
        - "--config_override_location={{job.parameters.config_override_location}}"
```

## YAML 읽기, 병합, 검증

- 각 파일의 최상위는 매핑(`키: 값`)이어야 한다. 잘못된 YAML이나 같은 매핑 안의 중복 키는 오류로 처리한다.
- 기본 파일은 입력 순서대로 병합한다. Override 파일을 지정하면 마지막에 병합한다.
- 같은 키의 두 값이 모두 매핑이면 하위 키를 재귀적으로 병합한다. 그 외에는 목록을 포함해 나중 파일의 값으로 교체한다.
- 병합한 설정은 현재 실행에만 적용한다. 원본 파일이나 Job 파라미터 기본값에 다시 쓰지 않는다.
- 읽기와 병합은 [공통 로더](../databricks/package-structure.md)에 둔다. 개별 파일마다 완성된 설정을 요구하지 않고, 병합 후 실행할 Task의 설정 모델로 필수 값과 타입, 제약을 검증한다. 검증에 실패하면 업무 처리를 시작하지 않는다.

## References

- Azure Databricks — Configure task parameters
  - <https://learn.microsoft.com/en-us/azure/databricks/jobs/task-parameters>
- Azure Databricks — Substitutions and variables in Declarative Automation Bundles
  - <https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/variables>
