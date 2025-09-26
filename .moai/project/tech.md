# Todo App Technology Stack

## @TECH:STACK-001 언어 & 런타임

### TypeScript (주 언어)

- **선택 이유**: 타입 안전성을 통한 개발 오류 사전 방지 및 개발 경험 향상
- **지원 버전**: TypeScript 5.0+, Node.js 18+
- **배포 타겟**: 웹 브라우저 (모던 브라우저 지원)
- **설치 요구사항**: Node.js 18+, npm 또는 yarn

### 멀티 플랫폼 지원 현황

| 플랫폼      | 지원 상태 | 검증 도구          | 주요 제약              |
| ----------- | --------- | ------------------ | ---------------------- |
| **Windows** | 완전 지원 | 로컬 개발 환경      | 없음                   |
| **macOS**   | 완전 지원 | 로컬 개발 환경      | 없음                   |
| **Linux**   | 완전 지원 | 로컬/서버 환경      | 없음                   |

## @TECH:FRAMEWORK-001 핵심 프레임워크 & 라이브러리

### 1. 웹 프레임워크

```json
{
  "dependencies": {
    "next": "^14.0.0",           // React 풀스택 프레임워크
    "react": "^18.0.0",         // UI 라이브러리
    "react-dom": "^18.0.0",     // React DOM 렌더링
    "@prisma/client": "^5.0.0", // ORM 클라이언트
    "prisma": "^5.0.0"          // 데이터베이스 툴킷
  }
}
```

### 2. 개발 도구체인

```json
{
  "devDependencies": {
    "@types/node": "^20.0.0",      // Node.js 타입 정의
    "@types/react": "^18.0.0",    // React 타입 정의
    "eslint": "^8.0.0",           // 코드 품질 도구
    "prettier": "^3.0.0",         // 코드 포매터
    "jest": "^29.0.0",            // 테스트 프레임워크
    "@testing-library/react": "^13.0.0", // React 테스트 도구
    "typescript": "^5.0.0"        // TypeScript 컴파일러
  }
}
```

### 3. 빌드 시스템

- **패키지 빌드**: Next.js 빌드 시스템 (Turbopack)
- **버전 관리**: npm semantic versioning
- **배포 자동화**: Vercel/Netlify 또는 로컬 빌드

## @TECH:QUALITY-001 품질 게이트 & 정책

### 테스트 커버리지 목표

- **현재 상태**: 미구현 (신규 프로젝트)
- **목표**: 85% 이상 (config.json 설정)
- **측정 도구**: Jest built-in coverage
- **실패 시 대응**: 커버리지 부족 시 추가 테스트 작성 필수

### 정적 분석 도구

| 도구         | 역할            | 설정 파일        | 실패 시 조치           |
| ------------ | --------------- | ---------------- | ---------------------- |
| **ESLint**   | 코드 품질 검사   | .eslintrc.json   | 오류 수정 후 커밋       |
| **Prettier** | 코드 포매팅      | .prettierrc      | 자동 포맷팅 적용        |
| **TypeScript** | 타입 검사      | tsconfig.json    | 타입 오류 수정 필수     |

### 자동화 스크립트

```bash
# 품질 검사 파이프라인
npm run lint        # ESLint 검사
npm run type-check  # TypeScript 타입 검사
npm run test        # Jest 테스트 실행
npm run build       # Next.js 빌드 검증
```

## @TECH:SECURITY-001 보안 정책 & 운영

### 비밀 관리

- **정책**: 환경 변수(.env.local) 사용, .gitignore 포함
- **검증 도구**: ESLint 플러그인으로 하드코딩된 시크릿 감지
- **통합**: 개발/배포 환경별 환경 변수 분리

### 접근 제어

```json
// next.config.js 보안 헤더 설정
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        { "key": "X-Content-Type-Options", "value": "nosniff" },
        { "key": "X-Frame-Options", "value": "DENY" },
        { "key": "X-XSS-Protection", "value": "1; mode=block" }
      ]
    }
  ]
}
```

### 로깅 정책

- **구조화 로깅**: JSON 형태의 구조화된 로그
- **로그 수준**: development: debug, production: info
- **민감정보 마스킹**: 사용자 입력 데이터 로깅 시 마스킹
- **감사 로그**: API 요청/응답 기본 로깅

## @TECH:DEPLOY-001 배포 채널 & 전략

### 1. 개발 환경 배포

- **패키지명**: `todo-app-dev`
- **릴리스 절차**: 로컬 개발 서버 (npm run dev)
- **버전 정책**: Git 브랜치 기반 버전 관리
- **rollback 전략**: Git 커밋 기반 롤백

### 2. 개발 설치

```bash
# 개발 환경 설정
npm install
npx prisma generate
npx prisma db push

# 개발 서버 실행
npm run dev

# 전체 검증
npm run lint && npm run type-check && npm run test && npm run build
```

### 3. 배포 채널 계획

| 채널            | 현재 상태 | 목표               | 배포 주기          |
| --------------- | --------- | ------------------ | ------------------ |
| **개발(로컬)**  | 계획됨    | 로컬 개발 환경      | 즉시               |
| **스테이징**    | 미정      | 테스트 배포 환경    | 필요 시            |
| **프로덕션**    | 미정      | 실제 서비스 환경    | 안정화 이후        |

## 현재 프로젝트 현황

### 기술 스택 현황 요약

- **프론트엔드**: Next.js 14 + React 18 + TypeScript (계획됨)
- **백엔드**: Next.js API Routes + Prisma ORM (계획됨)
- **데이터베이스**: SQLite (개발), PostgreSQL (프로덕션 고려)
- **개발 도구**: ESLint, Prettier, Jest, Testing Library (구성 예정)

### @TODO:TECH-SETUP-001 기술 스택 초기 설정

1. **Next.js 프로젝트 생성**: create-next-app으로 TypeScript 프로젝트 초기화
2. **Prisma 설정**: 데이터베이스 스키마 정의 및 클라이언트 생성
3. **개발 도구 구성**: ESLint, Prettier, Jest 설정 파일 생성

### @TASK:TECH-FOUNDATION-001 기술 기반 구축 계획

1. **패키지 의존성 설정**: package.json 의존성 및 스크립트 구성
2. **TypeScript 설정**: tsconfig.json 최적화
3. **데이터베이스 스키마**: Todo 모델 정의 및 마이그레이션

## 환경별 설정

### 개발 환경 (`dev`)

```bash
# 환경 변수 설정
cp .env.example .env.local

# 의존성 설치 및 데이터베이스 설정
npm install
npx prisma generate
npx prisma db push

# 개발 서버 실행
npm run dev
```

### CI/CD 환경 (`ci`) - 향후 구성

```bash
# GitHub Actions 워크플로우 (계획)
npm ci
npm run lint
npm run type-check
npm run test
npm run build
```

### 프로덕션 환경 (`production`) - 향후 구성

```bash
# 프로덕션 빌드
npm run build
npm start

# 데이터베이스 마이그레이션
npx prisma migrate deploy
```

---

_이 기술 스택은 `/moai:2-build` 실행 시 TDD 도구 선택과 품질 게이트 적용의 기준이 됩니다._