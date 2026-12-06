---
description: 열린 A2A(Agent2Agent) 프로토콜을 사용하여 자신의 AI 도우미 및 에이전트 도구를 Adobe Learning Manager의 학습자 도우미 기능에 직접 연결합니다.
jcr-language: en_us
title: A2A 지원
exl-id: 888e7b3c-f22c-433a-abc7-8a51890b77bd
contentowner: mmanuel
internal-label: Learning Manager
source-git-commit: 06b32934ea1219574ed03ec605520f97f8f35d31
workflow-type: tm+mt
source-wordcount: '4195'
ht-degree: 1%
---

# Adobe Learning Manager에 대한 Agent2Agent (A2A) 지원

Adobe Learning Manager에서 열려 있는 A2A 프로토콜을 통해 학습자 도우미 에이전트 `almLearnerAssistant`을(를) 표시합니다. A2A 호환 클라이언트(사용자 정의 에이전트 또는 지원되는 서드파티 AI 도우미 포함)는 조직의 기존 Adobe Learning Manager OAuth 자격 증명을 사용하여 해당 기능을 검색하고 직접 호출할 수 있습니다.

상담사는 조직의 자체 카탈로그에 기반을 둔 학습 질문에 답하고 개인화된 다중 강의 학습 경로를 빌드하고, Adobe Learning Manager을 통해 학습자가 쉽게 검색할 수 있도록 지원하는 표준 인터페이스를 제공합니다.

## A2A란 무엇이며, 여기서 중요한 이유는 무엇입니까?

Agent2Agent(A2A)는 개별 AI 에이전트가 사용자 정의 지점 간 통합 작업 없이 서로의 기능을 검색하고 직접 통신할 수 있도록 하는 개방형 공급업체 중립 프로토콜입니다. 귀사에서 사용하는 모든 AI 어시스턴트에 대해 맞춤 커넥터를 구축할 필요 없이 A2A 프로토콜에 대해 한 번 통합하면 모든 A2A 호환 클라이언트가 Adobe Learning Manager의 학습자 어시스턴트와 통화할 수 있습니다.

즉, 내부 도우미, 상담사 오케스트레이션 플랫폼 또는 지원되는 서드파티 도구 등 조직 고유의 AI 이니셔티브가 기존에 사용하던 도구를 그대로 유지하면서 학습 관련 지원을 제공할 수 있습니다.

## 통합으로 수행할 수 있는 작업

Adobe Learning Manager의 공인중개사 카드가 세 가지 독특한 기술을 선보인다. 각 프로필은 뒤에서 전문화된 기능으로 매핑되지만 하나의 일관된 에이전트로 사용자에게 표시됩니다.


### Q&amp;A 학습

**answer_assistant**

강의, 인증, 학습 계획, 작업 지원 등 조직의 자체 Adobe Learning Manager 카탈로그에 기반을 둔 사실적, 개념적, 콘텐츠별 학습 질문에 대한 답변입니다. 특정 항목을 요약하거나 두 항목을 나란히 비교할 수 있습니다.

&quot;애자일 파운데이션 과정과 스크럼 마스터 인증의 차이점은 무엇입니까?&quot;

### 맞춤화된 학습 경로

**학습 경로_길잡이**

안내식 대화를 실행하여 학습자의 목표, 목표 역할 또는 스킬 차이를 이해하고 일회성 답변이 아닌 저장된 구조화된 다중 강의 학습 경로를 생성합니다.

&quot;제품 관리자 역할을 위한 준비&quot;

### 방법 지침

**knowledge_assistant**

Adobe Learning Manager 자체를 학습자로 사용하기 위한 단계별 지침으로, 과정 등록, 진행 상황 추적, 배지 및 인증서 등이 제공됩니다. 공식 Experience League 문서에서 제공.

&quot;Adobe Learning Manager에서 강의에 등록하려면 어떻게 해야 합니까?&quot;

## 시작

1. 상담사 카드 찾기

   Adobe Learning Manager 도메인의 잘 알려진 검색 경로에서 인증되지 않은 공용 에이전트 카드를 가져옵니다. A2A 클라이언트에게 에이전트의 이름, 스킬, 지원되는 프로토콜 버전, 끝점 및 인증 방법을 알려 줍니다.

   `<your-alm-domain>`은(는) 귀사에서 로그인하는 Adobe Learning Manager 호스트(예: `learningmanager.adobe.com`)이거나 `learningmanagereu.adobe.com`과(와) 같은 지역 호스트입니다. 검색 API에 동일한 호스트를 사용하고 직접 작성하지 않고 카드에서 A2A 끝점을 가져옵니다.

   ```
   GET https://<your-alm-domain>/.well-known/agent-card.json
   Accept: application/json
   ```

2. Adobe Learning Manager OAuth 토큰으로 인증

   검색 후 모든 호출에는 `Authorization` 헤더에 유효한 Adobe Learning Manager 액세스 토큰이 필요합니다. 토큰은 *학습자에 대해 발급되어야 합니다* 상담사가 대신 수행합니다. 조직에 아직 토큰 발급 통합이 없는 경우 [학습자 액세스 토큰 획득](#obtain-token)을 참조하세요.

   ```
   Authorization: oauth <your-access-token>
   ```

3. 메시지 보내기

   에이전트 POST `supportedInterfaces`의 URL에 JSON-RPC 요청을 요청합니다. 다음은 A2A 1.0(`SendMessage`)을 사용하는 예입니다. `SendStreamingMessage`을(를) `Accept: text/event-stream`과(와) 함께 사용하여 점진적으로 답변을 받습니다. 레거시 A2A 0.3 클라이언트는 `message/send`/`message/stream`을(를) 계속 사용할 수 있습니다.

   ```
   POST <endpoint from supportedInterfaces>
   Content-Type: application/json
   Accept: application/json
   A2A-Version: 1.0
   Authorization: oauth <your-access-token>
   
   {
     "jsonrpc": "2.0",
     "id": "<unique-request-id>",
     "method": "SendMessage",
     "params": {
       "message": {
         "messageId": "<unique-message-id>",
         "role": "ROLE_USER",
         "parts": [{ "text": "What courses are available on leadership?" }]
       }
     }
   }
   ```

4. 답변을 읽고 대화를 진행하십시오.

   에이전트의 텍스트에 순서대로 참여하고, 인용을 표시하고, 반환된 `contextId`(및 에이전트가 입력을 기다리는 동안 `taskId`)과(와) 함께 후속 작업을 보냅니다.

## 상담사 카드, 스킬 및 확장 카드

`/.well-known/agent-card.json`의 에이전트 카드는 공용이며 토큰이 필요하지 않습니다. 캐시하지만 정기적으로 또는 보급 끝점이 작동을 멈출 때마다 새로 고침하므로 끝점 및 기능 변경에 클라이언트 릴리스가 필요하지 않습니다. 인식할 수 없는 필드는 무시합니다.

| 필드 | 포함된 항목 |
| --- | --- |
| `name` | `almLearnerAssistant` |
| `supportedInterfaces[]` | 프로토콜 버전당 하나의 항목이며, 각 항목은 `url`, `protocolBinding`(`JSONRPC`) 및 `protocolVersion`(`1.0` 및 `0.3`)입니다. 현재 두 항목이 모두 동일한 URL을 가리킵니다. 고객의 버전과 일치하는 URL을 선택하십시오. |
| `capabilities` | `streaming: true`, `extendedAgentCard: true`. 푸시 알림은 광고되지 않습니다. |
| `defaultInputModes` | `text/plain`, `application/json`([학습 개체 참조](#entities)에 JSON 사용) |
| `defaultOutputModes` | `text/plain`(인용문과 같은 구조화된 데이터는 JSON 데이터 부분으로 전달됨) |
| `securitySchemes` / `securityRequirements` | Adobe Learning Manager 액세스 토큰을 사용한 HTTP `bearer` 인증 — [인증](#auth)을 참조하십시오. 구성표에는 현재 `bearerFormat: "JWT"`도 포함되어 있습니다. Adobe Learning Manager 액세스 토큰은 JWT가 아닌 **불투명 문자열이므로 JWT로 디코딩하거나 유효성을 검사하지 마십시오.** |
| `skills[]` | 각각 `id`, `name`, `description`, `tags` 및 `examples`을(를) 포함하는 아래 세 가지 스킬입니다. 확장 카드에는 로그인한 학습자의 계정에 대해 활성화된 스킬이 나열됩니다. |

| 스킬 ID | 이름 | 다음에 사용: |
| --- | --- | --- |
| `answer_assistant` | 대답 도우미 | 카탈로그의 학습 질문, 주제, 스킬 또는 역할별로 콘텐츠 찾기, 하나의 학습 객체 요약 또는 둘 이상의 비교 |
| `learning_path_assistant` | 학습 경로 도우미 | 목표 또는 역할을 향해 개인화된 다중 과정 학습 경로를 구축하는 다중 전환 대화. |
| `knowledge_assistant` | 지식 도우미 | Experience League에서 제공된 Adobe Learning Manager *학습자로*(등록, 진행, 배지, 인증서, 탐색)을 사용하는 방법 관리자, 작성자 또는 관리자 작업용이 아닙니다. |

**기술을 선택하지 않았습니다.** 모든 요청은 동일한 엔드포인트로 이동합니다. 상담사는 학습자의 최신 메시지와 대화 기록을 읽고 올바른 기능으로 라우팅합니다. 학습자의 단어를 입력한 그대로 전달합니다. &quot;학습 경로 도우미에 보내기&quot;와 같은 라우팅 지침을 추가하지 마십시오.

### 공용 카드와 확장(인증) 카드 비교

`capabilities.extendedAgentCard`이(가) `true`이므로 인증된 클라이언트는 학습자의 토큰을 사용하여 에이전트 끝점에서 `GetExtendedAgentCard`(A2A 1.0)을(를) 호출할 수 있습니다.

```
{ "jsonrpc": "2.0", "id": "<unique-request-id>", "method": "GetExtendedAgentCard", "params": {} }
```

|  | 공용 카드 | 확장 카드 |
| --- | --- | --- |
| 다운로드 방법 | `GET /.well-known/agent-card.json`, 토큰 없음 | `GetExtendedAgentCard`(학습자 액세스 토큰 포함) |
| 나열된 스킬 | 학습자 도우미가 수행할 수 있는 작업에 대한 일반적인 설명입니다 | 학습자 계정에 대해 활성화된 기능만 |
| 다음에 사용: | 로그인 전 검색 | 학습자가 로그인한 후 제공할 기능 결정 |

확장 카드의 스킬 `id`, `name`, `description`, `tags` 및 `examples`은(는) 공개 카드와 다를 수 있으며 계정마다 다를 수 있습니다. 이것은 예상된 일입니다. 인증 후 확장 카드를 사용하고 공개 카드에서 스킬 ID를 하드 코딩하지 마십시오. 스킬은 어떤 방법으로든 정보를 제공합니다. 요청은 항상 동일한 엔드포인트로 이동하며 에이전트는 라우팅을 수행합니다.

## 인증 {#auth}

| 속성 | 값 |
| --- | --- |
| 머리글 | `Authorization: oauth <access-token>`(권장). `Authorization: Bearer <access-token>`도(가) 수락되어 에이전트 카드에 보급된 HTTP 베어러 구성표와 일치합니다. |
| 토큰 유형 | 도우미를 사용하는 사용자에 대한 **학습자**(사용자 컨텍스트) 액세스 토큰입니다. 상담사는 카탈로그 가시성, 등록 및 저장된 학습 경로를 사용하여 해당 학습자로 답변합니다. |
| 토큰 형식 | 불투명 문자열입니다. 암호를 암호로 취급하고 구문 분석하지 않습니다(에이전트 카드의 `bearerFormat: "JWT"` 힌트는 적용되지 않음). |
| 토큰 소스 | 계정에 있는 Adobe Learning Manager OAuth 응용 프로그램 — [학습자 액세스 토큰 획득](#obtain-token)을 참조하십시오. |
| 발신자가 누구입니까? | 계정 및 학습자는 액세스 토큰에서 **만** 가져옵니다. 헤더 또는 식별자 본문에 계정 또는 사용자 요청이 필요하지 않으며 전송된 모든 항목이 무시됩니다. |
| 검색 | `/.well-known/agent-card.json`에 토큰이 필요하지 않습니다. |

**만료된 토큰을 처리합니다.** 인증 실패는 JSON-RPC 오류가 아닌 **HTTP 401**&#x200B;을(를) 반환합니다. 응답 본문은 토큰이 거부된 이유에 따라 다릅니다.

| 상황 | 본문 |
| --- | --- |
| `Authorization` 헤더가 없거나 올바른 형식의 토큰이 아닌 값입니다. | HTML 오류 페이지(`Content-Type: text/html`) |
| 만료되었거나 해지되었거나 알 수 없는 잘 구성된 토큰 | JSON(`Content-Type: application/json`)(예: `{"status":"UNAUTHORIZED","title":"Execution Error","source":{"info":"Invalid token", ...}}`) |

스트리밍 요청에도 동일하게 적용됩니다. 401은 스트림 이벤트가 아닌 일반 HTTP 응답으로 반환됩니다. 상태 코드만 기준으로 합니다. 401에서 토큰을 새로 고치거나 다시 얻은 다음 요청을 한 번 다시 시도하십시오. 다시 시도 후에도 401이 반환되면 학습자를 중지하고 다시 로그인하도록 요청합니다. 헤더가 누락되었거나 잘못 구성되어 발생한 401은 새로 고침으로 해결되지 않으므로 헤더가 어떻게 작성되었는지 확인하십시오. 본문을 구문 분석하지 않거나 해당 필드에 종속하지 않으며 `WWW-Authenticate` 헤더가 있는 것에 의존하지 않습니다.

브라우저 쿠키, 브라우저 세션 자격 증명 또는 기타 브라우저 생성 헤더를 A2A 통합에 복사하지 마십시오. 토큰을 하드 코딩하지 마십시오. 토큰을 로그에 작성하거나 URL에 넣지 마십시오. 학습자가 로그아웃하거나 계정을 전환하면 캐시된 확장 카드 및 대화 상태가 모두 지워집니다.

### 학습자 액세스 토큰 획득 {#obtain-token}

A2A 엔드포인트는 표준 Adobe Learning Manager OAuth 2.0 인증 코드 플로우를 사용합니다. 모든 OAuth URL은 에이전트 카드와 동일한 `<your-alm-domain>`을(를) 사용합니다. 자세한 내용은 [개발자 설명서](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual)에 있습니다.

1. **응용 프로그램을 등록합니다.** 통합 책임자는 리디렉션 URL과 범위 `learner:read` 및 `learner:write`을(를) 사용하여 Adobe Learning Manager(*통합 책임자 → 응용 프로그램 → 등록*)에서 응용 프로그램을 만듭니다. 개인 설정된 학습 경로 저장과 같이 학습자의 데이터를 변경하는 작업에는 `learner:write`이(가) 필요합니다. `client_id` 및 `client_secret`을(를) 확인합니다.
2. **로그인할 학습자를 보냅니다.**

   ```
   GET https://<your-alm-domain>/oauth/o/authorize?client_id=<client_id>&redirect_uri=<redirect_uri>&state=<random>&scope=learner:read,learner:write&response_type=CODE
   ```

   로그인 후 학습자는 `code`을(를) 사용하여 `redirect_uri`(으)로 리디렉션됩니다. `state`이(가) 일치하는지 확인하십시오.
3. **토큰에 대한 코드 교환**(서버 쪽):

   ```
   curl -X POST 'https://<your-alm-domain>/oauth/token' \
     --data-urlencode 'client_id=<client_id>' \
     --data-urlencode 'client_secret=<client_secret>' \
     --data-urlencode 'code=<code>'
   ```

   응답에는 `access_token`, `refresh_token` 및 `expires_in`(초)이(가) 포함됩니다. 해당 학습자를 위해 새로 고침 토큰을 안전하게 보관하십시오.
4. **만료 전이나 후에 새로 고침**(및 에이전트의 모든 HTTP 401에서):

   ```
   curl -X POST 'https://<your-alm-domain>/oauth/token/refresh' \
     --data-urlencode 'client_id=<client_id>' \
     --data-urlencode 'client_secret=<client_secret>' \
     --data-urlencode 'refresh_token=<refresh_token>'
   ```

   응답에서 `expires_in`을(를) 사용하여 고정 수명을 가정하지 않고 다음 새로 고침을 예약합니다. 새로 고침이 실패하면 로그인을 통해 학습자를 다시 보냅니다.

서버에서 `client_secret`을(를) 유지하고 토큰을 새로 고칩니다. 빠른 테스트의 경우에만 통합 책임자는 *개발자 리소스 → 테스트 및 개발용 액세스 토큰*&#x200B;에서 수명이 짧은 학습자 토큰을 생성할 수 있습니다. 이러한 토큰은 프로덕션에 사용하지 마십시오.

## 프로토콜 버전(1.0 및 0.3)

동일한 끝점이 두 버전을 모두 제공합니다. `A2A-Version` 요청 헤더에서 버전을 선택합니다. A2A 1.0에 대해 `A2A-Version: 1.0` 보내기. 헤더가 없거나 `A2A-Version: 0.3`을(를) 사용하는 요청은 A2A 0.3으로 처리됩니다. 하나의 버전을 하나의 대화에서 일관성 있게 사용합니다. 새로운 통합은 1.0을 사용해야 합니다. 0.3에 대한 지원은 호환성을 위해 제공되며 향후 릴리스에서 철회될 수 있습니다.

| 개념 | A2A 1.0 권장 | A2A 0.3 (레거시) |
| --- | --- | --- |
| 버전 헤더 | `A2A-Version: 1.0` | 생략 |
| 보내기(차단) | `SendMessage` | `message/send` |
| 보내기(스트리밍) | `SendStreamingMessage` | `message/stream` |
| 작업 가져오기/취소 | `GetTask`, `CancelTask` | `tasks/get`, `tasks/cancel` |
| 사용자 역할 | `"role": "ROLE_USER"` | `"role": "user"` |
| 텍스트 부분 | `{"text": "..."}` | `{"kind": "text", "text": "..."}` |
| JSON 데이터 부분 | `{"data": {...}, "mediaType": "application/json"}` | `{"kind": "data", "data": {...}}` |
| 스트림 이벤트 래퍼 | `result.task`, `result.statusUpdate`, `result.artifactUpdate` | `result.kind` = `task`, `status-update`, `artifact-update` |
| 작업 상태 | `TASK_STATE_WORKING`, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_COMPLETED`, ... | `working`, `input-required`, `completed`, ... |
| 비-스트리밍 응답 | `result.task`의 작업 | `result`에서 직접 작업, `"kind": "task"` 포함, 메시지 전달: `"kind": "message"` |
| 확장 에이전트 카드 | `GetExtendedAgentCard` | `agent/getAuthenticatedExtendedCard` |
| 턴 엔드 | 상태가 `TASK_STATE_COMPLETED`, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_FAILED`, `TASK_STATE_CANCELED` 또는 `TASK_STATE_REJECTED`인 상태 업데이트인 다음 스트림이 닫힙니다. | `"final": true`(으)로 상태 업데이트 |

이 페이지의 나머지 부분에서는 A2A 1.0 예를 보여 줍니다. 0.3에 대해 위의 매핑을 적용합니다.

## 요청을 보내는 중

### 스트리밍 요청

```
curl --no-buffer '<endpoint from supportedInterfaces>' \
  --request POST \
  --header 'Authorization: oauth <access-token>' \
  --header 'Content-Type: application/json' \
  --header 'Accept: text/event-stream' \
  --header 'A2A-Version: 1.0' \
  --data-raw '{
    "jsonrpc": "2.0",
    "id": "<unique-request-id>",
    "method": "SendStreamingMessage",
    "params": {
      "message": {
        "messageId": "<unique-message-id>",
        "contextId": "<contextId from a previous turn, or omit>",
        "role": "ROLE_USER",
        "parts": [{ "text": "<learner message>" }]
      }
    }
  }'
```

### 비 스트리밍 요청

`"method": "SendMessage"` 및 `Accept: application/json`을(를) 사용합니다. 차례가 끝나면 호출이 반환됩니다. 답변은 일반적으로 5~30초가 걸리므로 클라이언트 시간 제한을 120초 이상으로 설정합니다.

### 요청 필드

| 필드 | 필수 | 노트 |
| --- | --- | --- |
| `id` | 예 | JSON-RPC 요청 ID. 모든 요청에 대한 새 값입니다. |
| `message.messageId` | 예 | 모든 턴에 대해 새롭고 독특한 값. |
| `message.role` | 예 | `ROLE_USER` |
| `message.parts` | 예 | 학습자 메시지가 포함된 텍스트 부분과 학습 개체 참조용 JSON 데이터 부분(선택 사항)입니다. 다른 부품 유형(파일, 이미지, 원시 바이트)은 거부됩니다. |
| `message.contextId` | 아니오 | 첫 번째 회전에서 생략 — 에이전트가 하나를 만들고 반환합니다. 모든 후속 작업에 보냅니다. |
| `message.taskId` | 아니오 | 입력을 기다리는 작업(`INPUT_REQUIRED`)에 응답하기 위해 보냅니다. 완료된 작업의 ID를 보내지 않습니다. |
| `configuration` | 아니오 | 선택적 A2A 1.0 요청 구성입니다. `historyLength`은(는) 반환된 `history`을(를) 제한합니다. `0`은(는) 없음을 반환합니다. `returnImmediately: true`은(는) `TASK_STATE_WORKING` 작업을 사용하여 `SendMessage`을(를) 바로 반환하게 한 다음 `GetTask`을(를) 사용하여 폴링합니다. `acceptedOutputModes`이(가) 무시됩니다. 출력은 항상 텍스트와 JSON 데이터 부분이 포함됩니다. 0.3 필드 `blocking`은(는) 1.0 요청에 영향을 주지 않습니다. |

## 대화, 작업 및 작업 상태

작업은 **대화**(`contextId`) 내에서 **작업**(`taskId`)으로 처리됩니다. 대화에는 여러 작업이 포함될 수 있으며 작업은 입력을 기다리는 동안 여러 번 반복될 수 있습니다. 두 ID는 스트리밍 응답의 첫 번째 이벤트와 비스트리밍 응답의 경우 `result.task`에서 반환됩니다.

| 상태 | 의미 | 클라이언트가 해야 할 작업 |
| --- | --- | --- |
| `TASK_STATE_WORKING` | 답변을 생성하는 중입니다. | 스트림을 계속 읽으세요. |
| `TASK_STATE_COMPLETED` | 이제 차례가 다 되었습니다. | 대답을 표시합니다. 추가 작업을 위해 동일한 `contextId` 및 **아니요** `taskId`의 새 메시지를 보냅니다. |
| `TASK_STATE_INPUT_REQUIRED` | 상담사가 학습자에게 무언가를 물어보고 대기 중입니다(학습 경로 대화에서 주로 사용됨). | 질문을 표시합니다. 동일한 `contextId` **과(와)** 동일한 `taskId`(으)로 학습자의 회신을 보냅니다. |
| `TASK_STATE_FAILED` / `TASK_STATE_REJECTED` / `TASK_STATE_CANCELED` | 그 차례는 대답 없이 끝났다. | 오류를 표시하고 학습자가 다시 시도하도록 허용합니다. |
| 기타 상태(예: `TASK_STATE_AUTH_REQUIRED`, `TASK_STATE_UNSPECIFIED`) | 현재 이 에이전트에서 사용하지 않습니다. | 받은 경우, 턴 엔드로 처리하고 오류를 표시합니다. |

`contextId`만 포함하는 후속 작업은 대화 기록을 유지하지만 새 작업을 시작합니다. `TASK_STATE_COMPLETED`은(는) 한 번의 전환의 끝이지 여러 번의 전환으로 이루어진 대화의 끝일 필요는 없습니다.

나중에 `GetTask`(`{"id": "<taskId>"}`)을(를) 사용하여 작업을 가져올 수 있습니다. 이 경우 전체 `history` 및 `artifacts`을(를) 사용하여 작업이 반환됩니다. 현재 상태만 필요한 경우 `"historyLength": 0`을(를) 추가합니다. `history`이(가) 비어 있거나 없습니다. `CancelTask`(`{"id": "<taskId>"}`)을(를) 사용하여 실행 중인 작업을 취소하면 `TASK_STATE_CANCELED`을(를) 사용하여 작업을 반환합니다.

**응답 셰이프가 메서드에 따라 다릅니다.** `GetTask` 및 `CancelTask`이(가) `result`에서 *직접* 작업을 반환합니다. `SendMessage`이(가) `result.task`에서 래핑합니다.

```
// GetTask / CancelTask
{ "jsonrpc": "2.0", "id": "1",
  "result": { "id": "<taskId>", "contextId": "<contextId>", "status": { "state": "TASK_STATE_COMPLETED" }, "history": [ … ], "artifacts": [ … ] } }

// SendMessage
{ "jsonrpc": "2.0", "id": "1", "result": { "task": { "id": "<taskId>", … } } }
```

`GetTask` 결과(예: `returnImmediately: true` 이후)에서 답변을 작성하려면 비스트리밍 응답 읽기를 참조하십시오.

## 스트리밍 응답 읽기

응답은 서버 전송 이벤트입니다. 각 이벤트는 하나의 JSON-RPC 응답을 포함하는 `data:`(으)로 시작하는 줄입니다. 이벤트는 빈 줄로 구분됩니다. 이벤트에서는 줄 끝 `\r\n`개를 사용하여 `\n\n`과(와) `\r\n\r\n`을(를) 구분 기호로 모두 처리할 수 있습니다. 네트워크 읽기는 이벤트를 분할하거나 결합할 수 있으므로 전체 이벤트가 도달할 때까지 버퍼 한 다음 JSON을 구문 분석합니다.

아래 축약된 예제에서는 long 이벤트가 래핑되고 `…`이(가) 생략된 내용을 가독성으로 표시합니다. 유선 상에서 각 이벤트는 전체 JSON을 포함하는 단일 `data:` 줄입니다.

```
data: {"jsonrpc":"2.0","id":"1","result":{"task":{"id":"<taskId>","contextId":"<contextId>","status":{"state":"TASK_STATE_WORKING"}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{"taskId":"<taskId>","contextId":"<contextId>",
       "status":{"state":"TASK_STATE_WORKING","message":{"messageId":"…","role":"ROLE_AGENT",
       "parts":[{"text":"The following"}],
       "metadata":{"isFullResponse":false,"respondingEntity":["…"]}}}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{… "parts":[{"text":" courses are available"}] …}}}

data: {"jsonrpc":"2.0","id":"1","result":{"artifactUpdate":{"taskId":"<taskId>","artifact":{"artifactId":"…","name":"citations",
       "parts":[{"data":{"metadata":{"1":[{"lo_id":"1234567","lo_type":"course","lo_name":"…"}]}}}],
       "metadata":{"isFullResponse":false}}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{"taskId":"<taskId>","contextId":"<contextId>",
       "status":{"state":"TASK_STATE_COMPLETED","timestamp":"…"}}}}
```

### 답변 텍스트 만들기

1. 각 `statusUpdate` 메시지는 작은 **부분**&#x200B;의 답변(몇 단어)을 전달합니다. 도착 순서대로 `text` 부품을 추가합니다.
2. **`metadata.isFullResponse`이(가) `true`인 메시지에서 텍스트 및 구조화된 프레임 건너뛰기** 차례가 끝나면 상담사는 답변의 통합된 사본을 다시 보냅니다. 답변이 두 번 표시됩니다. 복사본은 비워둘 수도 있습니다.
3. **마커 번호로 키가 지정된 `isFullResponse: true`,**&#x200B;을(를) 포함한 `citations`개의 아티팩트를 항상 병합합니다. 통합 사본은 이미 있는 인용문을 반복하고 키로 병합하면 중복 항목이 제거됩니다. 일부 응답은 통합 사본에서 인용 *만*&#x200B;을(를) 전달하므로 건너뛰면 인용 항목이 손실됩니다. [인용](#structured)을 참조하세요.
4. 일부 상태 업데이트에 빈 `message`이(가) 있습니다. 무시합니다.
5. `"type": "reasoning"`이(가) 있는 데이터 파트는 에이전트가 수행 중인 작업에 대한 진행률 정보입니다. `text`을(를) 진행률 표시기로 표시하거나 무시합니다. 답변에 포함되어 있지 않습니다. 예: `{"type": "reasoning", "reasoningType": "thinking", "text": "Searching for the right courses…"}`. `reasoningType`은(는) 정보 제공용이므로 새 값이 나타날 수 있습니다.
6. 전환이 프로토콜 버전에 나열된 전환 종료 상태 중 하나의 상태 업데이트로 끝나고 스트림이 닫힙니다.

## 비 스트리밍 응답 읽기

차례가 완료되면 `SendMessage`에서 `result.task`을(를) 반환합니다(축약됨. `messageId` 및 `artifactId`과(와) 같은 필드는 생략되고 `…`은(는) 생략된 내용을 표시함).

```
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "task": {
      "id": "<taskId>",
      "contextId": "<contextId>",
      "status": { "state": "TASK_STATE_COMPLETED", "timestamp": "…" },
      "history":   [ { "role": "ROLE_AGENT", "parts": [{ "text": "The following" }], "metadata": { "isFullResponse": false } },
                     { "role": "ROLE_AGENT", "parts": [{ "text": " courses are" }],  "metadata": { "isFullResponse": false } },
                     {},
                     … ],
      "artifacts": [ { "name": "citations", "parts": [ { "data": { "metadata": { "1": [ … ] } }, "mediaType": "application/json" } ],
                       "metadata": { "isFullResponse": true } } ]
    }
  }
}
```

`status.message`에서 답변은 **아니요**&#x200B;입니다. 스트리밍과 동일한 방법으로 빌드합니다. `history`에서 `ROLE_AGENT` 항목의 `text` 부분을 순서대로 조인하고, `metadata.isFullResponse: true` 및 빈 항목이 있는 항목을 건너뜁니다(`history`)는 `role` 또는 `parts`이(가) 없는 빈 `{}` 개체를 포함할 수 있음). **every** `citations` 아티팩트에서 인용 읽기, 인용 번호로 병합 비스트리밍 응답에서 인용 아티팩트는 일반적으로 모두 `isFullResponse: true`을(를) 포함하므로 **이를 건너뛰지 마십시오**. 그렇지 않으면 답변에 소스가 없습니다.

**멀티턴 작업** 입력을 기다리는 작업(동일한 `taskId`)에 회신할 때 반환된 `history`에는 해당 작업의 이전 버전에서 만든 에이전트 메시지가 여전히 포함됩니다. 학습자 자신의 메시지는 포함되지 않습니다. 새 응답만 표시하려면 해당 작업에 대해 이전 응답에서 받은 항목 중 `history`개를 기억하고 해당 위치 이후의 항목만 처리합니다.

## 인용 및 구조화된 데이터

### 인용

응답 텍스트에 `[^1]` 또는 `[^8][^9]`과(와) 같은 마커가 있습니다. 각 마커는 이름이 `citations`인 아티팩트를 통해 확인됩니다. 해당 데이터 파트는 마커 번호를 소스의 **배열**&#x200B;에 매핑합니다(한 마커가 여러 소스를 참조할 수 있음). 스트리밍할 때 인용은 대개 두 번 도착합니다. 한 번은 대답 스트림으로, 한 번은 통합 사본(`isFullResponse: true`)으로 도착합니다. 비스트리밍 응답에서는 통합 사본에 *만* 표시될 수 있습니다. `isFullResponse`에 관계없이 항상 모든 `citations` 아티팩트를 처리하므로 마커 번호로 키가 지정됩니다. 따라서 중복은 줄어들고 손실되는 아티팩트는 없습니다.

소스 필드는 답변의 기준이 되는 항목에 따라 다릅니다.

| 답변 유형 | 소스 필드 | 표시 방법 |
| --- | --- | --- |
| 카탈로그 콘텐츠(강의, 학습 프로그램, 인증, 작업 지원) | `lo_id`, `lo_type`, `lo_name` | `lo_name` 표시. 자세한 내용은 `GET /primeapi/v2/learningObjects/{lo_type}:{lo_id}`(예: `course:1234567`)로 문의하십시오. `lo_id`은(는) 숫자 문자열(예: `"1234567"`)이지만 엔터티 참조는 접두사 형식을 사용합니다. |
| 방법 안내(Experience League) | `document_name`, `document_url`, `url`, `document_id` | `document_name` 표시; `document_url`에 대한 링크(대체 `url`). `null`일 수 있습니다. 링크 없이 이름을 표시합니다. |

```
{ "artifactUpdate": { "taskId": "<taskId>", "contextId": "<contextId>",
  "artifact": { "artifactId": "…", "name": "citations",
    "parts": [ { "data": { "metadata": {
      "1": [ { "lo_id": "1234567", "lo_type": "course", "lo_name": "Introduction to Data Analytics" } ]
    } } } ] } } }
```

인용 데이터 파트는 `"mediaType": "application/json"`을(를) 포함할 수도 있고 포함하지 않을 수도 있습니다. `mediaType`이(가) 아닌 아티팩트 이름 `citations`을(를) 사용하여 식별합니다. 인용의 다른 필드는 내부 필드로 취급하고 표시하지 않습니다.

### 구조화된 프레임

상담사는 텍스트 및 인용 외에도 구조화된 프레임을 상태 메시지 내의 JSON 데이터 파트 또는 명명된 가공물로 보낼 수 있습니다. 아티팩트 `name` 또는 `data.type`에서 디스패치하고 텍스트와 프레임을 도착하는 순서대로 유지합니다. 인식할 수 없는 형식은 무시합니다. 프레임은 차례로 끝날 때 통합된 `isFullResponse: true` 복사본에서도 반복됩니다. 텍스트의 경우 해당 복사본을 건너뛰면 두 번 표시되지 않습니다. 인용은 예외입니다(위 참조).

| 유형 | 위치 | 용도 |
| --- | --- | --- |
| `citations` | 아티팩트 이름 | 답변 마커의 소스(위) |
| `reasoning` | 상태 메시지의 데이터 부분 | 진행률 메모(표시할 옵션): `{"type": "reasoning", "reasoningType": "…", "text": "…"}` |
| `TOPIC_TREE_CARD` | 상태 메시지의 데이터 부분 | 학습자가 확인하거나 변경할 수 있는 학습 경로에 사용할 제안 항목입니다 |
| `LEARNING_PATH` | 상태 메시지의 데이터 부분 | 생성된 학습 경로 |
| `PERSONALIZED_PATH_SAVED` | 상태 메시지의 데이터 부분 | 경로가 저장되었는지 확인 |

## 특정 학습 개체에 대해 묻기

특정 학습 개체를 요약, 질문 또는 비교하려면 먼저 Adobe Learning Manager 검색 API로 개체를 식별한 다음 자리표시자 `{1}`, `{2}`.. 및 각 자리표시자를 정의하는 JSON 데이터 부분을 사용하여 메시지에 참조합니다.

### &#x200B;1. 학습 객체 찾기

```
curl --get 'https://<your-alm-domain>/primeapi/v2/search' \
  --header 'Authorization: oauth <access-token>' \
  --data-urlencode 'query=<search text>' \
  --data-urlencode 'page[limit]=5' \
  --data-urlencode 'autoCompleteMode=true' \
  --data-urlencode 'sort=relevance' \
  --data-urlencode 'matchType=phrase' \
  --data-urlencode 'filter.loTypes=course,learningProgram,certification,jobAid' \
  --data-urlencode 'filter.ignoreEnhancedLP=false' \
  --data-urlencode 'filter.snippetTypes=courseName,lpName,certificationName,jobAidName' \
  --data-urlencode 'include=model.instances' \
  --data-urlencode 'persistSearchHistory=false' \
  --data-urlencode 'highlightResults=false'
```

`query`만 필요하며 `instanceId`을(를) 가져오려면 `include=model.instances`이(가) 필요합니다. 다른 매개 변수는 학습자 대면 피커에 권장되는 설정입니다. `filter.loTypes`/`filter.snippetTypes`은(는) 결과를 지원되는 학습 개체 유형 및 해당 이름으로 제한하고, `autoCompleteMode` 및 `matchType=phrase`은(는) 형식 우선으로 일치를 조정하고, `persistSearchHistory=false`은(는) 이러한 조회를 학습자의 검색 기록에서 해제합니다.

| 엔터티 필드 | 검색 응답에서 가져오기 | 예 |
| --- | --- | --- |
| `loId` | `data[].relationships.model.data.id`(대체 `data[].id`) | `course:1234567` |
| `loType` | `data[].attributes.modelSubType` | `course` |
| `name` | `data[].attributes.name` | 데이터 분석 소개 |
| `instanceId` | `type: "learningObject"`이(가) 있고 `id`이(가) `loId`과(와) 동일한 `included[]` 항목을 찾습니다. 해당 `relationships.instances.data[].id` 값은 인스턴스를 식별합니다. `type: "learningObjectInstance"`을(를) 사용하여 `included[]` 항목 중에서 ID를 찾고 `isDefault: true` 및 `state: "Active"`을(를) 사용하는 항목을 선호합니다. 권장되지만 선택 사항: 기본 활성 인스턴스가 없으면 활성 인스턴스를 사용하거나 `instanceId`을(를) 생략하십시오. 상담사가 학습 개체에서 계속 답변합니다. | `course:1234567_7654321` |

### &#x200B;2. 메시지에서 참조

```
"message": {
  "messageId": "<unique-message-id>",
  "contextId": "<contextId, or omit>",
  "role": "ROLE_USER",
  "parts": [
    { "text": "Summarize {1}." },
    { "mediaType": "application/json",
      "data": { "entities": {
        "1": { "type": "LO", "loId": "course:1234567", "loType": "course",
               "instanceId": "course:1234567_7654321",
               "name": "Introduction to Data Analytics" } } } }
  ]
}
```

텍스트의 모든 자리 표시자에는 `entities`에서 일치하는 키가 있어야 합니다. 기타 예: &quot;{1}에 대한 필수 구성 요소는 무엇입니까?&quot;, &quot;{1}을(를) 완료한 후 무엇을 배울 수 있습니까?&quot;, &quot;{1}에서 주제 설명&quot;, &quot;{1}을(를) 기반으로 수정 계획 만들기&quot;

### &#x200B;3. 두 학습 객체 비교

동일한 데이터 파트에서 학습 개체당 하나의 키 사용:

```
"parts": [
  { "text": "Which of {1} and {2} is more suitable if I want to learn advanced computer architecture?" },
  { "mediaType": "application/json",
    "data": { "entities": {
      "1": { "type": "LO", "loId": "<first loId>",  "loType": "<loType>", "instanceId": "<instanceId>", "name": "<name>" },
      "2": { "type": "LO", "loId": "<second loId>", "loType": "<loType>", "instanceId": "<instanceId>", "name": "<name>" } } } }
]
```

## 개인화된 학습 경로 대화

&quot;데이터 엔지니어가 되도록 개인화된 학습 경로를 만듭니다.&quot;와 같은 일반적인 메시지로 시작합니다. 특수 매개 변수는 필요하지 않습니다. 그런 다음 대화는 여러 차례에 걸쳐 진행됩니다.

1. **목표 검색** - 상담사가 학습자의 역할, 목표, 시간대, 매주 시간과 이전 경험에 대해 묻습니다. 차례가 `INPUT_REQUIRED`에 끝납니다.
2. **주제 확인** - 상담사가 `TOPIC_TREE_CARD`을(를) 보냅니다. 학습자가 확인하거나 변경을 요청합니다.
3. **숙련도 확인** - 학습자는 간단한 퀴즈를 풀거나, 이전 경험을 설명하거나, 건너뛸 수 있습니다.
4. **경로 검토** — 상담사가 `LEARNING_PATH`을(를) 전송합니다. 대개 소개 텍스트와 저장/조정 프롬프트 사이에 있습니다. 학습자는 질문을 하거나 강의를 추가/제거/교체/재정렬하거나 목표를 변경할 수 있습니다.
5. **저장** — &quot;이 학습 경로 저장&quot; `PERSONALIZED_PATH_SAVED`을(를) 반환합니다. 저장이 실패하면(사용 가능한 콘텐츠 없음, 저장 경로 제한에 도달함, 서비스를 사용할 수 없음) 상담사는 텍스트 형식으로 이유를 설명합니다(표시).

모든 학습자 회신에 대해: 동일한 엔드포인트로 전송하고 `contextId`(및 상태가 `INPUT_REQUIRED`인 동안 `taskId`)을(를) 다시 사용하고, 새 `id`/`messageId` 값을 사용하고, 학습자의 단어를 다시 작성하지 않고 전달합니다.

일반적인 학습자는 대화 중에 다음과 같이 응답합니다. &quot;현재 소프트웨어 엔지니어이며 주 5시간 정도 사용할 수 있습니다.&quot;, &quot;이미 기본 Python과 SQL을 알고 있습니다.&quot;, &quot;이러한 주제가 좋아 보입니다. 계속.&quot;, &quot;두 번째 과정을 Apache Spark에 중점을 둔 과정으로 대체합니다.&quot;, &quot;이 학습 경로를 저장하십시오.&quot;

```
{ "type": "TOPIC_TREE_CARD",
  "title": "Cloud Data Engineering Foundations",
  "topics": [ { "title": "ETL/ELT Architecture and Ingestion Patterns",
                "description": "…", "target_level": "Intermediate",
                "subtopics": [ { "title": "ETL vs ELT" }, { "title": "CDC patterns" } ] } ] }

{ "type": "LEARNING_PATH",
  "pathName": "…", "pathDescription": "…", "totalDurationSecs": 14400, "timeframe": "…",
  "courses": [ { "courseID": "…", "courseName": "…", "courseDescription": "…", "loDuration": 3600,
                 "thumbnailUrl": "…", "courseType": "…",
                 "modules": [ { "moduleId": "…", "moduleName": "…", "contentType": "…",
                               "loResourceType": "…", "resourceType": "…", "duration": 1200 } ] } ] }

{ "type": "PERSONALIZED_PATH_SAVED", "title": "…", "pathId": "…" }
```

카탈로그 외부의 강의는 `null` `courseID`을(를) 가질 수 있으며 `externalUrl`, `externalProvider` 및 `channel`을(를) 포함합니다.

## 진단: `respondingEntity`

에이전트 메시지와 아티팩트는 응답을 생성한 내부 기능의 이름을 지정하는 배열인 `metadata.respondingEntity`을(를) 전달합니다. 질문이 예상대로 라우팅되었는지 확인하는 통합 테스트 및 원격 측정에 유용합니다.

| 볼 수 있는 값 | 일반 요청 |
| --- | --- |
| `yukonGenAiAgent`(인용 아티팩트는 `yukon_genai_agent`을(를) 표시할 수 있음) | 학습 콘텐츠에 대한 질문, 주제, 기술 또는 역할별로 강의, 인증, 학습 계획 또는 작업 지원 찾기, 학습 객체 요약 또는 비교, `entities`과(와) 함께 질문 |
| `knowledgeAgent` | Adobe Learning Manager 사용 방법 질문 |
| `plpAgent` | 학습 과정 대화 |
| `orchestratoragent` | 인사말과 일반적인 &quot;당신은 무엇을 할 수 있습니까&quot; 질문에 직접 대답했습니다 |

해당 값을 진단만으로 취급하십시오. 값이 변경될 수 있으며, 철자가 동일한 응답에서 이벤트 간에 다를 수 있습니다(예: 메시지에서는 `yukonGenAiAgent`이지만 인용 아티팩트에서는 `yukon_genai_agent`, 또는 `knowledgeAgent` 및 `knowledgeagent`). 따라서 비교하기 전에 표준화하십시오(소문자를 사용하고 `_`을(를) 제거하십시오). 이 응답이 없을 수 있으며(따라서 다른 유효한 응답을 거부하지 마십시오), 인증이나 클라이언트 측의 요청 라우팅에 이 응답을 사용해서는 안 됩니다.

## 오류수 {#errors}

프로토콜 오류는 **HTTP 200**&#x200B;을(를) 사용하는 JSON-RPC `error` 개체로 반환됩니다. `error.data`에 `google.rpc.ErrorInfo` 항목이 포함된 경우 `reason`은(는) 메시지 텍스트보다 선호하는 안정적인 기계 판독 가능 코드입니다.

이는 `SendStreamingMessage`에도 적용됩니다. 요청이 거부되면(예: 잘못된 매개 변수 또는 완료된 작업으로 보낸 메시지) 응답은 이벤트 스트림이 아닌 `Content-Type: application/json`을(를) 포함하는 단일 JSON-RPC 오류입니다. 응답 `Content-Type`을(를) 서버 전송 이벤트로 구문 분석하기 전에 확인하십시오.

```
{ "jsonrpc": "2.0", "id": "1",
  "error": { "code": -32001, "message": "Task not found",
    "data": [ { "@type": "type.googleapis.com/google.rpc.ErrorInfo",
                "reason": "TASK_NOT_FOUND", "domain": "a2a-protocol.org", "metadata": {} } ] } }
```

| 코드 | 이유 | LP를 |
| --- | --- | --- |
| 401 | — | 토큰이 누락되었거나, 형식이 잘못되었거나, 만료되었거나, 알 수 없습니다. 본문은 누락되었거나 잘못된 형식의 토큰과 만료되었거나 알 수 없는 토큰의 JSON에 대한 HTML 상태입니다([인증](#auth) 참조). 상태 코드만 사용: 헤더가 있고 형식이 올바른지 확인하고 토큰을 새로 고친 후 한 번 다시 시도하십시오. 다시 실패하면 학습자에게 로그인을 요청하십시오. |
| HTTP 429 | — | 요청 수가 너무 많습니다. `Retry-After` 헤더가 있는 경우 해당 시간 동안 기다립니다. 그렇지 않으면 기하급수적으로 느려집니다. 빡빡한 루프로 다시 시도하지 마십시오. |
| `-32601` | — | 알 수 없는 메서드 이름입니다(프로토콜 버전의 메서드 이름 확인). |
| `-32602` | `INVALID_PARAMS` | 잘못된 요청입니다(예: `message` 누락). 필드 세부 정보는 `error.data`에 있습니다. |
| `-32001` | `TASK_NOT_FOUND` | 알 수 없는 작업에 대한 `GetTask`/`CancelTask`. |
| `-32002` | `TASK_NOT_CANCELABLE` | 이미 완료된 작업을 취소합니다. |
| `-32004` | `UNSUPPORTED_OPERATION` | 완료된 작업에 메시지를 보내는 중입니다(예: 완료된 차례의 `taskId` 다시 사용). `contextId`만 사용하여 후속 작업을 보냅니다. |
| `-32005` | `CONTENT_TYPE_NOT_SUPPORTED` | 지원되지 않는 부품 유형(예: 파일 또는 이미지 부품) |
| `-32009` | `VERSION_NOT_SUPPORTED` | `A2A-Version` 헤더가 `1.0` 또는 `0.3`이(가) 아닌 버전으로 설정되거나 `GetExtendedAgentCard`과(와) 같은 1.0 전용 메서드가 0.3으로 호출되었습니다. |

위의 코드는 A2A 1.0 요청에 적용됩니다. A2A 0.3 요청은 이러한 경우 중 일부에 대해 일반 `-32603`을(를) 받을 수 있습니다(예: 완료된 작업 취소).

상담사 자체가 답변을 완료할 수 없는 경우(예: 종속 서비스를 일시적으로 사용할 수 없는 경우), 보통 오류가 아닌 설명 텍스트 메시지로 회신하며 학습자에게 표시합니다.

## 제한 및 지원되지 않는 기능

| 주제 | 세부 사항 |
| --- | --- |
| 속도 제한 | 요청 비율은 학습자당 제한됩니다. 정확한 제한은 게시되지 않으며 변경될 수 있습니다. 단일 대화형 학습자를 위한 설계(한 번에 하나의 요청, 각 답변을 대기 중)하고 [오류](#errors)에 설명된 대로 HTTP 429를 처리합니다. |
| 응답 시간 | 일반적으로 5~30초이며 학습 경로 단계는 더 오래 걸릴 수 있습니다. 클라이언트 시간 제한을 120초 이상 사용하십시오. |
| 입력 | 텍스트와 학습 개체 참조용 JSON 데이터 파트 파일, 이미지 및 원시 바이트 부분은 지원되지 않습니다. |
| 전송 | HTTPS를 통한 JSON-RPC 전용. REST 및 gRPC 바인딩이 제공되지 않습니다. |
| 푸시 알림 | 지원되지 않습니다. 스트리밍 또는 `GetTask`을 사용하여 나중에 작업을 확인하십시오. |
| 범위 | 학습자 사용 사례만 사용 방법 안내에서는 Adobe Learning Manager을 관리자, 작성자 또는 관리자 작업이 아닌 학습자로 사용하는 방법에 대해 다룹니다. |

## 프로토콜 및 기술 참조

| 기능 | 세부 사항 |
| --- | --- |
| 공개 에이전트 | `almLearnerAssistant` |
| 프로토콜 버전 | A2A 1.0(현재, `A2A-Version: 1.0`). 이전 A2A 클라이언트와의 호환성을 위해 레거시 0.3 스타일 호출도 허용됩니다. |
| 전송 | HTTPS를 통한 JSON-RPC 2.0 |
| 메서드(1.0) | `SendMessage`, `SendStreamingMessage`, `GetTask`, `CancelTask`, `GetExtendedAgentCard` |
| 스트리밍 | `SendStreamingMessage`(1.0) 또는 `message/stream`(0.3)을 통해 지원됨 - 응답이 생성될 때 점진적으로 전달됨 |
| 입력 형식 | `text/plain`, `application/json` |
| 출력 형식 | `text/plain`, JSON 데이터 파트 및 아티팩트의 구조화된 데이터 포함 |
| 인증 | Adobe Learning Manager OAuth 액세스 토큰(`Authorization: oauth <token>`) |
| 공급자 | Adobe |

## 클라이언트 구현 체크리스트

1. `/.well-known/agent-card.json`을(를) 가져와서 프로토콜 버전에 대해 `supportedInterfaces`의 끝점을 사용합니다. 하드 코딩하지 마십시오. 로그인 후 `GetExtendedAgentCard`에 전화하여 학습자 계정에 대해 활성화된 기능을 확인합니다.
2. HTTP 401에서 `Authorization: oauth <token>` 전송 시 토큰을 새로 고치고 한 번 다시 시도한 다음 학습자에게 로그인을 요청합니다. 토큰을 하드 코딩하거나 로그하거나, URL에 넣거나, 브라우저 쿠키를 복사하지 마십시오.
3. `A2A-Version: 1.0`을(를) 보내고 1.0 메서드 이름과 메시지 형식(또는 일관되게 0.3)을 사용합니다.
4. 모든 요청에 대해 새 `id` 및 `messageId`을(를) 생성합니다.
5. 첫 번째 순서에서는 `contextId`을(를) 생략하고 반환된 항목을 다시 사용하여 후속 작업을 수행합니다. `INPUT_REQUIRED`에 회신할 때만 `taskId`을(를) 추가하세요.
6. 각 SSE `data:` 이벤트를 개별적으로 구문 분석하고 `\r\n`개의 줄 끝을 수락합니다.
7. 답변 텍스트 부분을 순서대로 추가하고 `isFullResponse: true`을(를) 사용하여 텍스트와 프레임을 건너뜁니다.
8. 마커 번호로 키잉된 **매** `citations` 아티팩트(`isFullResponse: true`개 포함)를 통해 `[^n]` 마커를 해결합니다. 학습 개체 및 문서 인용을 모두 지원합니다.
9. OAuth 응용 프로그램에서 학습자 액세스 토큰을 사용하고 새로 고침 토큰으로 새로 고침한 다음 JWT가 아닌 불투명으로 처리합니다.
10. `result.task`에서 `SendMessage`에 대한 작업을 읽지만 `result`에서 `GetTask`/`CancelTask`에 대해 직접 읽습니다.
11. 아티팩트 이름 또는 `data.type`을(를) 기준으로 구조화된 프레임을 디스패치하고, 해당 순서를 유지하고, 알 수 없는 유형은 무시합니다.
12. `TASK_STATE_COMPLETED`, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_FAILED`, `TASK_STATE_CANCELED` 및 `TASK_STATE_REJECTED`을(를) 회전 종료로 취급합니다(0.3: `"final": true`).
13. ErrorInfo `reason`이(가) 있는 경우 오류를 처리하고, 그렇지 않으면 `error.code`을(를) 처리합니다. HTTP 429에서 다시 끄고 시간 제한을 120초 이상 사용합니다.
14. 학습자의 단어를 변경하지 않고 전달합니다. 라우팅 지침 또는 클라이언트측 라우팅을 추가하지 마십시오.
15. 진단에만 `respondingEntity`을(를) 사용하십시오.

## 브라우저 기반 클라이언트

A2A 끝점은 웹 페이지의 CORS(교차 원본) 요청을 지원하지 않습니다. 서버 또는 다른 백엔드 구성 요소에서 호출하고 브라우저 코드가 아닌 서버측에서 액세스 토큰을 유지합니다.

통합에 대한 질문이 있으면 Adobe Learning Manager 계정 팀에 문의하십시오.
