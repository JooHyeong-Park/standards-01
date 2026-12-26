# 쉘 스크립트 작성 표준

## Scope

- 인프라 운영 절차에 사용하는 Bash와 PowerShell 코드에 적용한다.

## Implementation Rules

- 스크립트 실행에 필요한 CLI 외에 추가 Util, Extension 설치를 요구하지 않는다.
  - 만약 정말 필요한 별도 Util 이 있다면 스크립트 상단 주석에 명확하게 고지한다.
- 불필요한 usage 함수나 argument parser 를 두지 않는다.

## Variables

- 사용자가 입력할 변수는 스크립트 상단에 모은다.
- 논리적으로 연관된 변수는 연속해서 배치하고, 각 묶음은 빈 줄로 구분한다.
- 논리적으로 연관된 변수에는 그 묶음을 나타내는 공통 접두사를 사용한다.
- 변수명은 약어 등으로 줄이지 않고 Full Name 으로 값의 의미가 드러나게 쓴다.
- 변수의 값은 상수의 경우 작은따옴표로, 다른 변수 값을 참조하는 경우 큰따옴표로 묶는다.
- Bash에서 변수를 참조할 때는 `$AZURE_SUBSCRIPTION_ID` 대신 `${AZURE_SUBSCRIPTION_ID}`처럼 중괄호를 사용한다.

```bash
AZURE_SUBSCRIPTION_ID='<Subscription ID>'
AZURE_RESOURCE_GROUP_NAME='<Resource Group Name>'

AZURE_RESOURCE_GROUP_ARM_RESOURCE_ID="/subscriptions/${AZURE_SUBSCRIPTION_ID}/resourceGroups/${AZURE_RESOURCE_GROUP_NAME}"
```

```powershell
$AzureSubscriptionId = '<Subscription ID>'
$AzureResourceGroupName = '<Resource Group Name>'

$AzureResourceGroupArmResourceId = "/subscriptions/$AzureSubscriptionId/resourceGroups/$AzureResourceGroupName"
```

## Multiline Commands

- 명령을 여러 줄로 나눌 때는 서로 관련된 옵션을 한 줄에 묶을 수 있다.

```bash
az identity show \
  --subscription "${AZURE_SUBSCRIPTION_ID}" --resource-group "${AZURE_RESOURCE_GROUP_NAME}" \
  --name "${AZURE_MANAGED_IDENTITY_NAME}" \
  --query id --output tsv
```

## Log Messages

실행 중 어느 단계에 있는지, 실패했다면 어디서 멈췄는지 확인할 수 있도록 주요 단계와 오류를 로그에 남긴다.

- 메시지는 `[INFO]`, `[WARN]`, `[DEBUG]` 등 적합한 level prefix로 시작한다. `]` 뒤에는 ASCII 공백 하나를 둔다.
- 메시지에 삽입하는 동적 값은 작은따옴표로 감싼다.
- Bash는 `echo` 또는 `printf`, PowerShell은 `Write-Host`를 호출 위치에서 직접 사용한다.
- 로그는 명령 결과와 섞이지 않게 출력한다.

```bash
echo '[INFO] Checking resource group' >&2
printf '[INFO] Resource group: %s\n' "'${AZURE_RESOURCE_GROUP_NAME}'" >&2
```

```powershell
Write-Host "[INFO] Resource group: '$AzureResourceGroupName'"
```
