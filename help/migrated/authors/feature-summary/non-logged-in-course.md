---
title: 학습 개체용 검색 메타데이터 관리
description: 메타 제목과 메타 설명을 편집하여 강의, 학습 경로 및 인증이 Adobe Learning Manager의 검색 엔진 및 AI 도우미에 표시되는 방식을 제어합니다.
source-git-commit: d0e6ca1bc7e74c18b555ee253caae2ee4b7c8943
workflow-type: tm+mt
source-wordcount: '426'
ht-degree: 0%
---
<!--
# Create a course for non-logged-in Learners

Adobe Learning Manager allows Authors to make selected self-paced modules available to visitors without requiring them to sign in. This helps prospective learners preview course content before creating an account and allows organizations to make learning content accessible to a wider audience.

As an Author, you can control which supported course modules are publicly consumable, restrict public access when needed, and manage metadata for courses, learning paths and certifications to improve discoverability through search engines and AI assistants.
-->

# 학습 개체용 검색 메타데이터 관리

작성자는 Adobe Learning Manager을 통해 강의, 학습 경로 및 인증에 대한 메타데이터를 관리하여 검색 엔진 및 AI 비서를 통해 검색 기능을 개선할 수 있습니다. 이는 예비 학습자들이 관련 학습 기회를 발견하는 데 도움이 된다.

작성자는 학습 객체의 메타 제목과 메타 설명을 관리하여 해당 정보가 검색 결과에 표시되는 방식을 제어할 수 있습니다.

>[!NOTE]
> 
> 책임자가 공개 카탈로그를 활성화하고 연결된 카탈로그를 공개하는 경우에만 학습 객체를 공개적으로 검색할 수 있습니다. 사용자 정의 메타데이터 편집을 수행하려면 관리자 구성이 필요합니다. 사용자 정의 도메인이 있는 계정에 대해서만 검색 및 AI 검색을 사용할 수 있습니다.

## 학습 객체에 대한 검색 및 AI 메타데이터 편집

책임자가 자동 메타데이터 생성을 활성화하면 Adobe Learning Manager에서는 메타 제목, 메타 설명 및 구조화된 데이터를 포함하여 강의, 학습 경로 및 인증에 대한 메타데이터가 자동으로 생성됩니다. 검색 엔진과 AI 어시스턴트는 이 정보를 활용해 학습 객체 세부 정보를 찾아내 표시합니다. 모듈 콘텐츠를 받지 않습니다.

**검색 및 AI 메타데이터** 페이지는 관리자가 **공용 카탈로그** 설정에서 **작성자가 각 학습 개체에 대해 작성**&#x200B;하도록 설정한 경우에만 게시된 강의, 학습 경로 및 인증에 대해서만 사용할 수 있습니다. 이 옵션을 활성화하지 않으면 Adobe Learning Manager에서 자동으로 생성된 메타데이터를 사용합니다.

작성자는 강의, 학습 경로 및 인증에 대한 메타 제목과 메타 설명을 제공할 수 있습니다. 기본값은 다음과 같습니다.

- **메타 제목**: 학습 개체 제목을 사용합니다.

- **메타 설명**: 학습 개체에 간단한 설명을 사용합니다.

게시된 강의의 메타데이터를 사용자 정의하려면 다음과 같이 하십시오.

1. **강의 카탈로그** 페이지로 이동합니다.

2. 메타데이터를 편집할 강의를 엽니다.

   ![강의 검색 메타데이터 페이지](./assets/course-search-metadata-page.png)

3. **메타데이터 검색**&#x200B;을 선택합니다.

   그러면 다음 세부 정보가 포함된 강의 **메타데이터 검색** 페이지가 열립니다.

   1. **메타 제목**: 학습 개체 제목을 표시합니다.

   2. **메타 설명**: 학습 개체의 간단한 설명을 표시합니다.

4. **편집**&#x200B;을 선택합니다.

   ![강의 검색 메타데이터 편집](./assets/edit-course-search-metadata.png)

5. 강의에 대한 **메타 제목** 및 **메타 설명**&#x200B;을 입력하십시오.

6. **저장**&#x200B;을 선택합니다.

   검색 엔진과 AI 도우미는 편집하는 필드에 대해 자동으로 생성된 값 대신 사용자 정의된 값을 사용합니다. 메타 제목이나 메타 설명만 사용자 정의할 경우 다른 필드는 자동으로 생성된 값을 유지합니다.

### 자주 묻는 질문

<!--
+++ Why cannot an Author see the public consumption option?

The public consumption controls are available to Authors only after the Administrator enables public content playback in the Public Catalog settings. The Administrator must verify that public content playback is enabled in **Admin Settings** > **Public Catalog**.

+++
-->

+++ 작성자가 검색 메타데이터를 추가하거나 편집할 수 없는 이유는 무엇입니까?

메타 제목 및 메타 설명을 편집하는 옵션은 학습 객체가 게시된 후에만 사용할 수 있습니다. 작성자는 학습 객체의 검색 메타데이터를 추가하거나 편집하기 전에 해당 학습 객체를 게시해야 합니다.

+++
