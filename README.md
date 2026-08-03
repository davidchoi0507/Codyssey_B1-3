# [프로젝트 1] 노코드 자동화 도구 비교 분석 보고서


---

**작성자:** 최다인

**작성일:** 2026-08-03


## 1. 개요 및 워크플로우 정의

본 보고서는 동일한 조건 분기 워크플로우를 서로 다른 대표 노코드 자동화 플랫폼인 **Make**와 **Zapier**로 구현하고, 두 도구의 기능, 편의성, 실행 방식 및 비용 효율성을 종합적으로 비교·분석한 문서입니다.

실습 및 데이터 검증을 위해 설계한 공통 워크플로우 구조는 다음과 같습니다.



* **Trigger (1개):** Google Forms — 새로운 응답 제출 감지
* **Condition Branching (1개):** 라우터/필터를 통한 A/B 선택지 조건 분기
* **Path A Action:** Google Sheets — 'A' 선택 시 시트에 데이터 행 추가 (Add/Create Row)
* **Path B Action:** Discord — 'B' 선택 시 지정 채널로 이슈 알림 메시지 발송 (Send Message)


## 2. 도구별 구현 과정 요약


### 2.1 Make 구현 과정

![alt_text](Resource/01_make.png)

* **Trigger 연결:** Google Forms (Watch Responses) 모듈을 배치하고 구글 계정 및 테스트 폼을 연결.
* **Router 설정:** 트리거 후단에 Router를 연결하고 2개의 실행 경로 생성.
* **Filter 지정:**
    * **Path A Filter:** Text operators: Equal to 조건으로 선택값이 'A'인 경우만 통과.
    * **Path B Filter:** Text operators: Equal to 조건으로 선택값이 'B'인 경우만 통과.
* **Action 모듈 매핑:**
    * **Path A:** Google Sheets (Add a Row) 모듈을 연결하여 구글 시트 항목 매핑.
    * **Path B:** Discord (Send a Webhook Message) 모듈을 연결하여 지정된 Webhook URL로 "Issue 발생!" 메시지 설정.


### 2.2 Zapier 구현 과정

![alt_text](Resource/01_zapier.png)

1. **Trigger 연결:** Google Forms (New Form Response) 선택 후 계정 및 테스트 폼 연결.
2. **Paths 설정:** Paths by Zapier 내장 앱을 추가하여 Path A와 Path B 규칙 정의.
    * **Path A Rule:** (Text) Exactly matches 조건으로 'A' 지정.
    * **Path B Rule:** (Text) Exactly matches 조건으로 'B' 지정.
3. **Action 모듈 매핑:**
    * **Path A:** Google Sheets (Create Spreadsheet Row) 설정.
    * **Path B:** Discord (Send Channel Message) 설정 후 디스코드 채널 연결 및 메시지 작성.


## 3. Make vs Zapier 5대 핵심 항목 비교 분석


<table>
  <tr>
   <td><strong>비교 항목</strong>
   </td>
   <td><strong>Make</strong>
   </td>
   <td><strong>Zapier</strong>
   </td>
  </tr>
  <tr>
   <td><strong>1. UI/UX 및 설계 방식</strong>
   </td>
   <td><strong>시각적 노드(캔버스) 기반:</strong> 2차원 드래그 앤 드롭 캔버스로 전체 흐름과 조건 분기를 한눈에 파악 가능.
   </td>
   <td><strong>리스트(단계별) 기반:</strong> 위에서 아래로 내려오는 직관적 수직 구조. Copilot(AI) 지원으로 프롬프트 생성 용이.
   </td>
  </tr>
  <tr>
   <td><strong>2. 설정 난이도 및 접근성</strong>
   </td>
   <td><strong>보통 ~ 높음:</strong> 데이터 변수 매핑 및 파싱 함수 적용 시 학습 곡선이 필요하나 세밀한 제어 가능.
   </td>
   <td><strong>매우 쉬움:</strong> 초보자 친화적 인터페이스. 자연어 입력만으로 뼈대를 자동 생성해 주는 Copilot 제공.
   </td>
  </tr>
  <tr>
   <td><strong>3. 데이터 가공 및 오류 처리</strong>
   </td>
   <td><strong>고급 제어 가능:</strong> 모듈별 독립된 Error Handler(Ignore, Rollback, Resume 등) 배치 및 내장 포맷팅 함수 제공.
   </td>
   <td><strong>기본 처리 중심:</strong> Formatter 앱을 별도 액션으로 추가해야 하며, 세밀한 에러 예외처리는 유료 플랜 중심.
   </td>
  </tr>
  <tr>
   <td><strong>4. 실행 로그 및 디버깅</strong>
   </td>
   <td><strong>시각적 버블 검수:</strong> 각 모듈별 데이터 입출력 패킷(Bundle)을 동그라미 버블로 즉시 확인하여 디버깅 용이.
   </td>
   <td><strong>Zap History 텍스트 로그:</strong> 단계별 성공/실패 여부를 텍스트 목록 형태로 추적 및 확인.
   </td>
  </tr>
  <tr>
   <td><strong>5. 무료 플랜 범위 및 가성비</strong>
   </td>
   <td><strong>월 1,000 Operations:</strong> 모듈 수행 단위로 차감되며, 복잡한 다단계 시나리오 구축 시 압도적 가성비 제공.
   </td>
   <td><strong>월 100 Tasks:</strong> 액션 완료 건당 차감되어 다단계 자동화 구성 시 무료 한도 소진이 매우 빠름.
   </td>
  </tr>
</table>



## 4. 도구별 장단점 및 종합 평가


### 4.1 Make



* **장점:**
    * 자유로운 캔버스 구조로 복잡한 다중 분기 및 루프(Loop) 구현이 직관적임.
    * 모듈별 에러 핸들링 노드를 직접 연결하여 시스템 안정성을 획기적으로 높일 수 있음.
    * 무료 플랜에서도 1,000 Operations를 제공하여 다단계 프로젝트 구축에 유리함.
* **단점:**
    * 초기 진입 장벽이 있으며, 데이터 매핑 시 세미콜론이나 구조 파악에 주의가 필요함.


### 4.2 Zapier



* **장점:**
    * Copilot 기능으로 아이디어를 입력하면 몇 초 만에 완성형 워크플로우 뼈대 생성.
    * 연동 가능한 앱 생태계가 매우 넓으며, 설정 절차가 간결하여 즉각적인 구현 가능.
* **단점:**
    * 무료 플랜의 Task 한도(100건)가 매우 적어 다단계 워크플로우 운영에 제약이 큼.
    * 시각적 라우팅 확인이 어렵고, 세밀한 데이터 변환을 위해 별도 Formatter 단계를 추가해야 함.


## 5. 프로젝트 2에서 Make를 최종 선택한 이유

초기 단기 설정 및 단순 선형 워크플로우 구축 측면에서는 Zapier의 Copilot과 직관적인 UI가 뛰어난 편의성을 제공하였습니다. 그럼에도 불구하고 복잡도가 높은 **[프로젝트 2] 자유 주제 자동화**의 구현 도구로 **Make**를 최종 선택한 명확한 이유는 다음과 같습니다.



1. **복잡한 AI 파이프라인 및 라우팅의 시각적 명확성:** 프로젝트 2와 같이 AI 초안 생성, 데이터 파싱, 다중 디스코드/시트 업데이트 등 복잡한 단계가 결합된 시나리오에서는 2차원 캔버스 형태의 Make가 흐름 제어 및 관리 면에서 훨씬 우수합니다.
2. **정교한 오류 처리(Error Handling) 체계:** 외부 API(Gemini, Google Sheets 등) 호출 실패 시 전체 시스템이 중단되지 않고 디스코드로 에러 로그를 우회 전송하는 등 모듈 단위 예외 처리 노드를 설계할 수 있는 유일한 도구입니다.
3. **고급 내장 함수 지원:** 별도의 비용이나 유료 앱 추가 없이 formatDate, 텍스트 파싱 등 데이터 변환 함수를 필드 내에서 즉시 처리할 수 있어 데이터 정교성이 높습니다.
4. **실시간 데이터 디버깅(Visual Inspection):** 실행 직후 데이터 흐름을 모듈별 입출력 버블 형태로 검수할 수 있어, AI 프롬프트 응답값이나 시트 행 번호 매핑 오류를 디버깅하는 속도가 월등히 빠릅니다.
5. **무료 플랜 용량 및 비용 효율성:** 다단계 액션이 실행되는 프로젝트 2의 구조 특성상, Zapier의 100 Tasks 한도는 수차례의 테스트만으로도 즉시 소진됩니다. 반면 Make는 월 1,000 Operations를 제공하므로 충분한 테스트 및 안정적 운영이 가능합니다.


# [프로젝트 2] 자유 주제 자동화 설계 및 구현 보고서


---

작성자: 최다인

작성일: 2026-08-03


## 1. 업무 문제 정의 및 프로젝트 개요


### 1.1 프로젝트명 및 개요



* 프로젝트명: 루멘스 레코드(LUMENs Records) 통합 문의 및 대응 자동화 시스템
* 작성자: 최다인
* 작성일: 2026-07-06
* 사용 도구: Make (Free Plan), Google Forms, Google Sheets, Google Gemini API, Discord Webhook


### 1.2 반복 업무 문제 정의

가상 레코드사이자 기획·디자인 스튜디오인 **루멘스 레코드(LUMENs Records)**로 접수되는 고객 문의(비주얼 아트워크/IP 기획 vs 커스텀 케이블/인이어 하드웨어)가 정형화되어 있지 않아, 기존에는 수동으로 문의 종류를 분류하고, 구글 시트에 기록하며, 채널별 담당자 전달 및 답장 초안을 일일이 작성하는 데 매일 30분 이상의 비효율적인 시간이 소요되었습니다.


### 1.3 자동화 목표 및 도구 선정 이유



* **자동화 목표:** 구글 폼 접수 즉시 Gemini AI가 문의 내용을 분석해 1차 답장 초안을 자동 생성하고, 구글 시트 마스터 DB에 적재함과 동시에 디스코드 전용 채널로 실시간 알림을 발송하는 완벽 무인 자동화 파이프라인 구축.
* **Make 선정 이유:** 복잡한 조건 분기(Router) 처리와 AI 연동 프롬프트 가공, 에러 발생 시 우회 노드를 연결하는 예외 처리(Error Handler) 파이프라인 구성이 2차원 캔버스 환경에서 가장 용이하여 선택.


## 2. 워크플로우 아키텍처 및 흐름 설계

![alt_text](Resource/02_make.png)

### 2.1 워크플로우 아키텍처

```
[Trigger: Google Forms (Watch Responses)] \
       │ \
       ▼ \
[Router (Flow Control)] \
 ├── 경로 A Filter: "아트워크 / IP 라이선싱 / 기획 프로젝트" \
 │   ├── [Action A-1: Google AI Gemini (Generate Content)] ──> 1차 답장 초안 생성 \
 │   ├── [Action A-2: Google Sheets (Add a Row)] ───────────> 시트 기록 \
 │   │   └── [Add Error Handler: Discord Webhook (#00-error-log)] \
 │   └── [Action A-3: Discord Webhook (#01-artwork-brief)] ───> 실시간 채널 알림 \
 │ \
 └── 경로 B Filter: "커스텀 하드웨어 / 케이블 제작 요청" \
     ├── [Action B-1: Google AI Gemini (Generate Content)] ──> 1차 답장 초안 생성 \
     ├── [Action B-2: Google Sheets (Add a Row)] ───────────> 시트 기록 \
     │   └── [Add Error Handler: Discord Webhook (#00-error-log)] \
     └── [Action B-3: Discord Webhook (#02-hardware-order)] ───> 실시간 채널 알림
```


### 2.2 모듈별 세부 역할 정의


<table>
  <tr>
   <td><strong>구분</strong>
   </td>
   <td><strong>사용 모듈</strong>
   </td>
   <td><strong>세부 기능 및 설정 내용</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Trigger</strong>
   </td>
   <td>Google Forms (Watch Responses)
   </td>
   <td>신규 고객 문의 양식 제출 즉시 감지 및 입력 데이터 덤프
   </td>
  </tr>
  <tr>
   <td><strong>Flow Control</strong>
   </td>
   <td>Router
   </td>
   <td>'문의 유형' 필드 값에 따라 경로 A(아트워크/기획)와 경로 B(하드웨어)로 라우팅
   </td>
  </tr>
  <tr>
   <td><strong>AI Action</strong>
   </td>
   <td>Google AI Gemini (gemini-1.5-flash)
   </td>
   <td>접수된 문의 내용을 바탕으로 3줄 요약 및 페르소나 적용 1차 답장 초안 자동 생성
   </td>
  </tr>
  <tr>
   <td><strong>Data Action</strong>
   </td>
   <td>Google Sheets (Add a Row)
   </td>
   <td>'루멘스 레코드_문의로그_마스터' 시트에 접수일시, 성함, 문의유형, AI답장초안 기록
   </td>
  </tr>
  <tr>
   <td><strong>Notification</strong>
   </td>
   <td>Discord Webhook
   </td>
   <td>문의 성격에 따라 #01-artwork-brief 또는 #02-hardware-order 전용 채널로 즉시 발송
   </td>
  </tr>
</table>



## 3. AI 연동 프롬프트 설계 (보너스 과제 1)

Google AI Gemini 모듈에 적용된 경로별 시스템 및 유저 프롬프트 설계 내용입니다.


<table>
  <tr>
   <td><strong>경로 구분</strong>
   </td>
   <td><strong>페르소나 설정 및 프롬프트 전문</strong>
   </td>
  </tr>
  <tr>
   <td><strong>경로 A</strong>
<p>
<strong>(아트워크 / IP 기획)</strong>
   </td>
   <td><strong>[페르소나]:</strong> 루멘스 레코드(Lumens Records) 브랜드 에이전트
<p>
<strong>[프롬프트]:</strong>
<p>
"당신은 루멘스 레코드의 브랜드 에이전트입니다. 접수된 고객의 아트워크/기획 문의 내용을 바탕으로 정중하고 감각적인 1차 안내 답장 초안을 작성해주세요.
<p>
[고객 문의 정보]
<p>
- 이름/레이블: {{1.이름/레이블명}}
<p>
- 상세 내용: {{1.상세문의내용}}
<p>
[조건]
<p>
1. 문의 내용을 3줄로 핵심 요약하세요.
<p>
2. 루멘스 레코드 특유의 감각적이고 정중한 톤앤매너로 1차 답장 초안을 작성하세요."
   </td>
  </tr>
  <tr>
   <td><strong>경로 B</strong>
<p>
<strong>(커스텀 하드웨어)</strong>
   </td>
   <td><strong>[페르소나]:</strong> 루멘스 레코드 하드웨어 커스텀 담당자
<p>
<strong>[프롬프트]:</strong>
<p>
"당신은 루멘스 레코드의 하드웨어 커스텀 담당자입니다. 커스텀 케이블/인이어 제작 문의를 바탕으로 안내 답장 초안을 작성해주세요.
<p>
[고객 문의 정보]
<p>
- 이름/레이블: {{1.이름/레이블명}}
<p>
- 상세 내용: {{1.상세문의내용}}
<p>
[조건]
<p>
1. 요청된 스펙을 3줄로 요약하세요.
<p>
2. 커스텀 제작 안내 및 1차 답장 초안을 작성하세요."
   </td>
  </tr>
</table>



## 4. 에러 핸들링 및 예외 처리 설계 (보너스 과제 2)



1. **장애 대응 설계:** 구글 시트 데이터 적재 시 API 네트워크 오류나 시트 권한 문제 등으로 저장이 실패하더라도 전체 워크플로우가 멈추거나 데이터가 손실되지 않도록 Google Sheets 모듈 후단에 **Add Error Handler** 노드를 연결하였습니다.
2. **우회 경고 알림:** 오류 발생 시 전용 예외 처리 채널인 Discord #00-error-log 웹후크로 장애 발생 타임스탬프와 오류 메세지를 즉시 전송하여 담당자가 즉각 조치할 수 있도록 구현했습니다.


## 5. 보안 및 실행 검증 결론



1. **보안 및 마스킹:** 제출물 및 시스템 설정 시 Gemini API Key, Discord Webhook Token, 개인 이메일 주소 등 민감한 정보는 모두 *** 마스킹 처리하여 보안 제약 조건을 준수했습니다.
1. **실행 검증:** Google Forms 실제 응답 제출 테스트를 통해 경로 A 및 경로 B 조건 분기 동작, Gemini AI 초안 생성, 구글 시트 마스터 DB 적재, 디스코드 채널 알림 발송까지 무인 자동화 파이프라인 전 과정을 검증 완료했습니다.
