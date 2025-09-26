# Todo App Structure Design

## @STRUCT:ARCHITECTURE-001 시스템 아키텍처

### 아키텍처 전략

Next.js App Router 기반의 풀스택 웹 애플리케이션으로, 단일 리포지토리에서 프론트엔드와 백엔드를 통합 관리

```
Todo App Architecture
├── Presentation Layer    # React 컴포넌트, UI/UX
├── API Layer            # Next.js API Routes
├── Business Logic       # Todo 도메인 로직
└── Data Layer           # SQLite + Prisma ORM
```

**선택 이유**: 개인용 프로젝트로 간단한 배포와 관리가 용이하며, Next.js의 풀스택 기능을 활용하여 개발 복잡도 최소화

## @STRUCT:MODULES-001 모듈별 책임 구분

### 1. UI 모듈 (`src/app/`)

- **책임**: 사용자 인터페이스 제공 및 사용자 상호작용 처리
- **입력**: 사용자 입력 (할일 생성, 수정, 삭제 등)
- **처리**: 상태 관리, 폼 검증, 화면 렌더링
- **출력**: 할일 목록 화면, 상태 업데이트 피드백

| 컴포넌트        | 역할              | 주요 기능                      |
| --------------- | ----------------- | ------------------------------ |
| `page.tsx`      | 메인 페이지       | 할일 목록 표시 및 기본 레이아웃 |
| `TodoList.tsx`  | 할일 목록 컴포넌트 | 할일 항목들의 렌더링           |
| `TodoItem.tsx`  | 개별 할일 컴포넌트 | 개별 할일 표시 및 상태 변경     |
| `TodoForm.tsx`  | 할일 입력 폼      | 새 할일 생성 및 편집           |

### 2. API 모듈 (`src/app/api/`)

- **책임**: HTTP API 엔드포인트 제공 및 비즈니스 로직 실행
- **입력**: HTTP 요청 (GET, POST, PUT, DELETE)
- **처리**: 요청 검증, 비즈니스 로직 호출, 응답 생성
- **출력**: JSON 형태의 API 응답

| 컴포넌트           | 역할         | 주요 기능                |
| ------------------ | ------------ | ------------------------ |
| `todos/route.ts`   | 할일 API     | CRUD 작업 API 엔드포인트 |
| `health/route.ts`  | 헬스체크 API | 서비스 상태 확인         |

### 3. 비즈니스 로직 모듈 (`src/lib/`)

- **책임**: 할일 관리의 핵심 비즈니스 규칙 및 도메인 로직
- **입력**: API 계층으로부터의 요청
- **처리**: 할일 생성/수정/삭제 규칙, 우선순위 처리
- **출력**: 처리 결과 및 데이터

| 컴포넌트        | 역할           | 주요 기능                  |
| --------------- | -------------- | -------------------------- |
| `todoService.ts` | 할일 서비스    | 할일 CRUD 비즈니스 로직    |
| `validation.ts` | 입력 검증      | 할일 데이터 검증 규칙      |
| `types.ts`      | 타입 정의      | TypeScript 타입 및 인터페이스 |

## @STRUCT:INTEGRATION-001 외부 시스템 통합

### SQLite 데이터베이스 연동

- **인증 방식**: 파일 기반 (인증 불필요)
- **데이터 교환**: Prisma ORM을 통한 타입 안전한 쿼리
- **장애 시 대체**: 로컬 파일 기반으로 복구 용이
- **위험도**: 낮음 (로컬 파일 시스템 의존)

## @STRUCT:TRACEABILITY-001 추적성 전략

### 16-Core TAG 체계 적용

- **Primary Chain**: `@REQ → @DESIGN → @TASK → @TEST`
- **Implementation**: `@FEATURE → @API → @UI → @DATA`
- **Quality**: `@PERF → @SEC → @DOCS → @TAG`

### TAG 인덱스 관리

- **자동 생성**: `/moai:3-sync` 실행 시 `.moai/indexes/tags.db` 갱신
- **추적 범위**: [추적할 범위 정의]
- **유지 주기**: 매 동기화 사이클

## 현재 프로젝트 현황

### 계획된 프로젝트 구조

```
todo-app/
├── src/
│   ├── app/              # Next.js App Router
│   │   ├── api/todos/    # API 엔드포인트
│   │   └── page.tsx      # 메인 페이지
│   ├── components/       # React 컴포넌트
│   │   ├── TodoList.tsx
│   │   ├── TodoItem.tsx
│   │   └── TodoForm.tsx
│   └── lib/              # 비즈니스 로직
│       ├── todoService.ts
│       ├── validation.ts
│       └── types.ts
├── prisma/               # 데이터베이스 스키마
├── __tests__/            # 테스트 파일
└── package.json
```

### @TODO:SETUP-001 초기 설정 계획

1. **Next.js 프로젝트 초기화** (@TASK:SETUP-NEXTJS-001)
   - Next.js 14+ App Router 설정

2. **데이터베이스 설정** (@TASK:SETUP-DB-001)
   - Prisma + SQLite 설정

3. **테스트 환경 구성** (@TASK:SETUP-TEST-001)
   - Jest + Testing Library 설정

## @TODO:MIGRATION-001 개발 계획

1. **프로젝트 스캐폴딩** - Next.js 프로젝트 생성 및 기본 설정
2. **데이터 모델링** - Prisma 스키마 정의 및 마이그레이션
3. **기본 CRUD 구현** - 할일 생성/조회/수정/삭제 기능

---

_이 구조는 `/moai:2-build` 실행 시 TDD 구현의 가이드라인이 됩니다._