# SPEC-002: 할일 상태 관리

## @REQ:TODO-STATUS-001 요구사항 정의

### Engineering Requirements
- **기술 스택**: SPEC-001 기반 + 상태 관리 로직 에스넥
- **아키텍처**: 기존 4계층 구조 확장 (Business Logic 계층 강화)
- **상태 관리**: 3단계 상태 머신 (PENDING → IN_PROGRESS → COMPLETED)
- **데이터 무결성**: 상태 전환 시 비즈니스 규칙 적용

### Acceptance Criteria
1. 사용자는 할일의 상태를 단계별로 전환할 수 있다
2. 사용자는 상태에 따라 할일을 필터링할 수 있다
3. 상태 변경 시 창조 시간과 수정 시간이 자동 업데이트된다
4. 각 상태에 따라 시각적 구분이 명확하다 (색상, 아이콘)
5. 상태 전환에는 비즈니스 규칙이 적용된다

### Rationale
- **직관적 진행 추적**: 3단계 상태로 할일의 진행 상황을 명확하게 파악
- **생산성 향상**: 상태 필터링으로 중요한 작업에 집중 가능
- **성취감 증대**: 완료 단계 전환 시 시각적 피드백으로 성취감 증대
- **단계별 규칙**: 비즈니스 로직으로 상태 전환 제어

### Source
- @REQ:PROBLEM-001: 진행 상황 추적이 어려운 문제 해결
- @VISION:STRATEGY-001: 단순함과 직관성을 유지하며 진행 관리 기능 에스넥
- SPEC-001: 기본 CRUD 기능 위에 구축

## @DESIGN:STATUS-MODEL-001 상태 모델 설계

### 상태 열거형 정의
```typescript
enum TodoStatus {
  PENDING = 'PENDING',           // 미완료 (기본값)
  IN_PROGRESS = 'IN_PROGRESS',   // 진행중
  COMPLETED = 'COMPLETED'        // 완료
}

interface TodoWithStatus extends Todo {
  status: TodoStatus;
  statusUpdatedAt: Date;         // 상태 변경 시간
  completedAt?: Date;           // 완료 시간 (선택사항)
}
```

### 데이터베이스 스키마 확장
```prisma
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

### 상태 전환 루트
```typescript
// 허용되는 상태 전환 매트릭
const ALLOWED_TRANSITIONS: Record<TodoStatus, TodoStatus[]> = {
  PENDING: [TodoStatus.IN_PROGRESS, TodoStatus.COMPLETED],
  IN_PROGRESS: [TodoStatus.COMPLETED, TodoStatus.PENDING],
  COMPLETED: [TodoStatus.PENDING]  // 다시 열기 가능
};

// 비즈니스 규칙
function validateStatusTransition(from: TodoStatus, to: TodoStatus): boolean {
  return ALLOWED_TRANSITIONS[from].includes(to);
}
```

## @DESIGN:STATUS-API-001 상태 관리 API 설계

### 상태 전환 API
```typescript
// PATCH /api/todos/[id]/status - 상태 변경
type UpdateStatusRequest = {
  status: TodoStatus;
};

type UpdateStatusResponse = {
  id: string;
  status: TodoStatus;
  statusUpdatedAt: Date;
  completedAt?: Date;
};

// GET /api/todos?status={status} - 상태별 필터링
type FilteredTodosResponse = {
  todos: TodoWithStatus[];
  total: number;
  filter: {
    status?: TodoStatus;
  };
};
```

### 상태 및 통계 API
```typescript
// GET /api/todos/statistics - 상태별 통계
type TodoStatisticsResponse = {
  total: number;
  byStatus: {
    [key in TodoStatus]: number;
  };
  completionRate: number;      // 완료율 (0-100)
  recentCompleted: Todo[];     // 최근 완료 항목 (5개)
};
```

## @DESIGN:STATUS-UI-001 상태 관리 UI 설계

### 상태 지시자 컴포넌트
```typescript
// 상태 배지 컴포넌트
function StatusBadge({ status }: { status: TodoStatus }) {
  const statusConfig = {
    PENDING: { label: '미완료', color: 'gray', icon: '⏳' },
    IN_PROGRESS: { label: '진행중', color: 'blue', icon: '▶️' },
    COMPLETED: { label: '완료', color: 'green', icon: '✓' }
  };
  
  return (
    <Badge color={statusConfig[status].color}>
      {statusConfig[status].icon} {statusConfig[status].label}
    </Badge>
  );
}

// 상태 전환 버튼 그룹
function StatusActions({ currentStatus, onStatusChange }: StatusActionsProps) {
  const availableActions = ALLOWED_TRANSITIONS[currentStatus];
  
  return (
    <ButtonGroup>
      {availableActions.map(nextStatus => (
        <Button 
          key={nextStatus}
          onClick={() => onStatusChange(nextStatus)}
          variant="outline"
        >
          {getStatusActionLabel(currentStatus, nextStatus)}
        </Button>
      ))}
    </ButtonGroup>
  );
}
```

### 필터 및 뷰 컴포넌트
```typescript
// 상태 필터 컴포넌트
function StatusFilter({ currentFilter, onFilterChange }: FilterProps) {
  return (
    <Select value={currentFilter} onChange={onFilterChange}>
      <option value="ALL">모든 할일</option>
      <option value="PENDING">미완료</option>
      <option value="IN_PROGRESS">진행중</option>
      <option value="COMPLETED">완료</option>
    </Select>
  );
}

// 진행률 인디케이터
function ProgressIndicator({ statistics }: { statistics: TodoStatisticsResponse }) {
  return (
    <div>
      <ProgressBar value={statistics.completionRate} />
      <Text>완료율: {statistics.completionRate.toFixed(1)}%</Text>
      <StatusCounts counts={statistics.byStatus} />
    </div>
  );
}
```

## @TASK:STATUS-IMPLEMENTATION-001 구현 작업 분해

### Phase 1: 데이터 모델 확장
- [ ] Prisma 스키마에 status 필드 및 enum 추가 (@DATA:STATUS-SCHEMA-001)
- [ ] 데이터베이스 마이그레이션 (기존 데이터 PENDING으로 초기화) (@DATA:STATUS-MIGRATION-001)
- [ ] TodoWithStatus 인터페이스 및 타입 정의 (@DATA:STATUS-TYPES-001)

### Phase 2: 비즈니스 로직 구현
- [ ] 상태 전환 검증 로직 (@API:STATUS-VALIDATION-001)
- [ ] 상태 업데이트 서비스 함수 (@API:STATUS-SERVICE-001)
- [ ] 상태별 통계 계산 로직 (@API:STATUS-STATS-001)

### Phase 3: API 엔드포인트 확장
- [ ] PATCH /api/todos/[id]/status 엔드포인트 (@API:STATUS-UPDATE-001)
- [ ] GET /api/todos 필터링 기능 추가 (@API:STATUS-FILTER-001)
- [ ] GET /api/todos/statistics 엔드포인트 (@API:STATUS-STATISTICS-001)
- [ ] 기존 CRUD API에 status 필드 포함 (@API:STATUS-INTEGRATION-001)

### Phase 4: UI 컴포넌트 구현
- [ ] StatusBadge 컴포넌트 (@UI:STATUS-BADGE-001)
- [ ] StatusActions 컴포넌트 (@UI:STATUS-ACTIONS-001)
- [ ] StatusFilter 컴포넌트 (@UI:STATUS-FILTER-001)
- [ ] ProgressIndicator 컴포넌트 (@UI:STATUS-PROGRESS-001)
- [ ] TodoItem 컴포넌트에 상태 관리 기능 통합 (@UI:STATUS-INTEGRATION-001)

### Phase 5: 품질 보증
- [ ] 상태 전환 단위 테스트 (@TEST:STATUS-UNIT-001)
- [ ] 상태 필터링 통합 테스트 (@TEST:STATUS-INTEGRATION-001)
- [ ] 상태 관리 UI 테스트 (@TEST:STATUS-UI-001)
- [ ] 상태 마이그레이션 테스트 (@TEST:STATUS-MIGRATION-001)

## @TEST:STATUS-STRATEGY-001 상태 관리 테스트 전략

### 상태 전환 테스트 시나리오
1. **정상 전환**: PENDING → IN_PROGRESS → COMPLETED
2. **건너뛰기 전환**: PENDING → COMPLETED (직접 완료)
3. **되돌리기**: COMPLETED → PENDING (다시 열기)
4. **잘못된 전환**: COMPLETED → IN_PROGRESS (불허용)
5. **동일 상태 전환**: PENDING → PENDING (무시)

### 데이터 무결성 테스트
1. **상태 업데이트 시 타임스탬프 갱신**
2. **완료 시간 자동 설정 (COMPLETED 전환 시)**
3. **완료 시간 자동 제거 (COMPLETED에서 다른 상태로 전환 시)**
4. **동시성 제어 (같은 할일 동시 상태 변경)**

### 성능 테스트 고려사항
- **대량 데이터**: 1000개 할일 대상 필터링 성능
- **동시 상태 변경**: 10명 동시 상태 업데이트
- **통계 계산**: 상태별 카운트 및 완료율 계산 성능

## 의존성 및 통합

### SPEC-001과의 의존성
- **필수**: SPEC-001의 기본 CRUD 기능이 완전히 구현되어야 함
- **확장**: 기존 Todo 엔티티에 status 필드 추가
- **역호환성**: 기존 API는 status 필드 없이도 정상 동작

### SPEC-003과의 동시 구현 가능성
- **독립적**: 우선순위 기능과 독립적으로 범위
- **합성 가능**: 추후 상태+우선순위 드로 결합 수정 역능 거할정
- **데이터 공존**: 같은 Todo 엔티티를 확장하는 방식

## 추적성 태그 체계

**Primary Chain**:
- @REQ:TODO-STATUS-001 → @DESIGN:STATUS-MODEL-001 → @TASK:STATUS-IMPLEMENTATION-001 → @TEST:STATUS-STRATEGY-001

**Implementation**:
- @FEATURE:STATUS-MANAGEMENT → @API:STATUS-ENDPOINTS → @UI:STATUS-COMPONENTS → @DATA:STATUS-SCHEMA

**Quality**:
- @PERF:STATUS-FILTERING → @SEC:STATUS-VALIDATION → @DOCS:STATUS-API → @TAG:STATUS-TRACEABILITY

**Integration**:
- @INTEGRATION:SPEC-001-STATUS → @MIGRATION:STATUS-DATA → @COMPATIBILITY:STATUS-API

---

*이 명세는 SPEC-001의 기본 CRUD 기능 위에 상태 관리 기능을 추가하여, 사용자가 할일의 진행 상황을 체계적으로 관리할 수 있도록 합니다. 3단계 상태 머신과 직관적인 UI로 생산성과 성취감을 동시에 증대시킵니다.*