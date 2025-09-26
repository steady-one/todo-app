# SPEC-002 TDD 구현 계획: 할일 상태 관리

> **SPEC-001 기반 확장** - 기본 CRUD 위에 상태 관리 첸채를 체계적으로 추가

## @TASK:STATUS-TDD-001 전체 TDD 사이클 개요

### 우선순위별 마일스톤

#### 1차 목표: 상태 로직 기초 구축
- 상태 열거형 및 전환 규칙 정의
- 비즈니스 로직 검증 체계 구축

#### 2차 목표: 데이터 계층 확장
- Prisma 스키마 마이그레이션
- 기존 데이터 상태 초기화

#### 3차 목표: API 계층 확장
- 상태 전환 엔드포인트 구현
- 필터링 및 통계 기능 추가

#### 최종 목표: UI 계층 강화
- 상태 시각화 컴포넌트
- 직관적인 상태 전환 인터페이스

## RED Phase: 실패 테스트 작성

### Step 1: 상태 전환 비즈니스 로직 테스트 (@TEST:STATUS-LOGIC-001)

```typescript
// __tests__/lib/statusService.test.ts
describe('Status Transition Logic', () => {
  describe('validateStatusTransition', () => {
    it('should fail for invalid transition: COMPLETED to IN_PROGRESS', () => {
      // GIVEN: COMPLETED 상태의 todo
      const currentStatus = TodoStatus.COMPLETED;
      const targetStatus = TodoStatus.IN_PROGRESS;
      
      // WHEN: IN_PROGRESS로 전환 시도
      const result = validateStatusTransition(currentStatus, targetStatus);
      
      // THEN: 전환 실패 (비즈니스 규칙 위반)
      expect(result).toBe(false);
    });
    
    it('should fail for same status transition', () => {
      // 동일 상태로 전환 시도 시 거부
    });
    
    it('should fail when todo does not exist', () => {
      // 존재하지 않는 todo의 상태 전환 시도
    });
  });
  
  describe('updateTodoStatus', () => {
    it('should fail to update non-existent todo status', async () => {
      // GIVEN: 존재하지 않는 todo ID
      const nonExistentId = 'non-existent-id';
      
      // WHEN: 상태 업데이트 시도
      // THEN: 에러 발생 (실패 예상)
      await expect(
        updateTodoStatus(nonExistentId, TodoStatus.IN_PROGRESS)
      ).rejects.toThrow('Todo not found');
    });
  });
});
```

### Step 2: 상태 관리 API 엔드포인트 테스트 (@TEST:STATUS-API-001)

```typescript
// __tests__/api/todos/[id]/status.test.ts
describe('/api/todos/[id]/status endpoints', () => {
  describe('PATCH /api/todos/[id]/status', () => {
    it('should fail initially - no implementation', async () => {
      // GIVEN: 아직 구현되지 않은 상태 업데이트 API
      const todoId = 'existing-todo-id';
      const statusUpdate = { status: 'IN_PROGRESS' };
      
      // WHEN: PATCH 요청
      const response = await fetch(`/api/todos/${todoId}/status`, {
        method: 'PATCH',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(statusUpdate)
      });
      
      // THEN: 404 또는 구현 에러 (실패 예상)
      expect(response.status).not.toBe(200);
    });
    
    it('should fail with invalid status value', async () => {
      // 잘못된 상태값으로 PATCH 요청
    });
    
    it('should fail with invalid transition', async () => {
      // 비즈니스 규칙에 위반되는 상태 전환 시도
    });
  });
});

// __tests__/api/todos.test.ts (기존 파일 확장)
describe('GET /api/todos with status filter', () => {
  it('should fail initially - no status filter implementation', async () => {
    // GIVEN: status 필터 기능이 아직 구현되지 않음
    // WHEN: status=PENDING 파라미터로 GET 요청
    const response = await fetch('/api/todos?status=PENDING');
    
    // THEN: 필터링되지 않은 결과 또는 에러 (실패 예상)
    const data = await response.json();
    expect(data.todos).toBeUndefined(); // 아직 구현 안됨
  });
});
```

### Step 3: 상태 UI 컴포넌트 테스트 (@TEST:STATUS-UI-001)

```typescript
// __tests__/components/StatusBadge.test.tsx
describe('StatusBadge Component', () => {
  it('should fail to render - component not implemented', () => {
    // GIVEN: 아직 구현되지 않은 StatusBadge 컴포넌트
    // WHEN: PENDING 상태로 렌더링 시도
    // THEN: 에러 발생 (컴포넌트 없음)
    expect(() => {
      render(<StatusBadge status={TodoStatus.PENDING} />);
    }).toThrow();
  });
});

// __tests__/components/StatusActions.test.tsx
describe('StatusActions Component', () => {
  it('should fail to show valid transitions - logic not implemented', () => {
    // GIVEN: 상태 전환 로직이 구현되지 않음
    const mockOnChange = jest.fn();
    
    // WHEN: PENDING 상태로 렌더링
    render(
      <StatusActions 
        currentStatus={TodoStatus.PENDING} 
        onStatusChange={mockOnChange} 
      />
    );
    
    // THEN: 올바른 전환 버튼이 표시되지 않음 (실패 예상)
    expect(screen.queryByText('시작하기')).toBeNull();
  });
});
```

## GREEN Phase: 최소 구현

### Step 1: 상태 로직 기반 구조 구현 (@TASK:IMPLEMENT-STATUS-LOGIC-001)

```typescript
// src/lib/types.ts (기존 파일 확장)
export enum TodoStatus {
  PENDING = 'PENDING',
  IN_PROGRESS = 'IN_PROGRESS', 
  COMPLETED = 'COMPLETED'
}

export interface TodoWithStatus extends Todo {
  status: TodoStatus;
  statusUpdatedAt: Date;
  completedAt?: Date;
}

// src/lib/statusService.ts (새 파일)
export const ALLOWED_TRANSITIONS: Record<TodoStatus, TodoStatus[]> = {
  PENDING: [TodoStatus.IN_PROGRESS, TodoStatus.COMPLETED],
  IN_PROGRESS: [TodoStatus.COMPLETED, TodoStatus.PENDING], 
  COMPLETED: [TodoStatus.PENDING]
};

export function validateStatusTransition(from: TodoStatus, to: TodoStatus): boolean {
  if (from === to) return false; // 동일 상태 전환 방지
  return ALLOWED_TRANSITIONS[from].includes(to);
}

export async function updateTodoStatus(id: string, status: TodoStatus): Promise<TodoWithStatus> {
  const existing = await prisma.todo.findUnique({ where: { id } });
  if (!existing) {
    throw new Error('Todo not found');
  }
  
  if (!validateStatusTransition(existing.status as TodoStatus, status)) {
    throw new Error('Invalid status transition');
  }
  
  const updates: any = {
    status,
    statusUpdatedAt: new Date()
  };
  
  // COMPLETED로 전환 시 completedAt 설정
  if (status === TodoStatus.COMPLETED) {
    updates.completedAt = new Date();
  } else if (existing.status === TodoStatus.COMPLETED) {
    // COMPLETED에서 다른 상태로 전환 시 completedAt 제거
    updates.completedAt = null;
  }
  
  return prisma.todo.update({
    where: { id },
    data: updates
  });
}
```

### Step 2: 데이터베이스 스키마 확장 (@TASK:IMPLEMENT-STATUS-SCHEMA-001)

```prisma
// prisma/schema.prisma (기존 파일 수정)
model Todo {
  id               String     @id @default(uuid())
  title            String
  description      String?
  status           TodoStatus @default(PENDING)
  statusUpdatedAt  DateTime   @default(now())
  completedAt      DateTime?
  createdAt        DateTime   @default(now())
  updatedAt        DateTime   @updatedAt
}

enum TodoStatus {
  PENDING
  IN_PROGRESS
  COMPLETED
}
```

```bash
# 마이그레이션 스크립트 개요
npx prisma migrate dev --name add_todo_status
# 기존 데이터 PENDING으로 초기화 자동 처리
```

### Step 3: API 엔드포인트 최소 구현 (@TASK:IMPLEMENT-STATUS-API-001)

```typescript
// src/app/api/todos/[id]/status/route.ts (새 파일)
import { updateTodoStatus } from '@/lib/statusService';

export async function PATCH(request: Request, { params }: { params: { id: string } }) {
  try {
    const { status } = await request.json();
    const updatedTodo = await updateTodoStatus(params.id, status);
    return NextResponse.json(updatedTodo);
  } catch (error) {
    if (error.message === 'Todo not found') {
      return NextResponse.json({ error: 'Todo not found' }, { status: 404 });
    }
    if (error.message === 'Invalid status transition') {
      return NextResponse.json({ error: 'Invalid status transition' }, { status: 400 });
    }
    return NextResponse.json({ error: 'Internal server error' }, { status: 500 });
  }
}

// src/app/api/todos/route.ts (기존 파일 수정)
export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);
  const statusFilter = searchParams.get('status');
  
  const whereClause = statusFilter ? { status: statusFilter } : {};
  const todos = await prisma.todo.findMany({ 
    where: whereClause,
    orderBy: { createdAt: 'desc' } 
  });
  
  return NextResponse.json({ todos, total: todos.length });
}
```

### Step 4: UI 컴포넌트 최소 구현 (@TASK:IMPLEMENT-STATUS-UI-001)

```typescript
// src/components/StatusBadge.tsx (새 파일)
import { TodoStatus } from '@/lib/types';

const STATUS_CONFIG = {
  PENDING: { label: '미완료', color: 'gray', icon: '⏳' },
  IN_PROGRESS: { label: '진행중', color: 'blue', icon: '▶️' },
  COMPLETED: { label: '완료', color: 'green', icon: '✓' }
};

export function StatusBadge({ status }: { status: TodoStatus }) {
  const config = STATUS_CONFIG[status];
  return (
    <span className={`badge badge-${config.color}`}>
      {config.icon} {config.label}
    </span>
  );
}

// src/components/StatusActions.tsx (새 파일)
import { ALLOWED_TRANSITIONS } from '@/lib/statusService';

const ACTION_LABELS = {
  'PENDING->IN_PROGRESS': '시작하기',
  'PENDING->COMPLETED': '완료 처리',
  'IN_PROGRESS->COMPLETED': '완료',
  'IN_PROGRESS->PENDING': '대기로 복귀',
  'COMPLETED->PENDING': '다시 열기'
};

export function StatusActions({ 
  currentStatus, 
  onStatusChange 
}: { 
  currentStatus: TodoStatus;
  onStatusChange: (status: TodoStatus) => void;
}) {
  const availableTransitions = ALLOWED_TRANSITIONS[currentStatus];
  
  return (
    <div className="status-actions">
      {availableTransitions.map(nextStatus => {
        const actionKey = `${currentStatus}->${nextStatus}`;
        const label = ACTION_LABELS[actionKey] || `${nextStatus}로 전환`;
        
        return (
          <button
            key={nextStatus}
            onClick={() => onStatusChange(nextStatus)}
            className="btn btn-outline btn-sm"
          >
            {label}
          </button>
        );
      })}
    </div>
  );
}
```

## REFACTOR Phase: 품질 개선

### Step 1: 상태 관리 로직 고도화 (@TASK:REFACTOR-STATUS-LOGIC-001)

1. **상태 전환 유틸리티 개선**
   ```typescript
   // src/lib/statusUtils.ts
   export class StatusTransitionError extends Error {
     constructor(
       public fromStatus: TodoStatus, 
       public toStatus: TodoStatus,
       message?: string
     ) {
       super(message || `Invalid transition from ${fromStatus} to ${toStatus}`);
       this.name = 'StatusTransitionError';
     }
   }
   
   export function getTransitionHistory(todo: TodoWithStatus): StatusTransition[] {
     // 상태 변경 이력 추적 로직
   }
   
   export function calculateCompletionMetrics(todos: TodoWithStatus[]): CompletionMetrics {
     // 완료율 및 생산성 넩트릭스 계산
   }
   ```

2. **상태 검증 로직 강화**
   ```typescript
   // src/lib/statusValidation.ts
   export interface StatusRule {
     condition: (todo: TodoWithStatus) => boolean;
     allowedTransitions: TodoStatus[];
     message?: string;
   }
   
   export const STATUS_RULES: StatusRule[] = [
     {
       condition: (todo) => todo.status === TodoStatus.COMPLETED,
       allowedTransitions: [TodoStatus.PENDING], // 완료된 작업은 다시 열기만 가능
       message: '완료된 작업은 대기 상태로만 돌아갈 수 있습니다.'
     }
   ];
   ```

3. **성능 최적화**
   ```typescript
   // src/lib/statusCache.ts
   export class StatusStatisticsCache {
     private cache = new Map<string, TodoStatistics>();
     private readonly TTL = 5 * 60 * 1000; // 5분 TTL
     
     async getStatistics(filters?: StatusFilters): Promise<TodoStatistics> {
       // 캐시된 통계 데이터 반환 또는 실시간 계산
     }
   }
   ```

### Step 2: UI 컴포넌트 사용성 개선 (@TASK:REFACTOR-STATUS-UX-001)

1. **상태 전환 애니메이션**
   ```typescript
   // src/components/AnimatedStatusBadge.tsx
   export function AnimatedStatusBadge({ status, previousStatus }: Props) {
     const [isTransitioning, setIsTransitioning] = useState(false);
     
     useEffect(() => {
       if (previousStatus && previousStatus !== status) {
         setIsTransitioning(true);
         setTimeout(() => setIsTransitioning(false), 300);
       }
     }, [status, previousStatus]);
     
     return (
       <motion.div
         animate={{ scale: isTransitioning ? 1.1 : 1 }}
         transition={{ duration: 0.3 }}
       >
         <StatusBadge status={status} />
       </motion.div>
     );
   }
   ```

2. **대화형 상태 전환**
   ```typescript
   // src/components/StatusTransitionDialog.tsx
   export function StatusTransitionDialog({ 
     todo, 
     targetStatus, 
     onConfirm, 
     onCancel 
   }: Props) {
     const transitionInfo = getTransitionInfo(todo.status, targetStatus);
     
     return (
       <Dialog>
         <DialogTitle>
           {transitionInfo.confirmationMessage}
         </DialogTitle>
         <DialogContent>
           <StatusTransitionPreview from={todo.status} to={targetStatus} />
           {transitionInfo.warning && (
             <Alert severity="warning">{transitionInfo.warning}</Alert>
           )}
         </DialogContent>
         <DialogActions>
           <Button onClick={onCancel}>I취소</Button>
           <Button onClick={onConfirm} variant="contained">
             {transitionInfo.actionLabel}
           </Button>
         </DialogActions>
       </Dialog>
     );
   }
   ```

3. **진행 대시보드**
   ```typescript
   // src/components/ProgressDashboard.tsx
   export function ProgressDashboard({ todos }: { todos: TodoWithStatus[] }) {
     const statistics = useMemo(() => calculateStatistics(todos), [todos]);
     
     return (
       <div className="progress-dashboard">
         <CompletionRateChart rate={statistics.completionRate} />
         <StatusDistributionPie distribution={statistics.byStatus} />
         <ProductivityTrends trends={statistics.weeklyTrends} />
         <RecentAchievements completed={statistics.recentCompleted} />
       </div>
     );
   }
   ```

### Step 3: API 성능 및 동시성 강화 (@TASK:REFACTOR-STATUS-PERF-001)

1. **대량 데이터 처리 최적화**
   ```typescript
   // src/lib/statusBatch.ts
   export async function batchUpdateStatus(
     updates: { id: string; status: TodoStatus }[]
   ): Promise<BatchUpdateResult> {
     // 바이브 업데이트 처리로 성능 최적화
     return prisma.$transaction(
       updates.map(update => 
         prisma.todo.update({
           where: { id: update.id },
           data: { 
             status: update.status,
             statusUpdatedAt: new Date()
           }
         })
       )
     );
   }
   ```

2. **실시간 업데이트 (Server-Sent Events)**
   ```typescript
   // src/app/api/todos/events/route.ts
   export async function GET() {
     const encoder = new TextEncoder();
     
     const stream = new ReadableStream({
       start(controller) {
         // 실시간 상태 업데이트 스트리밍
         const interval = setInterval(() => {
           const data = `data: ${JSON.stringify({ type: 'status_updated' })}\n\n`;
           controller.enqueue(encoder.encode(data));
         }, 1000);
         
         return () => clearInterval(interval);
       }
     });
     
     return new Response(stream, {
       headers: {
         'Content-Type': 'text/event-stream',
         'Cache-Control': 'no-cache',
         'Connection': 'keep-alive'
       }
     });
   }
   ```

## 기술적 접근 방법

### 상태 머신 설계 원칙

1. **명시적 상태 관리**
   ```typescript
   // 상태는 열거형으로 명시적 정의
   enum TodoStatus { PENDING, IN_PROGRESS, COMPLETED }
   
   // 전환 규칙을 명시적 매트릭으로 정의
   const TRANSITIONS = { PENDING: [IN_PROGRESS, COMPLETED], ... };
   ```

2. **비즈니스 규칙 중심 설계**
   - 도메인 로직이 데이터베이스나 UI에 종속되지 않음
   - 상태 전환 규칙이 중앙 집중화
   - 테스트 가능한 순수 함수로 구현

3. **이벤트 소싱**
   ```typescript
   // 상태 변경 시 이벤트 발생
   export interface StatusChangedEvent {
     todoId: string;
     fromStatus: TodoStatus;
     toStatus: TodoStatus;
     timestamp: Date;
     userId?: string;
   }
   
   // 이벤트 핸들러로 부수 효과 처리
   export async function handleStatusChanged(event: StatusChangedEvent) {
     await updateStatistics(event);
     await notifySubscribers(event);
   }
   ```

### 성능 고려사항

1. **인덱싱 전략**
   - `status` 필드에 데이터베이스 인덱스 추가
   - `statusUpdatedAt`에도 인덱스 고려 (시간별 조회 시)

2. **쿼리 최적화**
   - 상태별 필터링 시 WHERE 절 최적화
   - COUNT 조회를 별도로 처리하여 대량 데이터 성능 향상

3. **캐시 전략**
   - 통계 데이터 캐싱 (5분 TTL)
   - 브라우저 레벨 상태 캐시 (stale-while-revalidate)

## 리스크 및 대응 방안

### 비즈니스 로직 리스크

1. **상태 전환 규칙 변경**
   - **위험도**: 중간
   - **대응**: 버전링된 API로 점진적 마이그레이션
   - **모니터링**: 전환 시도 실패율 추적

2. **동시성 충돌**
   - **위험도**: 높음
   - **대응**: Optimistic Locking (version 필드 추가)
   - **모니터링**: 충돌 발생 빈도 대시보드

3. **데이터 무결성**
   - **위험도**: 중간
   - **대응**: 데이터베이스 제약 조건 및 트랜잭션
   - **모니터링**: 상태 불일치 모니터링

### 기술적 리스크

1. **대량 데이터 성능**
   - **대응**: 페이지네이션, 인덱싱, 쿼리 최적화
   - **완화**: 배치 업데이트로 대량 작업 처리

2. **상태 변경 알림**
   - **대응**: Server-Sent Events로 실시간 동기화
   - **완화**: WebSocket 대신 경량 SSE 사용

## 완료 조건 (Definition of Done)

### 기능적 요구사항
- [ ] 3단계 상태 전환 모든 규칙 구현
- [ ] 비즈니스 규칙 위반 시 정상적 오류 처리
- [ ] 상태별 필터링 및 통계 기능 동작
- [ ] 실시간 UI 업데이트 및 시각적 피드백

### 기술적 요구사항
- [ ] 테스트 커버리지 85% 이상 (상태 로직 포함)
- [ ] 기존 SPEC-001 API 역호환성 보장
- [ ] 데이터베이스 마이그레이션 무오류 완료
- [ ] 상태 전환 성능 < 100ms

### 품질 요구사항
- [ ] 동시성 충돌 시나리오 테스트 통과
- [ ] 상태 전환 규칙 비즈니스 고감 대응
- [ ] 100개 이상 대량 데이터 필터링 성능 대응
- [ ] 상태 변경 시 데이터 무결성 보장

### 사용자 경험 요구사항
- [ ] 직관적인 상태 전환 인터페이스
- [ ] 상태별 시각적 구분 명확성
- [ ] 진행률 대시보드 사용성 검증
- [ ] 모바일 브라우저 상태 관리 최적화

---

*이 계획은 SPEC-001의 기본 CRUD 기능을 확장하여 3단계 상태 관리 체계를 추가합니다. 비즈니스 로직을 중심으로 하는 상태 머신 설계와 직관적인 UI로 사용자의 생산성과 성취감을 동시에 높이는 것이 목표입니다.*