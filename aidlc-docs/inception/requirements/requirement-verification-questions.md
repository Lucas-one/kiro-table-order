# Requirements Verification Questions

아래 질문들에 답변해 주세요. 각 질문의 `[Answer]:` 태그 뒤에 선택한 옵션 문자를 입력해 주세요.
선택지 중 맞는 것이 없으면 마지막 옵션(Other)을 선택하고 설명을 추가해 주세요.

---

## Question 1
백엔드(서버) 기술 스택으로 어떤 것을 사용하시겠습니까?

A) Node.js + Express (JavaScript/TypeScript)
B) Spring Boot (Java/Kotlin)
C) Django / FastAPI (Python)
D) NestJS (TypeScript)
X) Other (please describe after [Answer]: tag below)

[Answer]: 

## Question 2
프론트엔드(고객용 + 관리자용 UI) 기술 스택으로 어떤 것을 사용하시겠습니까?

A) React (JavaScript/TypeScript)
B) Vue.js
C) Next.js (React 기반 풀스택)
D) Angular
X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 3
데이터베이스로 어떤 것을 사용하시겠습니까?

A) PostgreSQL
B) MySQL
C) Amazon DynamoDB (NoSQL)
D) MongoDB
X) Other (please describe after [Answer]: tag below)

[Answer]: X. 어떤걸 추천해? 상황별로 알려줘.

## Question 4
배포 환경은 어떻게 계획하고 계십니까?

A) AWS 클라우드 (EC2, ECS, Lambda 등)
B) 로컬/온프레미스 서버
C) Docker Compose 기반 로컬 개발 환경만 (MVP 단계)
D) Vercel / Netlify 등 PaaS
X) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 5
고객용 UI와 관리자용 UI를 어떻게 구성하시겠습니까?

A) 하나의 프론트엔드 앱에서 라우팅으로 분리 (모노리스 프론트엔드)
B) 고객용과 관리자용을 별도 프론트엔드 앱으로 분리
C) 고객용은 모바일 웹 최적화, 관리자용은 데스크톱 웹으로 별도 구성
X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 6
메뉴 이미지 관리는 어떻게 하시겠습니까? (요구사항에 이미지 URL로 명시되어 있습니다)

A) 외부 이미지 URL 직접 입력 (별도 이미지 호스팅 없음)
B) AWS S3 등 클라우드 스토리지에 업로드 후 URL 사용
C) 서버 로컬 파일 시스템에 저장
X) Other (please describe after [Answer]: tag below)

[Answer]: 추천해줘.

## Question 7
프로젝트 구조를 어떻게 구성하시겠습니까?

A) 모노레포 (프론트엔드 + 백엔드를 하나의 저장소에서 관리)
B) 멀티레포 (프론트엔드와 백엔드를 별도 저장소로 분리)
X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 8
주문 상태 실시간 업데이트(고객 화면)에 대해 요구사항에 "선택사항"으로 명시되어 있습니다. MVP에 포함하시겠습니까?

A) 예 - 고객 화면에서도 SSE로 주문 상태 실시간 업데이트 포함
B) 아니오 - 관리자 화면만 SSE 실시간 업데이트, 고객 화면은 수동 새로고침 또는 폴링
X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 9
동시 접속 규모를 어느 정도로 예상하십니까? (MVP 기준)

A) 소규모 - 단일 매장 (테이블 10~30개, 동시 접속 50명 이하)
B) 중규모 - 소수 매장 (2~5개 매장, 동시 접속 100~200명)
C) 대규모 - 다수 매장 (10개 이상 매장, 동시 접속 500명 이상)
X) Other (please describe after [Answer]: tag below)

[Answer]: B

## Question 10
메뉴 관리 기능이 MVP 범위에 명시적으로 포함되어 있지 않습니다. MVP에 메뉴 관리(등록/수정/삭제)를 포함하시겠습니까?

A) 예 - 관리자 화면에서 메뉴 CRUD 기능 포함
B) 아니오 - MVP에서는 DB에 직접 시드 데이터로 메뉴 등록, 관리 UI는 이후 추가
X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Question 11: Security Extensions
이 프로젝트에 보안 확장 규칙(SECURITY rules)을 적용하시겠습니까?

A) 예 - 모든 SECURITY 규칙을 blocking constraint로 적용 (프로덕션 수준 애플리케이션에 권장)
B) 아니오 - SECURITY 규칙 건너뛰기 (PoC, 프로토타입, 실험적 프로젝트에 적합)
X) Other (please describe after [Answer]: tag below)

[Answer]: A
