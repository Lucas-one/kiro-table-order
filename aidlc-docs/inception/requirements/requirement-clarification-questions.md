# Requirements Clarification Questions

원래 질문에서 미답변이거나 추가 설명이 필요한 항목들입니다.

---

## Clarification 1 (원래 Question 1 - 미답변)
백엔드(서버) 기술 스택으로 어떤 것을 사용하시겠습니까?

A) Node.js + Express (JavaScript/TypeScript)
B) Spring Boot (Java/Kotlin)
C) Django / FastAPI (Python)
D) NestJS (TypeScript)
X) Other (please describe after [Answer]: tag below)

[Answer]: B

## Clarification 2 (원래 Question 3 - 데이터베이스 추천)
데이터베이스 추천 드립니다. 이 프로젝트의 특성을 고려한 분석입니다:

**이 프로젝트 특성**: 테이블-주문-메뉴 간 관계가 명확하고, 주문 이력 조회/필터링이 필요하며, 트랜잭션 무결성이 중요합니다.

| DB | 장점 | 단점 | 적합도 |
|---|---|---|---|
| **PostgreSQL** | 관계형 데이터에 강함, JSON 지원, 무료, 확장성 우수 | 초기 설정이 MongoDB보다 복잡 | ⭐⭐⭐⭐⭐ |
| **MySQL** | 널리 사용됨, 학습 자료 풍부, 안정적 | PostgreSQL 대비 고급 기능 부족 | ⭐⭐⭐⭐ |
| **MongoDB** | 스키마 유연, 빠른 프로토타이핑 | 관계형 데이터에 비효율적, 트랜잭션 제한적 | ⭐⭐⭐ |
| **DynamoDB** | AWS 완전관리형, 자동 확장 | 로컬/온프레미스 배포에 부적합 (Q4에서 B 선택) | ⭐⭐ |

**추천**: 로컬/온프레미스 배포 환경(Q4 답변)과 관계형 데이터 구조를 고려하면 **PostgreSQL(A)** 을 가장 추천합니다.

어떤 것을 선택하시겠습니까?

A) PostgreSQL
B) MySQL
C) MongoDB
D) SQLite (경량, 개발/소규모에 적합)
X) Other (please describe after [Answer]: tag below)

[Answer]: A

## Clarification 3 (원래 Question 6 - 이미지 관리 추천)
메뉴 이미지 관리 방식 추천 드립니다:

| 방식 | 장점 | 단점 | 적합도 |
|---|---|---|---|
| **A) 외부 URL 직접 입력** | 구현 가장 간단, 서버 부담 없음 | 이미지 관리 불편, 외부 링크 깨질 수 있음 | ⭐⭐⭐ |
| **B) 서버 로컬 파일 저장** | 온프레미스에 적합, 외부 의존 없음 | 디스크 관리 필요, 백업 별도 구성 | ⭐⭐⭐⭐ |

**추천**: 로컬/온프레미스 환경(Q4 답변)이므로 **B) 서버 로컬 파일 저장**이 적합합니다. 관리자가 이미지를 업로드하면 서버에 저장하고 URL을 자동 생성하는 방식입니다. MVP에서는 가장 실용적입니다.

어떤 것을 선택하시겠습니까?

A) 외부 이미지 URL 직접 입력 (별도 이미지 호스팅 없음)
B) 서버 로컬 파일 시스템에 저장 (추천)
X) Other (please describe after [Answer]: tag below)

[Answer]: B
