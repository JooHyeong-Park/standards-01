# Databricks PySpark 코딩 규약

## Scope

- Databricks Job에서 실행하는 배치 및 스트리밍 PySpark 코드에 적용한다.
- Python 코드 작성 규칙과 Databricks 패키지 구조 표준을 함께 적용한다.
- Bundle 배치, 체크포인트와 트리거 설정, 쿼리 재시작 절차는 다루지 않는다.

## Job 실행

- Job 진입점에서 설정을 검증하고 `SparkSession`을 준비한다.
- 세션이 필요한 함수에는 `SparkSession`을 인자로 넘긴다. 각 함수에서 세션을 따로 만들지 않는다.

## DataFrame 변환

- 변환 함수는 DataFrame을 받아 변환된 DataFrame을 반환한다. 그 안에서 원본을 읽거나, 결과를 쓰거나, 스트리밍 쿼리를 시작하지 않는다.
- 같은 처리를 할 수 있으면 Python UDF보다 Spark 내장 함수를 쓴다. 예: JSON 필드 추출에는 `from_json`을 먼저 검토한다.
- `collect()`나 `toPandas()`를 쓰기 전에 결과가 드라이버 메모리에 들어갈 만큼 작은지 확인한다. 크기를 알 수 없는 데이터는 드라이버로 가져오지 않는다.

## SQL 실행

- `spark.sql()`로 실행하는 SQL 문은 한 줄이어도 별도 `.sql` 파일에 둔다. Job은 파일을 읽어 실행한다.
- `F.col(...)`에 넘기는 컬럼명이나 `F.expr(...)`에 넘기는 개별 식은 별도 파일로 옮기지 않는다.
- 실행 시 받는 값을 SQL 문자열에 직접 붙이지 않는다. 대상 Databricks Runtime이 지원하면 parameter marker로 값을 넘긴다.

## Verification

- DataFrame 변환은 작은 입력을 실제 Spark에서 실행해 기대 결과와 비교한다. 설정 검증이나 JSON 직렬화처럼 Spark가 필요 없는 코드는 별도로 테스트한다.
- Job 실행 환경에서 `.sql` 파일을 읽을 수 있는지 확인한다.

## References

- Azure Databricks — Python script task
  - <https://learn.microsoft.com/en-us/azure/databricks/jobs/python-script>
- Azure Databricks — User-defined functions
  - <https://learn.microsoft.com/en-us/azure/databricks/udf/>
- Azure Databricks — Parameter markers
  - <https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-parameter-marker>
- Apache Spark — `collect()`
  - <https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.collect.html>
- Apache Spark — `toPandas()`
  - <https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.toPandas.html>
- Apache Spark — Testing PySpark
  - <https://spark.apache.org/docs/latest/api/python/getting_started/testing_pyspark.html>
