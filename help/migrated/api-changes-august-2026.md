---
description: ALM의 API 변경 사항
jcr-language: en_us
title: Adobe Learning Manager 2026년 8월 릴리스의 API 변경 사항
product_v2:
  - id: ed12e5b7-96e3-45e7-a17f-de222065ebcb
    internal-label: Learning Manager
source-git-commit: f00d2be7e631c4c16cde39f504897731a12acd37
workflow-type: tm+mt
source-wordcount: '4879'
ht-degree: 2%
---

# Adobe Learning Manager 2026년 8월 릴리스의 API 변경 사항

## Adobe Learning Manager의 사용자 그룹 관리 API

이 릴리스에는 프로그래밍 방식으로 사용자 지정 사용자 그룹을 관리하기 위한 관리자 범위 공개 API 엔드포인트 세 개가 새로 추가되었습니다. 관리 앱을 사용하지 않고 사용자 정의 사용자 그룹을 만들고, 이름을 바꾸고, 삭제할 수 있습니다. 이를 통해 ID 또는 프로비저닝 워크플로의 일부로 그룹 관리를 자동화할 수 있습니다.

이러한 엔드포인트는 사용자 정의 사용자 그룹에서만 작동합니다. 모든 사용자 그룹 및 자동 생성된 사용자 그룹과 같은 시스템 관리 그룹은 API 응답에서 readOnly: true를 가지며 이러한 끝점을 통해 수정하거나 삭제할 수 없습니다.

API 인증 요구 사항은 [Adobe Learning Manager API 인증](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual#authentication-using-oauth-20)을 참조하세요.

### 사용자 그룹 API 끝점

세 엔드포인트 모두 쓰기 권한(ROLE_ADMIN)이 있는 관리자 액세스 토큰이 필요합니다.

| **메서드** | **경로** | **작업** | **성공 코드** |
|---|---|---|---|
| POST | /primeapi/v2/userGroups | 사용자 정의 사용자 그룹 만들기 | 201 생성됨 |
| PUT | /primeapi/v2/userGroups/{id} | 그룹 이름 또는 설명 업데이트 | 200 확인 |
| DELETE | /primeapi/v2/userGroups/{id} | 사용자 정의 사용자 그룹 삭제 | 204 내용 없음 |

### **일반 요청 헤더**

세 엔드포인트 모두에 다음 헤더가 필요합니다.

```
Authorization: Bearer \<access-token\>
X-acap-user: \<user-id\>
X-acap-account: \<account-id\>
X-acap-caller-role: ROLE_ADMIN
Content-Type: application/vnd.api+json
Accept: application/vnd.api+json
```

### **사용자 그룹 만들기**

```
POST /primeapi/v2/userGroups
```

초기 멤버 목록을 사용하여 새 사용자 정의 사용자 그룹을 만듭니다. 그룹은 즉시 책임자 앱에서 사용할 수 있습니다.

#### **요청 본문**

```
{
  "name": "Marketing Team",
  "description": "Custom user group for marketing onboarding",
  "data": [
    { "type": "user", "id": "11282373" },
    { "type": "user", "id": "11282374" }
  ]
}
```

#### **매개 변수 요청**

| **매개 변수** | **필수** | **유형** | **설명** |
|---------------|--------------|----------|-------------------------------------------------------------------------------------|
| name | 예 | 문자열 | 그룹의 표시 이름입니다. 비어 있거나 공백 전용이 아니어야 합니다. |
| 설명 | 아니오 | 문자열 | 그룹 목적에 대한 선택적 설명입니다. |
| 데이터 | 예 | 배열 | 초기 멤버 목록입니다. 최소 1개 품목, 최대 100개 품목. |
| data[].type | 예 | 문자열 | &quot;user&quot;여야 합니다. 다른 리소스 유형은 허용되지 않습니다. |
| data[].id | 예 | 문자열 | 숫자 사용자 ID 문자열입니다. 사용자는 계정에 속해 있어야 하며 활성 상태여야 합니다. |

>[!NOTE]
>
>데이터 배열은 만들 때만 초기 멤버 목록을 설정하는 데 사용됩니다. 생성 후 멤버를 추가하거나 제거하려면 기존 사용자 그룹 멤버십 끝점을 사용합니다.

#### **응답 201 생성됨**

```
{
  "links": {
    "self": "https://<host>/primeapi/v2/userGroups"
  },
  "data": {
    "id": "2769204",
    "type": "userGroup",
    "attributes": {
      "dateCreated": "2026-06-04T14:19:53.000Z",
      "description": "Custom user group for marketing onboarding",
      "name": "Marketing Team",
      "readOnly": false,
      "userCount": 2
    }
  }
}
```

#### **유효성 검사 규칙 POST**

| **#** | **유효성 검사** | **오류 코드** | **트리거** |
|-------|-------------------------------------------------------|----------------------------------------------------------|------------------------------------------------|
| 1 | 이름이 있지만 비어 있지 않습니다. | USERGROUP_CREATE_NAME_REQUIRED | 이름 생략 또는 공백 전용 |
| 2 | 데이터에 사용자가 1명 이상 포함되어 있음 | USERGROUP_CREATE_USERS_REQUIRED | 데이터가 없거나 비어 있음 배열 |
| 3 | 데이터에 100명 이하의 사용자가 포함되어 있음 | USERGROUP_USERS_MAX_LIMIT_EXCEEDED | 데이터에 100개 이상의 항목[] |
| 4 | 모든 사용자 ID는 숫자 문자열입니다 | INVALID_USER_IDS | 데이터[].id에 숫자가 아닌 문자열이 있습니다. |
| 5 | 모든 사용자가 계정에 있으며 활성 상태입니다. | INVALID_USER_IDS / USERGROUP_CREATE_USERS_NOT_IN_ACCOUNT | 사용자를 찾을 수 없거나 활성 상태가 아님 |
| 6 | 계정이 사용자 지정 그룹 제한에 도달하지 않았습니다. | 400 | 사용자 정의 그룹에 대한 계정 수준 제한 초과 |

### **사용자 그룹 업데이트**

```
PUT /primeapi/v2/userGroups/{id}
```

기존 사용자 정의 사용자 그룹의 이름 및/또는 설명을 업데이트합니다. 이 끝점은 그룹 멤버를 추가하거나 제거할 수 없습니다.

두 필드 중 하나는 생략할 수 있으며, 필드를 생략하면 현재 값이 변경되지 않습니다. 설명을 위해 null을 전달하면 설명이 지워집니다. 이름에 대한 빈 문자열 전달이 거부되었습니다.

#### **요청 본문**

```json
{
  "name": "Updated Group Name",
  "description": "Updated description text"
}
```

#### **매개 변수 요청**

| **매개 변수** | **필수** | **유형** | **설명** |
|---------------|--------------|----------|---------------------------------------------------------------------------|
| name | 예 | 문자열 | 새 표시 이름입니다. 제공된 경우 비워 둘 수 없습니다. 변경하지 않으려면 생략합니다. |
| 설명 | 아니오 | 문자열 | 새로운 설명. 지울 Null을 전달합니다. 변경하지 않으려면 생략합니다. |

#### **응답 200 확인**

```
{
  "data": {
    "type": "userGroup",
    "id": "2767870",
    "attributes": {
      "name": "Updated Group Name",
      "description": "Updated description text",
      "readOnly": false,
      "state": "Active",
      "userCount": 3
    }
  }
}
```

#### **유효성 검사 규칙 PUT**

| **#** | **유효성 검사** | **오류 코드** | **트리거** |
|-------|-------------------------------------|----------------------------------------|----------------------------------------------------------|
| 1 | 데이터가 null이거나 없습니다. | USERGROUP_UPDATE_USERS_NOT_ALLOWED | 멤버 자격 변경을 시도하는 호출자가 null이 아닌 데이터를 전달했습니다. |
| 2 | 제공된 경우 이름은 비어 있지 않습니다. | USERGROUP_UPDATE_NAME_BLAN | 공백 전용 문자열로 보낸 이름 |
| 3 | 이 계정에 그룹이 있습니다. | INVALID_USER_GROUP_ID | 알 수 없는 {id} 경로 매개 변수 |
| 4 | 그룹이 아직 삭제되지 않음 | DELETED_USERGROUP | 그룹이 이전에 삭제되었습니다. |
| 5 | 그룹 읽기 전용이 false임 | READ_ONLY_USERGROUP | 시스템 관리 그룹 |
| 6 | 그룹은 사용자 정의(시스템 아님) 유형입니다. | USERGROUP_UPDATE_OPERATION_NOT_ALLOWED | 시스템 내부 그룹 유형 |

### **사용자 그룹 삭제**

```
DELETE /primeapi/v2/userGroups/{id}
```

지정된 사용자 정의 사용자 그룹을 삭제된 것으로 표시합니다. 그룹 레코드는 영구적으로 제거되지 않으며, 그 상태가 DELETED로 설정되어 있어 관리 앱에 표시되지 않고 새 구성에서 사용할 수 없습니다. 그룹 ID를 다시 사용할 수 없습니다.

#### **요청 예**

```
DELETE /primeapi/v2/userGroups/2767870
Authorization: Bearer <access-token>
X-acap-user: <user-id>
X-acap-account: <account-id>
X-acap-caller-role: ROLE_ADMIN
```

#### **응답 204 내용 없음**

응답 본문이 비어 있습니다.

>[!NOTE]
>
>DELETE은 멱등 행렬이 아닙니다. 두 번째 DELETE 요청을 동일한 그룹 ID로 전송하면 204가 아닌 DELETED_USERGROUP 코드와 함께 400 오류가 반환됩니다. 400 DELETED_USERGROUP 응답을 그룹이 이미 삭제되었음을 확인하는 응답으로 취급합니다. 일괄 삭제는 지원되지 않습니다. 각 그룹에는 별도의 DELETE 요청이 필요합니다.

#### **유효성 검사 규칙 DELETE**

| **#** | **유효성 검사** | **오류 코드** | **트리거** |
|-------|-------------------------------------|----------------------------------------|---------------------------------------------------|
| 1 | 이 계정에 그룹이 있습니다. | INVALID_USER_GROUP_ID | 알 수 없는 {id} 경로 매개 변수 |
| 2 | 그룹이 아직 삭제되지 않음 | DELETED_USERGROUP | 이미 [삭제된 항목] 상태인 그룹에서 DELETE 반복 |
| 3 | 그룹 읽기 전용이 false임 | READ_ONLY_USERGROUP | 시스템 관리 그룹 |
| 4 | 그룹은 사용자 정의(시스템 아님) 유형입니다. | USERGROUP_UPDATE_OPERATION_NOT_ALLOWED | 시스템 내부 그룹 유형 |

## Adobe Learning Manager의 외부 학습 API

이 릴리스에는 외부 학습 기능에 대한 다섯 개의 새로운 학습자 범위 API 끝점이 추가됩니다. 이러한 끝점을 통해 학습자는 모바일 앱, 통합 HR 시스템 또는 사용자 정의 학습 포털과 같이 프로그래밍 방식으로 외부 학습 제출을 생성, 검색 및 업데이트할 수 있습니다.

API를 통한 외부 학습 워크플로는 학습자 앱의 워크플로를 반영합니다. 학습자가 교육 세부 정보와 선택적 증명 문서를 제출하고, 직접 관리자가 제출 내용을 검토하라는 알림을 받으며, 승인 시 기록이 학습자의 성적 증명서에 나타납니다.

다섯 개의 모든 엔드포인트는 학습자 범위입니다. 학습자는 자신의 제출물에만 액세스할 수 있습니다. 학습자가 다른 학습자의 데이터에 액세스하려고 하면 API에서 오류를 반환합니다.

API 인증 요구 사항은 [Adobe Learning Manager API 인증](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual#authentication-using-oauth-20)을 참조하세요.

### 외부 학습 API 끝점

모든 엔드포인트에는 학습자 액세스 토큰(ROLE_LEARNER)이 필요합니다.

| **메서드** | **경로** | **작업** | **성공 코드** |
|------------|---------------------------------------|----------------------------------|------------------|
| GET | /primeapi/v2/externalLearningSettings | 계정 양식 구성 가져오기 | 200 확인 |
| GET | /primeapi/v2/externalLearnings | 발신자의 제출 목록 표시 | 200 확인 |
| GET | /primeapi/v2/externalLearnings/{id} | 단일 제출 서류 가져오기 | 200 확인 |
| POST | /primeapi/v2/externalLearnings | 새 제출 서류 만들기 | 201 생성됨 |
| PUT | /primeapi/v2/externalLearnings/{id} | 보류 중인 제출 업데이트 | 200 확인 |

### 공통 요청 헤더

```
Authorization: Bearer <access-token>
X-acap-user: <user-id>
X-acap-account: <account-id>
X-acap-caller-role: ROLE_LEARNER
Accept: application/vnd.api+json
Content-Type: application/vnd.api+json (POST and PUT only)
```

### 제출 상태 수명 주기

| **상태** | **설정 기준** | **의미** | **학습자를 업데이트할 수 있습니까?** |
|------------|------------------|-----------------------------------------|-----------------------------|
| 보류 중 | 만들 때 시스템 | 관리자 검토 대기 중 | 예- PUT을 통해 |
| 승인됨 | 관리자 | 수락됨, 학습자 성적 증명서에 표시됨 | 아니오- PUT이 409를 반환합니다. |
| 거부됨 | 관리자 | 거부됨, 검토 주석이 첨부됨 | 아니요- 새 제출 서류 만들기 |

APPROVED 및 REJECTED 는 최종 상태입니다. 거부된 제출물은 다시 열 수 없습니다. 학습자는 새 제출물을 작성해야 합니다.

### 계정 양식 구성 가져오기

```
GET /primeapi/v2/externalLearningSettings
```

계정 수준 양식 구성을 반환합니다. 제출 양식을 렌더링하기 전에 이 끝점을 호출합니다. 응답은 표시할 필드(필수, 해당 데이터 유형 및 관리자가 구성한 사용자 정의 필드)를 정의합니다.

계속하기 전에 최상위 사용 속성을 확인하십시오. false인 경우, 이 계정에 대해 외부 학습 기능이 활성화되지 않아 제출 끝점에서 오류가 반환됩니다.

#### 응답 200 OK

```
{
  "data": {
    "id": "8627",
    "type": "externalLearningSettings",
    "attributes": {
      "enabled": true,
      "updatedAt": "2026-06-05T06:51:20.000Z",
      "coreFields": [
        { "id": "title", "type": "TEXT", "mandatory": true, "editable": false, "order": 0 },
        { "id": "description_notes", "type": "TEXT", "mandatory": false, "editable": true, "order": 1 },
        { "id": "date", "type": "TIMESTAMP", "mandatory": false, "editable": true, "order": 2 },
        { "id": "score", "type": "NUMBER", "mandatory": true, "editable": true, "order": 3 },
        { "id": "duration", "type": "TEXT", "mandatory": false, "editable": true, "order": 4 },
        { "id": "attachments", "type": "FILE_UPLOAD", "mandatory": true, "editable": true, "order": 5 }
      ],
      "customFields": [
        {
          "id": "960369b2-...",
          "type": "NUMBER",
          "mandatory": true,
          "order": 0,
          "label": { "en_US": "Employee Code" }
        },
        {
          "id": "3c6cc6d9-...",
          "type": "DROPDOWN",
          "mandatory": true,
          "order": 1,
          "label": { "en_US": "Department" },
          "options": [
            { "option_id": "opt_1", "label": { "en_US": "IT" } },
            { "option_id": "opt_2", "label": { "en_US": "HR" } },
            { "option_id": "opt_3", "label": { "en_US": "FIN" } }
          ]
        }
      ]
    }
  }
}
```

#### 핵심 필드 참조

| **필드 ID** | **유형** | **기본 필수** | **노트** |
|-------------------|-------------|-----------------------|----------------------------------------------------------------------------------------------------------|
| 직함 | 텍스트 | 예 | 교육 이름. 항상 출석하세요. 관리자가 비활성화할 수 없습니다. |
| description_notes | 텍스트 | 아니오 | 자유 텍스트 설명 또는 메모 |
| 날짜 | 타임스탬프 | 아니오 | 날짜 범위. 값 셰이프: { &quot;start_date&quot;: &quot;<ISO-Z>&quot;, &quot;end_date&quot;: &quot;<ISO-Z>&quot; }. 두 값 중 하나는 null일 수 있습니다. |
| 점수 | 번호 | 예 | 값 셰이프: { &quot;achieved_score&quot;: <number>, &quot;max_score&quot;: <number> }. 두 값은 모두 숫자여야 합니다.  max_score는 음수일 수 없습니다. |
| duration | 개체 | 아니오 | 예를 들어, { &quot;timeSpan&quot;: 8, &quot;period&quot;: &quot;HOURS&quot; } |
| 첨부 파일 | FILE_업로드 | 예 | 완료 증명. **내부 필드에 전달되지 않음**&#x200B;[] — 대신 최상위 submissionUrl 특성을 사용하십시오. |

사용자 지정 필드는 관리자가 정의하고 customFields[]에 반환됩니다. 해당 ID, 유형, 필수 플래그, 레이블 및 드롭다운 옵션은 계정 구성에 따라 다릅니다.

### 제출 목록

```
GET /primeapi/v2/externalLearnings
```

인증된 학습자가 제출한 항목의 페이지가 매겨진 목록을 ModifiedAt 내림차순(가장 최근에 수정된 항목 먼저)으로 정렬하여 반환합니다.

#### **쿼리 매개 변수**

| **매개 변수** | **기본값** | **최대** | **설명** |
|---------------|-------------|-------------|-------------------------------------------------------------------------------------------------------|
| 페이지[오프셋] | 0 | 5000 | 0 기반 레코드 오프셋입니다. |
| 페이지[제한] | 10 | 100 | 페이지당 레코드 수. 100보다 큰 값은 100으로 자동으로 고정됩니다. |
| ls_qp_status | — | — | 상태로 필터링합니다. 모든 결과는 생략합니다. 유효한 값: PENDING, APPROVED, REJECTED(대/소문자 구분 안 함). |

#### **응답 200 확인**

```
{
  "links": {
    "next": "/primeapi/v2/externalLearnings?page[offset]=10&page[limit]=10"
  },
  "data": [
    { "id": "1001", "type": "externalLearning", "attributes": { "status": "PENDING", ... } },
    { "id": "1002", "type": "externalLearning", "attributes": { "status": "APPROVED", ... } }
  ]
}
```

### 제출 서류 가져오기

```
GET /primeapi/v2/externalLearnings/{id}
```

인증된 학습자에게 속한 단일 제출에 대한 전체 기록을 반환합니다.

#### **응답 200 확인

```
{
  "data": {
    "id": "1001",
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "https://<cdn-url>/cert.pdf",
      "title": "Java Fundamentals Certification",
      "status": "PENDING",
      "creationSource": "LEARNER",
      "createdAt": "2026-04-14T08:30:00.000Z",
      "modifiedAt": "2026-04-16T11:45:00.000Z",
      "fields": [ "...resolved against live settings..." ]
    },
    "relationships": {
      "reviewerUser": { "data": null }
    }
  }
}
```

### 제출 서류 만들기

```
POST /primeapi/v2/externalLearnings
```

보류 중 상태에서 새 외부 학습 제출을 만듭니다. 계정 설정에 정의된 모든 필수 필드가 포함되어야 합니다. POST이 성공하면 학습자의 관리자는 플랫폼 내 알림을 받아 제출을 검토하게 됩니다.

### **파일 업로드**

첨부 파일 필드는 다른 필드와 별도로 처리됩니다. 필드 []에 포함하지 마십시오. 대신:

1.ALM 파일 업로드 끝점에서 미리 서명된 S3 업로드 URL을 얻습니다.

&#x200B;2. 해당 URL에 파일을 업로드합니다.

&#x200B;3. 결과 URL을 POST 요청에서 최상위 submissionUrl 속성으로 전달합니다.

#### **요청 본문**

```
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "<pre-signed-upload-url>",
      "fields": [
        { "id": "title", "type": "TEXT", "value": "Java Fundamentals Certification" },
        { "id": "description_notes", "type": "TEXT", "value": "Completed via online course platform." },
        { "id": "date", "type": "TIMESTAMP", "value": { "start_date": "2026-05-01T00:00:00.000Z", "end_date": "2026-05-15T00:00:00.000Z" } },
        { "id": "score", "type": "NUMBER", "value": { "achieved_score": 88, "max_score": 100 } },
        { "id": "duration", "type": "TEXT", "value": "40 hours" },
        { "id": "960369b2-...", "type": "NUMBER", "value": "1225" },
        { "id": "3c6cc6d9-...", "type": "DROPDOWN", "value": "opt_3" }
      ]
    }
  }
}
```

#### 필드 값 모양

| **필드 유형** | **값 셰이프** | **예** |
|----------------|---------------------------------------------------------|----------------------------------------------------------------|
| 텍스트 | 문자열 | &quot;Java Fundamentals&quot; |
| 번호 | Achieved_score 및 max_score가 있는 개체 | { &quot;achieved_score&quot;: 88, &quot;max_score&quot;: 100 } |
| 타임스탬프 | start_date 및 end_date가 있는 객체(ISO 8601 또는 null) | { &quot;start_date&quot;: &quot;2026-05-01T00:00:00.000Z&quot;, &quot;end_date&quot;: null } |
| 드롭다운 | 계정 설정의 option_id 문자열 | &quot;opt_3&quot; |
| FILE_업로드 | 필드 내에서 허용되지 않음[] — submissionUrl 사용 | — |

#### 검증 규칙 POST

| **#** | **유효성 검사** | **트리거** |
|-------|-----------------------------------------------------------------|----------------------------------------------------------|
| 1 | 계정에 대해 외부 학습이 활성화됨 | 기능 플래그 비활성화됨 |
| 2 | 모든 필수 필드가 필드에 있습니다[] | 필수 필드 누락 |
| 3 | 각 필드 ID, 유형 및 값 모양이 계정 설정과 일치합니다. | 잘못된 유형 또는 잘못된 값 개체 |
| 4 | FILE_UPLOAD 유형이 필드 내부에 없음[] | submissionUrl 대신 [] 필드 내에 첨부 파일이 전송됨 |
| 5 | submissionUrl은 유효한 S3 미리 서명된 URL입니다. | 생성 시 CDN URL 및 S3가 아닌 URL이 거부됨 |
| 6 | attachments.mandatory가 true인 경우 submissionUrl이 표시됩니다. | 첨부 파일은 필요하지만 submissionUrl이 없습니다. |

### 제출 업데이트

```
PUT /primeapi/v2/externalLearnings/{id}
```

보류 중인 기존 제출을 업데이트합니다. 보류 중인 제출만 업데이트할 수 있습니다. 승인됨 또는 거부됨 제출 PUT을 시도하면 409 오류가 반환됩니다.

**이 끝점은 완전 대체 의미 체계를 사용합니다.** 변경하려는 필드뿐만 아니라 모든 PUT 요청에 전체 필드 []을(를) 입력하십시오. 배열에서 생략된 필드가 지워집니다.

#### 학습자가 업데이트할 수 있는 필드

| **필드/특성** | **학습자가 업데이트할 수 있음** | **노트** |
|-----------------------|------------------------|----------------------------------------------------------------------------|
| 필드[] | 예 | 전체 바꾸기 — 변경된 필드뿐만 아니라 모든 필드를 포함합니다. |
| submissionUrl | 예 | CDN URL은 PUT에서 허용됩니다. S3 미리 서명된 URL은 POST 시에만 필요합니다. |
| reviewerUserId | 아니오 | 관리자 작업에 의해 설정: 학습자에게 읽기 전용 |
| reviewsAt | 아니오 | 관리자 작업에 의해 설정: 학습자에게 읽기 전용 |
| reviewerComment | 아니오 | 관리자 작업에 의해 설정: 학습자에게 읽기 전용 |
| 학습 | 아니오 | 관리자에 의해 제어: 보류 → 승인 또는 거부 |
| creationSource | 아니오 | API 작성 제출의 경우 항상 학습자 |
| createdAt | 아니오 | 생성 시 설정, 변경할 수 없음 |

#### 요청 본문

```
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "<cdn-url>/cert-v2.pdf",
      "fields": [
        { "id": "title", "type": "TEXT", "value": "Java Fundamentals — Updated" },
        { "id": "description_notes", "type": "TEXT", "value": "Updated notes." },
        { "id": "date", "type": "TIMESTAMP", "value": { "start_date": null, "end_date": null } },
        { "id": "score", "type": "NUMBER", "value": { "achieved_score": 92, "max_score": 100 } },
        { "id": "duration", "type": "TEXT", "value": "42 hours" },
        { "id": "960369b2-...", "type": "NUMBER", "value": "1227" },
        { "id": "3c6cc6d9-...", "type": "DROPDOWN", "value": "opt_2" }
      ]
    }
  }
}
```

## LT의 학습자 관련 인증 ID 및 루트 인증 ID용 API

반복 인증이 갱신되면 Adobe Learning Manager에서 새로운 버전의 인증이 생성되고 활성 학습자가 자동으로 등록됩니다. 통합이 Adobe Learning Manager 학습자 환경에 의존하지 않고 직접 인증 데이터를 쿼리하는 경우, 이 API를 사용하여 특정 시점에서 특정 학습자와 관련된 반복 인증의 버전을 정확하게 결정할 수 있습니다.

### API의 목적

반복 인증은 갱신할 때마다 새 인증 ID를 생성합니다. 기본 Adobe Learning Manager 학습자 경험에는 각 학습자와 관련된 버전만 표시됩니다. 학습자가 새로운 버전으로 전환되면 이전 버전은 자동으로 숨겨집니다.

통합에서 인증 데이터를 개별적으로 검색할 경우(예: 외부 포털에 인증 정보 표시) 이 필터링을 자동으로 적용하지 않을 수도 있습니다. 이를 수행하지 않으면 학습자는 반복되는 인증의 모든 기록 버전을 볼 수 있으며, 여기에는 더 이상 해당 인증과 관련이 없는 인증도 포함되며, 어느 쪽을 수행해야 하는지에 대한 아무런 표시도 표시되지 않습니다.

이 API는 해당 간격을 해결했습니다. 루트 인증 ID가 주어지면 지정된 학습자에게 적용되는 특정 인증 버전을 반환하며, 이는 해당 등록 기록 및 모든 반복을 고려합니다.

### 인증 재발 이해

인증이 다시 수행되도록 구성되면 갱신될 때마다 고유한 ID로 새 인증 버전이 생성됩니다. 모든 버전은 처음 만들어질 때 원래 인증의 ID인 단일 **루트 인증 ID,**&#x200B;으로 다시 추적됩니다.

예를 들어, 매월 되풀이되는 인증은 시간이 지남에 따라 버전 시퀀스를 생성할 수 있으며, 각 새 버전은 되풀이 간격에 도달하면 자동으로 생성됩니다. 재발이 발생하면 적극적으로 등록된 학습자는 새 버전에 자동으로 등록됩니다.

각 버전에는 개별 ID가 있으므로 학습자의 관련 버전은 개별 등록 타임라인에 따라 달라집니다.

- 반복 전에 등록하고 다음 재발이 발생하기 전에 인증을 완료한 학습자는 시간이 경과함에 따라 여러 버전을 거쳐야 합니다.

- 반복 주기의 중간에 등록한 학습자는 등록할 때 현재 버전에 직접 등록됩니다.

### 관련 인증 버전 확인

인증 버전 API를 사용하여 특정 학습자와 관련된 반복 인증의 버전을 식별합니다.

**루트 인증 ID**&#x200B;을(를) 입력으로 제공하십시오. API는 학습자의 등록 내역을 평가하고 다음 규칙에 따라 적절한 버전을 반환합니다.

| **학습자 상태** | **API에서 반환하는 항목** |
|--------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| 학습자가 아직 인증에 등록되지 않았습니다 | 사용 가능한 인증의 최신 버전 |
| 학습자가 현재 등록되어 있음 | 학습자가 현재 등록되어 있으며, 원래 등록 이후 발생한 재발을 설명하는 특정 버전입니다 |

즉, 동일한 루트 인증 ID를 동시에 쿼리하는 두 학습자가 각 학습자의 개별 등록 기록에 따라 다른 결과를 받을 수 있습니다.

>[!NOTE]
>
>새 버전이 작성되고 등록이 마이그레이션되는 동안 재발이 진행되는 동안 API에서 새로 작성된 버전 대신 대체되려고 하는 버전을 반환할 수 있는 간단한 창이 있을 수 있습니다.

**예**

연속되는 반복으로 인해 시간이 지남에 따라 4개의 버전이 생성된 매월 반복되는 인증을 고려하십시오.

- 첫 번째 버전에 등록하고 각 반복이 발생함에 따라 진행한 학습자는 현재 활성화된 버전으로 돌아갑니다. 이는 존재하는 최신 버전이 아닌 자체 완료 및 반복 내역을 반영합니다.

- 아직 등록하지 않은 학습자는 가장 최근에 생성된 버전으로 돌아갑니다. 새로 등록해야 하는 버전이기 때문입니다.

통합 기능을 사용하면 모든 기록 버전을 표시하거나 어떤 인증 버전이 적용되는지 추측하지 않고도 항상 학습자에게 관련된 인증 버전을 안내할 수 있습니다.

### API 참조

**루트 인증에 대한 해당 인증 받기**

```
GET /primeapi/v2/learningObjects/{loId}/applicableCertification
```

루트 인증의 ID가 있는 경우 현재 학습자에게 적용되는 인증 버전을 해결합니다. 등록된 학습자의 경우 현재 등록된 버전이 반환됩니다. 등록되지 않은 학습자의 경우 최신 활성 버전이 반환됩니다.

| **속성** | **값** |
|----------------------------------------------------------|--------------------------|
| **범위** | 학습자 읽기 액세스 |
| **등급 제한(표준 학습자 호출)** | 분당 70개 요청 |
| **속도 제한(상위 또는 관리자 수준 API 자격 증명)** | 시간당 500개 요청 |
| **응답 형식** | application/vnd.api+json |

>[!NOTE]
>
>이 API는 한 번에 한 명의 학습자에 대한 버전 정보를 반환합니다. 모든 버전의 인증 목록은 반환되지 않습니다 .

**경로 매개 변수**

| **매개 변수** | **필수** | **유형** | **설명** |
|---------------|--------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| loId | 예 | 문자열 | 해당 버전이 요청되는 학습 개체, 특히 루트 인증의 ID입니다. 이는 표준 액세스 권한이 적용됩니다. |

**쿼리 매개 변수**

| **매개 변수** | **필수** | **유형** | **설명** |
|---------------|--------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 포함 | 아니오 | 문자열 | 해결된 인증과 함께 응답에 포함할 관련 모델(예: subLO 또는 등록)의 쉼표로 구분된 목록입니다. 다른 Adobe Learning Manager 학습 개체 끝점과 동일한 포함 구문을 사용합니다. |

**요청 예시**

```
GET /primeapi/v2/learningObjects/certification%3A167658/applicableCertification?include=subLOs
Accept: application/vnd.api+json
Authorization: oauth <access-token>
```

```
curl -X GET --header 'Accept: application/vnd.api+json' \
--header 'Authorization: oauth <access-token>' \
'https://<host>/primeapi/v2/learningObjects/certification%3A167658/applicableCertification?include=subLOs'
```

**참고**: loId 값은 URL로 인코딩되어야 합니다. certification:167658과 같은 인증 ID의 콜론이 %3A(으)로 인코딩되었습니다.

**예제 응답 200 OK**

응답은 표준 학습 객체 응답과 동일한 구조를 사용하여 해결된 인증을 반환합니다.

>[!IMPORTANT]
>
>응답의 ID 필드는 **해결됨** 인증의 ID이며, 이 학습자에게 적용되는 특정 버전입니다. 이 API의 전체 목적은 루트 ID를 올바른 현재 버전으로 변환하는 것이기 때문에 이것은 일반적으로 loId로 전달한 루트 인증 ID와 다릅니다.

```
{
  "data": {
    "id": "string",
    "type": "string",
    "attributes": {
      "authorNames": [
        "string"
      ],
      "bannerUrl": "string",
      "catalogs": [
        ...
      ]
    }
  }
}
```

**응답 코드**

| **상태** | **의미** |
|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 200 | 해당 인증이 성공적으로 해결되었으며 이에 대한 응답으로 반환됩니다. |
| 400 | 제공된 loId가 인증이 아니거나 루트 인증이 아닙니다. 되풀이 버전이 아닌 원래 인증의 ID를 loId로 전달합니다. |
| 401 / 403 | 요청에 유효한 학습자 자격 증명이 없거나 자격 증명에 필요한 액세스 권한이 없습니다. |
| 404 | 이 루트 인증에 대한 활성 인증을 확인할 수 없습니다. 예를 들어, 체인의 모든 버전이 폐기되었거나 삭제되었거나 인증에 루트 인증 참조가 전혀 기록되지 않았기 때문입니다. 버전이 성공적으로 해결되었지만 호출한 학습자가 카탈로그 액세스 권한이 없는 경우에도 404가 발생할 수 있습니다. |
| 500 | 인증을 확인하는 동안 예기치 않은 서버 오류가 발생했습니다. 요청을 다시 시도하십시오. 오류가 계속되면 지원 부서에 문의하시기 바랍니다. |

**오류 응답 예**

```
{
  "meta": {
    "error": "string",
    "detail": "string"
  }
}
```

>[!NOTE]
>
>이 API는 호출당 한 명의 학습자에 대한 버전을 확인합니다. 루트 인증에 대해 존재하는 모든 버전의 목록은 반환하지 않습니다.

**중요 지점**

* **비반복 인증:**&#x200B;전달하는 loId가 반복하도록 구성되지 않은 인증이면 API에서 해당 인증 자체를 반환합니다.
* **건너뛴 중간 버전:**&#x200B;학습자의 활성 등록이 이전 버전에서 이후 버전으로 직접 이동하더라도 API는 학습자의 실제 현재 버전으로 올바르게 확인됩니다. 학습자가 적극적으로 관여하지 않은 중간 버전의 존재는 해결에 영향을 미치지 않는다.
* **삭제된 인증 대 중단된 인증:** 삭제된 인증 버전은 해결 대상에서 완전히 제외됩니다. 중단된 인증은 상태에 따라 계속 고려될 수 있습니다. 해결 가능한 특정 버전을 사용하고 있는 경우 은퇴를 가정하기 보다는 현재 상태를 확인하여 고려 대상에서 제거합니다.
* **해결은 결정적입니다.** 학습자의 등록 데이터가 일치하지 않는 상태(예: 두 개 이상의 등록이 현재 등록으로 표시됨)인 경우, API는 예측할 수 없는 결과나 오류를 반환하지 않고 가장 최근에 만든 버전으로 해결합니다.

>[!NOTE]
>
>이 API에 해당하는 관리자 범위 는 현재 사용할 수 없으며 향후 릴리스에 대해 평가 중입니다.

### 통합에서 이 API 사용

일반적인 사용 사례는 학습자가 액세스할 수 있는 인증이 나열된 외부 페이지 또는 포털입니다. 특정 인증 ID에 직접 연결하는 대신, 재발 후 오래될 수 있습니다. 루트 인증 ID를 사용하여 연결하고 학습자가 선택한 시점에서 올바른 버전을 확인합니다.

* 재귀 전에 먼저 만든 인증의 ID **루트 인증 ID,**&#x200B;를 사용하여 통합에 인증을 저장하거나 참조하세요.
* 학습자가 보거나 활동할 인증을 선택하면 GET /primeapi/v2/learningObjects/{loId}/applicableCertification을 호출하여 루트 인증 ID를 loId로 전달합니다.
* 응답에서 반환된 인증 버전을 사용하여 학습자가 등록 작업 또는 현재 진행 상황 보기와 같은 올바른 대상으로 이동하도록 합니다.
* 이렇게 하면 인증이 시간이 지남에 따라 반복되고 새 버전이 생성되는 경우에도 학습자는 항상 실제 등록 및 진행률과 일치하는 인증 버전을 찾을 수 있습니다.

## 보고: 학습자 성적 증명서의 루트 교육 ID

**루트 교육 ID** 열은 모든 계정의 학습자 성적 증명서에서 기본적으로 사용할 수 있습니다.

| **행 형식** | **루트 교육 ID 값** |
|-----------------------------------------------------------------|--------------------------------------------------------------------------------|
| 인증서 재개가 구성됨 | 이 버전에서 다시 추적하는 루트 인증 ID |
| 인증이 되풀이되도록 구성되지 않음 | 해당 행의 교육 ID와 동일한 값 |
| 인증에 포함된 강의 | 강의의 고유 ID가 아닌 상위 인증의 루트 인증 ID |
| 인증에 포함되지 않은 과정 또는 학습 경로 | 해당 행의 교육 ID 또는 포함된 강의 ID와 같은 값 |

>[!NOTE]
>
>많은 양의 인증이 있는 매우 큰 계정의 경우 학습자 성적 증명서의 루트 교육 ID 값은 일괄적으로 확인됩니다. 이렇게 해도 데이터의 정확도는 변경되지 않지만 대본 생성에는 시간이 오래 걸릴 수 있습니다.

이 열에서는 학습자의 모든 반복 인증 버전에 대한 전체 기록을 그룹화하고 보고할 수 있습니다. 관련되지 않은 개별 기록으로 각 반복을 처리하지 않습니다. 각 되풀이는 여전히 학습자 성적 증명서에 고유한 행으로 표시됩니다. [루트 교육 ID] 열은 단순히 동일한 기본 인증에 속하는 행을 식별합니다.

>[!NOTE]
>
>반복되는 인증에서 학습자의 전체 참여 기록을 추적해야 하는 경우 루트 교육 ID 열을 사용합니다.

## 증분 사용자 보고서(작업 API) {#incremental-user-report}

### 개요

Adobe Learning Manager의 증분 사용자 보고서는 관리자와 통합 개발자가 지정된 날짜 및 시간 범위 내에서 데이터가 변경된 사용자만 내보낼 수 있는 새로운 작업 API 기능입니다. 매번 전체 사용자 목록을 가져오는 대신 신규 또는 수정된 사용자만 포함하는 대상 분할 영역을 요청할 수 있습니다.

이 문서에서는 다음을 다룹니다.

- 증분 보고가 있는 이유와 그 사용 시기
- 변경 내용 추적 모델을 포함하여 기능의 작동 방식
- 증분 사용자 보고서를 위한 새 작업 API(페이로드, 매개 변수, 번호 매기기)
- 대규모 계정 처리 방법 (5,00,000명 이상의 사용자)
- 추적된 필드와 추적되지 않은 필드
- 제한 사항 및 목표 미달성

### 증분 보고를 사용하는 이유

이 섹션에서는 기능에 대한 동기를 설명하고 증분 또는 전체 내보내기가 통합에 가장 적합한지 결정하는 데 도움이 됩니다.

### 전체 사용자 내보내기의 문제

현재 전체 사용자 내보내기(generateUsers 작업 유형)는 실행 시마다 계정의 모든 사용자를 반환합니다. 대기업 계정의 경우 다음과 같은 두 가지 중요한 문제가 발생합니다.

| 고객 | 사용자 볼륨 |
|----------|-------------|
| 고객 A | 210만 사용자 |
| 고객 B | 사용자 700만 명 |
| 고객 C | 100만 명 이상의 사용자 |
| 고객 D | 770만 사용자(마이그레이션) |

* 이 경우 내보내기 파이프라인은 데이터를 가져오고 처리하고 저장하는 동안 CPU 사용률이 약 90%로 실행됩니다.
* 다운스트림 대시보드(PowerBI, Salesforce, 사용자 정의 통합)는 매번 실행 시 변경되지 않은 사용자 레코드를 다시 인제스트하여 대역폭과 처리 시간을 낭비합니다.
* &#39;마지막 내보내기 이후 변경된 사용자는 누구입니까?&#39;라고 물을 방법이 없습니다. 를 참조하십시오.

### 증분 보고를 사용하는 경우

외부 시스템을 Adobe Learning Manager 사용자 데이터와 동기화된 상태로 유지해야 하는 경우 증분 내보내기를 사용합니다. 일반적인 사용 사례:

* 사용자 프로필 변경으로 기업 대시보드(PowerBI, Tableau, SFDC)를 최신 상태로 유지
* 역할, 상태 또는 메타데이터 변경 사항이 있는 다운스트림 ID 관리 시스템 제공
* 전체 재로드 대신 야간 또는 시간별로 델타 동기화 파이프라인을 실행합니다.
* 수백만 명의 사용자가 있는 계정의 API 로드 및 데이터 전송 비용 절감

신뢰할 수 있는 기준선이 필요한 경우(예: 첫 번째 설정 시 또는 동기화 간의 긴 간격 후) 전체 내보내기(generateUsers)를 사용합니다.

| 내보내기 모드 | 사용할 때... |
|-------------|-----------|
| 전체 내보내기(generateUsers) | 초기 부트스트랩, 사용자가 50,000명 미만인 계정, 누락된 동기화 기간 후 복구 |
| 증분 내보내기(generateUserIncrementalReport) | 정기적인 델타 동기화, 대규모 계정, 변경된 기록만 필요한 파이프라인 |

### 현재 전체 사용자 보고서

(generateUsers) 이 섹션은 참조를 위해 기존 작업 API 사용자 보고서를 문서화합니다. 이미 잘 알고 있는 경우에는 다음 섹션으로 건너뜁니다.

### 작동 방식

현재 사용자 CSV 보고서가 작업 API를 통해 작업으로 제출됩니다. Snaplogic 파이프라인은 작업을 선택하고 CAPTIVATE 데이터베이스(user, usergroup, usergroup_user 테이블)에 대해 MySQL 쿼리를 실행한 다음 CSV 파일을 생성합니다.

### 사용 가능한 필터

페이로드는 세 가지 선택적 필터를 지원합니다.

* `expandMetadata` - 메타데이터를 별도의 열로 내보내려면 true를 전달합니다.
* `fetchActiveUsers` - 활성 사용자만 내보내려면 true를 전달합니다.
* `peerAccountId` - 피어 계정에 대한 사용자 보고서를 생성합니다.

### CSV 열

내보낸 CSV에는 다음 열이 포함됩니다.

```
internalUserID, userEmail, customerDefinedUniqueUserId, name, managerEmail,

userType, state, excludedFromGamification, pointsEarned, profile, roles,

dateCreated, lastLoginDate, dateDeleted, uiLocale, contentLocale,

timeZoneCode, userSource, group, AF_location, AF_login, AF_externalaf,

lastSocialActivityDate
```

### 요청 페이로드

작업 유형: generateUsers. 관리자 역할만 해당됩니다.

```
{

  "data": {

    "type": "job",

    "attributes": {

      "description": "<description of your choice>",

      "jobType": "generateUsers",

      "payload": {

        "expandMetadata": "<true to export metadata as separate column>",

        "fetchActiveUsers": "<true to export ACTIVE users only>",

        "peerAccountId": "<peerAccountId for peer account report>"

      }

    }

  }

}
```

### 제한 사항

* 날짜 기반 필터링 없음 - 모든 실행은 모든 사용자를 내보냅니다.
* 대규모 계정에서는 실현 가능하지 않음 - 최대 100만 명의 사용자 파이프라인 리소스 소모
* 변동분 또는 델타 기능이 없습니다.

### 증분 사용자 보고서(generateUserIncrementalReport)

이 섹션에서는 새로 도입된 기능인 증분 사용자 보고서 기능을 설명합니다.

### 증분 내보내기란 무엇입니까?

증분 내보내기는 추적된 데이터가 지정된 시작 및 종료 날짜-시간 창 내에서 변경된 사용자만 반환합니다. 백엔드는 각 사용자의 추적된 필드에 대해 마지막으로 수정된 타임스탬프를 저장한다. 특정 창에 대한 보고서를 요청하면 가장 최근의 변경 내용이 해당 창에 속하는 사용자만 포함됩니다.

### 변경 내용 추적 모델의 작동 방식

Adobe Learning Manager에서는 사용자의 추적된 필드가 변경될 때마다 업데이트되는 마지막으로 수정된 타임스탬프를 유지 관리합니다.

start_date_time 및 end_date_time이 있는 증분 보고서를 요청하면 마지막으로 수정한 타임스탬프가 [start_date_time, end_date_time] 내에 속하는 사용자가 반환됩니다. 사용자가 창 내와 창 이후 모두 수정된 경우(예: end_date_time 이후 다시 변경된 경우), 마지막으로 수정된 타임스탬프가 이제 창 외부에 있기 때문에 해당 사용자는 보고서에 포함되지 않습니다.

>[!NOTE]
>
>즉, 증분 내보내기가 지정된 창에 최신 변경 내용이 있는 사용자를 캡처합니다. 창 도중 어떤 시점에서든 영향을 받은 모든 사용자는 캡처되지 않습니다.

### 변경 내용을 추적한 필드

다음 필드 중 하나가 변경된 경우 사용자가 증분 보고서에 포함됩니다.

| 필드 | 노트 |
|---|---|
| userEmail | 사용자의 이메일 주소 |
| name | 사용자의 이름 |
| managerId | 사용자 테이블은 managerId를 저장합니다. managerId가 변경되면 필드에 변경된 것으로 플래그가 지정됩니다. 관리자의 이메일만 변경되는 경우(동일한 managerId) 이 필드는 변경된 것으로 간주되지 않습니다. |
| 문자 | 내부 또는 외부 사용자 분류 |
| 상태 | 활성 또는 삭제됨 |
| profile | 사용자 프로필 할당 |
| 역할 | 역할 추가 또는 삭제 |
| uiLocale | 사용자 인터페이스 로케일 |
| contentLocale | 콘텐츠 로케일 |
| timeZoneCode | 사용자 표준 시간대 |
| 활성 필드(AF_*) | 구성된 모든 활성 필드(예: AF_location, AF_login) |
| 메타데이터 | 구성된 모든 메타데이터 필드 |

### 변경 사항이 추적되지 않는 필드

다음 필드는 CSV 출력에 표시되지만 변경 시 증분 내보내기에 대한 포함은 트리거되지 않습니다.

* excludedFromGamification
* pointsEarned
* lastLoginDate
* dateDeleted
* dateCreated
* userSource
* lastSocialActivityDate

### 출력 형식

증분 CSV 보고서에는 전체 사용자 CSV 보고서와 동일한 열과 형식이 있습니다. 내보낸 사용자에 대해 변경된 필드에 관계없이 모든 활성 필드 및 메타데이터 열을 포함하여 모든 열이 동일한 순서로 표시됩니다.

>[!NOTE]
>
>새 활성 필드가 추가되거나 기존 필드가 제거되면 해당 변경의 영향을 받는 모든 사용자가 다음 증분 내보내기에 나타납니다. 새 활성 필드의 새 열은 보고서 끝에 추가되므로 열 위치에 입력된 기존 통합이 중단되지 않습니다.

### 증분 사용자 보고서에 대한 새 작업 API

증분 사용자 보고서는 작업 API를 사용하여 지정된 날짜 및 시간 기간 내에 추적된 데이터가 변경된 사용자를 포함하는 CSV 파일을 생성합니다. 큰 결과 집합의 경우 이 문서의 뒷부분에 설명된 것과 동일한 페이지 매김 모델을 사용합니다. 각 요청에서 동일한 날짜 창을 제출하고 이전 응답에서 받은 마지막 userId를 fromUserId로 전달하여 다음 청크를 검색합니다.

### 작업 유형

작업 유형: generateUserIncrementalReport

### 요청 페이로드

```
{

    "data": {

        "type": "job",

        "attributes": {

            "description": "description of your choice",

            "jobType": "generateUserIncrementalReport",

            "payload":{

                 "fullExport": <Pass true to export all users. If fullExport is true, fromDate and toDate are ignored>,

                 "expandMetadata": <Pass true to export metadata as separate columns>,

                 "fromDate": <Start of the change window in ISO format, for example 2020-01-01T18:30:00.000Z>,

                 "toDate": <End of the change window in ISO format, for example 2020-01-31T18:30:00.000Z>,

                 "fromUserId": <For paginated requests, pass the last userId received in the previous response>

            }

        }

   }

}
```

### 페이로드 매개 변수

| 매개 변수 | 유형 | 설명 |
|---|---|---|
| fromDate | 문자열(ISO 8601) | 증분 내보내기에 필요합니다. 변경 창의 시작 ISO 8601 형식을 사용합니다. |
| toDate | 문자열(ISO 8601) | 증분 내보내기에 필요합니다. 변경 창의 끝입니다. ISO 8601 형식을 사용합니다. |
| fromUserId | 문자열 | 선택 사항입니다. 페이지가 지정된 요청의 경우 이전 응답에서 받은 마지막 userId를 fromUserId로 전달합니다. 첫 번째 요청에는 이 매개 변수를 생략합니다. |
| expandMetdata | 부울 | 선택 사항입니다. true이면 메타데이터를 별도의 열로 내보냅니다. |

증분 내보내기의 경우 `fromDate` 및 `toDate`을(를) 전달하여 변경 창을 정의합니다. 결과 집합이 하나의 청크보다 큰 경우 동일한 `fromDate` 및 `toDate`을(를) 보내고 이전 응답에서 마지막 `userId`을(를) `fromUserId`(으)로 전달하여 페이지 매기기를 계속합니다. fullExport가 true이면 날짜 창이 무시되고 API가 전체 사용자 내보내기를 생성합니다.

### 대규모 계정 처리(50만 명 이상의 사용자)

사용자 보고서는 데이터 플랫폼 파이프라인을 사용하여 생성되며 큰 계정을 지원하기 위해 청크로 출력됩니다. 증분 내보내기가 500,000명 이상의 사용자를 포함하는 경우 보고서의 페이지가 지정됩니다.

### 번호 매기기 모델

큰 증분 내보내기에 대한 모든 페이지를 검색하려면 각 요청에서 동일한 startDateTime 및 endDateTime을 전달하고 이전 청크에서 받은 마지막 사용자의 userId를 fromUserId로 전달합니다. API는 전달된 fromUserId보다 큰 userId를 가진 다음 최대 500,000명의 사용자 집합을 반환합니다.

### 페이지 매김 작업 과정

1단계: fromUserId 없이 첫 번째 요청을 제출합니다.

```
// First request – no fromUserId

{

  "payload": {

    "startDateTime": "2026-05-01T00:00:00Z",

    "endDateTime": "2026-05-31T23:59:59Z"

  }

}
```

2단계: 첫 번째 청크(최대 500,000명의 사용자) 받기 응답의 마지막 userId를 확인합니다.

3단계: 다음 요청을 제출하여 fromUserId와 동일한 날짜 창과 이전 응답의 마지막 userId를 전달합니다.

```
// Subsequent request – pass last userId from previous response as fromUserId

{

  "payload": {

    "startDateTime": "2026-05-01T00:00:00Z",

    "endDateTime": "2026-05-31T23:59:59Z",

    "fromUserId": "<last userId from previous response>"

  }

}
```

4단계: 응답이 500,000개 미만의 레코드를 반환하여 마지막 페이지에 도달했음을 나타낼 때까지 반복합니다.

| 요청 | fromUserId 매개 변수 |
|---|---|
| 첫 페이지 | fromUserId 생략 |
| 두 번째 페이지 | 첫 페이지의 마지막 userId를 fromUserId로 전달 |
| 세 번째 페이지 | 두 번째 페이지의 마지막 userId를 fromUserId로 전달 |
| ... (계속) | ... |
| 마지막 페이지 | 응답에 포함된 레코드가 500,000개 미만입니다. |

>[!NOTE]
>
>단일 내보내기 실행에 대해 페이지화된 모든 요청에서 `startDateTime` 및 `endDateTime`이(가) 동일하게 유지되는지 확인하십시오. 날짜 창 중간 페이지 매기기를 변경하면 일관성 없는 결과가 발생합니다.

### 제한 사항

증분 사용자 보고서의 범위가 의도적으로 지정됩니다. 다음 기능은 범위를 벗어납니다.

* 사용자 감사 보고서 아님 - 변경된 특정 필드가 나열되지 않습니다.
* 이전/새 값 비교 없음 - 보고서에는 현재 필드 값만 표시됩니다.
* 변경당 타임스탬프 없음 - 개별 필드 수정 시간이 표시되지 않습니다.
* 변경 횟수에 대한 표시가 없습니다. 사용자가 한 번 수정되고 사용자가 10번 수정되는 경우 내보내기에 동일하게 나타납니다.
* 기존 보고서 형식은 변경되지 않습니다. CSV 열 구조는 전체 사용자 보고서와 동일합니다.

### 커넥터 통합

증분 사용자 보고서는 Adobe Learning Manager 커넥터(PowerBI, Salesforce 등)에서 일반 동기화 파이프라인에서 전체 사용자 보고서를 대체하기 위한 드롭인으로 사용하도록 설계되었습니다. 이렇게 하면 현재 generateUsers를 사용하는 커넥터가 다운스트림 데이터 스키마를 변경하지 않고 증분 모델로 마이그레이션할 수 있습니다.

커넥터는 델타 동기화를 위해 증분 보고서를 사용하고 부트스트랩 또는 복구를 위해 전체 보고서로 전환할 수 있습니다.
