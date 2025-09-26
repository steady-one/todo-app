# SPEC-001 TDD 구현 계획: 기본 할일 CRUD

> **Red → Green → Refactor** 패턴을 엄격히 따르는 테스트 주도 개발

## @TASK:TDD-001 전체 TDD 사이클 개요

### 우선순위별 마일스톤

#### 1차 목표: 데이터 계층 TDD
- Prisma 스키마 및 기본 CRUD 작업
- 데이터베이스 연결 및 기본 쿼리 검증

#### 2차 목표: API 계층 TDD
- RESTful API 엔드포인트 구현
- 요청/응답 검증 및 오류 처리

#### 3차 목표: UI 계층 TDD
- React 컴포넌트 단위 테스트
- 사용자 상호작용 시나리오 검증

#### 최종 목표: 통합 및 E2E TDD
- 전체 플로우 통합 테스트
- 성능 및 사용성 검증

## RED Phase: 실패 테스트 작성

### Step 1: 데이터 모델 테스트 (@TEST:DATA-MODEL-001)

```typescript
// __tests__/lib/todoService.test.ts
describe('Todo Data Model', () => {
  it('should fail to create todo without title', async () => {
    // GIVEN: 제목이 없는 todo 데이터
    const invalidTodo = { description: 'test' };
    
    // WHEN: todo 생성 시도
    // THEN: 에러 발생 예상 (실패해야 함)
    await expect(createTodo(invalidTodo)).rejects.toThrow();
  });
  
  it('should fail to create todo with empty title', async () => {
    // 빈 제목으로 생성 시도
  });
  
  it('should fail to create todo with title longer than 200 characters', async () => {
    // 제목 길이 초과 시도
  });
});
```

### Step 2: API 엔드포인트 테스트 (@TEST:API-ENDPOINTS-001)

```typescript
// __tests__/api/todos.test.ts
describe('/api/todos endpoints', () => {
  describe('GET /api/todos', () => {
    it('should fail initially - no implementation', async () => {
      // GIVEN: 아직 구현되지 않은 API
      // WHEN: GET 요청
      const response = await fetch('/api/todos');
      // THEN: 404 또는 구현 에러 (실패 예상)
    });
  });
  
  describe('POST /api/todos', () => {
    it('should fail to create todo with invalid data', async () => {
      // 잘못된 데이터로 POST 요청
    });
  });
  
  describe('PUT /api/todos/[id]', () => {
    it('should fail to update non-existent todo', async () => {
      // 존재하지 않는 todo 수정 시도
    });
  });
  
  describe('DELETE /api/todos/[id]', () => {
    it('should fail to delete non-existent todo', async () => {
      // 존재하지 않는 todo 삭제 시도
    });
  });
});
```

### Step 3: UI 컴포넌트 테스트 (@TEST:UI-COMPONENTS-001)

```typescript
// __tests__/components/TodoForm.test.tsx
describe('TodoForm Component', () => {
  it('should fail to submit empty form', () => {
    // GIVEN: 빈 폼
    render(<TodoForm onSubmit={mockSubmit} />);
    
    // WHEN: 제출 버튼 클릭
    fireEvent.click(screen.getByRole('button', { name: /submit/i }));
    
    // THEN: 제출 실패 및 검증 메시지 (현재는 실패할 것)
    expect(mockSubmit).not.toHaveBeenCalled();
  });
  
  it('should fail validation with title longer than 200 chars', () => {
    // 제목 길이 초과 검증
  });
});
```

## GREEN Phase: 최소 구현

### Step 1: 기본 데이터 구조 구현 (@TASK:IMPLEMENT-DATA-001)

```typescript
// prisma/schema.prisma
model Todo {
  id          String   @id @default(uuid())
  title       String
  description String?
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}
```

```typescript
// src/lib/todoService.ts
export async function createTodo(data: CreateTodoRequest): Promise<Todo> {
  // 최소한의 검증만 수행
  if (!data.title || data.title.length === 0) {
    throw new Error('Title is required');
  }
  if (data.title.length > 200) {
    throw new Error('Title too long');
  }
  
  return prisma.todo.create({ data });
}
```

### Step 2: API 엔드포인트 최소 구현 (@TASK:IMPLEMENT-API-001)

```typescript
// src/app/api/todos/route.ts
export async function GET() {
  const todos = await prisma.todo.findMany();
  return NextResponse.json({ todos, total: todos.length });
}

export async function POST(request: Request) {
  const data = await request.json();
  const todo = await createTodo(data);
  return NextResponse.json(todo);
}
```

### Step 3: UI 컴포넌트 최소 구현 (@TASK:IMPLEMENT-UI-001)

```typescript
// src/components/TodoForm.tsx
export function TodoForm({ onSubmit }: { onSubmit: (data: any) => void }) {
  const [title, setTitle] = useState('');
  
  const handleSubmit = (e: FormEvent) => {
    e.preventDefault();
    if (!title) return; // 최소 검증
    onSubmit({ title });
    setTitle(''); // 폼 리셋
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input 
        value={title} 
        onChange={(e) => setTitle(e.target.value)}
        placeholder="할일을 입력하세요"
      />
      <button type="submit">추가</button>
    </form>
  );
}
```

## REFACTOR Phase: 품질 개선

### Step 1: 코드 구조 개선 (@TASK:REFACTOR-STRUCTURE-001)

1. **타입 안전성 강화**
   ```typescript
   // src/lib/types.ts
   export interface Todo {
     id: string;
     title: string;
     description?: string;
     createdAt: Date;
     updatedAt: Date;
   }
   
   export interface CreateTodoRequest {
     title: string;
     description?: string;
   }
   ```

2. **검증 로직 분리**
   ```typescript
   // src/lib/validation.ts
   export function validateTodoTitle(title: string): string[] {
     const errors = [];
     if (!title.trim()) errors.push('제목은 필수입니다');
     if (title.length > 200) errors.push('제목은 200자를 초과할 수 없습니다');
     return errors;
   }
   ```

3. **에러 처리 개선**
   ```typescript
   // src/lib/errors.ts
   export class ValidationError extends Error {
     constructor(public field: string, message: string) {
       super(message);
       this.name = 'ValidationError';
     }
   }
   ```

### Step 2: 성능 최적화 (@TASK:REFACTOR-PERFORMANCE-001)

1. **React 컴포넌트 최적화**
   - `useMemo`, `useCallback` 적용
   - 불필요한 리렌더링 방지

2. **API 응답 최적화**
   - 페이지네이션 준비 (현재는 전체 조회)
   - 응답 캐싱 헤더 추가

### Step 3: 테스트 커버리지 향상 (@TASK:REFACTOR-TESTING-001)

1. **Edge Case 테스트 추가**
   - 네트워크 오류 시나리오
   - 동시성 문제 시나리오
   - 브라우저 호환성 테스트

2. **통합 테스트 강화**
   - 데이터베이스 롤백 메커니즘
   - API 계층 통합 테스트

## 기술적 접근 방법

### 아키텍처 설계 방향

1. **계층 분리 원칙**
   ```
   UI Layer (React) 
   ↓ (HTTP 요청)
   API Layer (Next.js API Routes)
   ↓ (함수 호출)
   Business Logic (todoService)
   ↓ (Prisma 쿼리)
   Data Layer (SQLite)
   ```

2. **의존성 역전 적용**
   - 비즈니스 로직은 데이터베이스 구현에 의존하지 않음
   - 인터페이스를 통한 느슨한 결합

3. **단일 책임 원칙**
   - 각 컴포넌트/함수는 하나의 책임만 가짐
   - 검증, 변환, 저장 로직 분리

### 품질 보증 전략

1. **자동화된 품질 게이트**
   ```bash
   # pre-commit 훅
   npm run lint          # ESLint 검사
   npm run type-check    # TypeScript 검사
   npm run test          # Jest 테스트
   npm run build         # 빌드 검증
   ```

2. **커버리지 모니터링**
   - 목표: 85% 이상 유지
   - Critical Path 100% 커버리지
   - 브랜치별 커버리지 리포트

3. **성능 모니터링**
   - API 응답시간 < 200ms
   - 렌더링 시간 < 100ms
   - 번들 크기 최적화

## 리스크 및 대응 방안

### 기술적 리스크

1. **데이터베이스 연결 실패**
   - **위험도**: 중간
   - **대응**: Connection Pool 설정, 재시도 로직
   - **모니터링**: 연결 상태 헬스체크

2. **타입 불일치 오류**
   - **위험도**: 낮음
   - **대응**: strict 모드 사용, 컴파일 타임 검증
   - **모니터링**: CI/CD 파이프라인 통합

3. **메모리 누수**
   - **위험도**: 낮음
   - **대응**: useEffect 클린업, 이벤트 리스너 정리
   - **모니터링**: 메모리 사용량 추적

### 일정 관리 리스크

1. **테스트 작성 시간 부족**
   - **대응**: TDD 사이클을 엄격히 준수하여 테스트 우선 작성
   - **완화**: 페어 프로그래밍으로 품질과 속도 모두 확보

2. **리팩터링 범위 확대**
   - **대응**: "Rule of Three" 적용 - 3번째 중복에서만 리팩터링
   - **완화**: 마이크로 리팩터링으로 범위 제한

## 완료 조건 (Definition of Done)

### 기능적 요구사항
- [ ] 할일 생성, 조회, 수정, 삭제 모든 기능 동작
- [ ] 입력 검증 및 오류 메시지 표시
- [ ] 실시간 UI 업데이트

### 기술적 요구사항
- [ ] 테스트 커버리지 85% 이상
- [ ] ESLint, Prettier 규칙 준수
- [ ] TypeScript strict 모드 오류 0개
- [ ] 빌드 및 배포 성공

### 품질 요구사항
- [ ] API 응답시간 200ms 미만
- [ ] UI 렌더링 100ms 미만
- [ ] 접근성 기본 요구사항 준수
- [ ] 브라우저 호환성 (Chrome, Firefox, Safari)

### 문서화 요구사항
- [ ] API 문서 업데이트
- [ ] 컴포넌트 사용법 문서
- [ ] 트러블슈팅 가이드
- [ ] 16-Core TAG 추적성 체인 완성

---

*이 계획은 TRUST 5원칙을 준수하며, Test First 접근법을 통해 품질과 유지보수성을 보장합니다. 각 단계별 체크포인트를 설정하여 진행 상황을 추적하고, 문제 발생 시 즉시 대응할 수 있도록 구성되었습니다.*