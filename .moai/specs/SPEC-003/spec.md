# SPEC-003: 할일 우선순위 설정 및 정렬

## @REQ:TODO-PRIORITY-001 요구사항 정의

### Engineering Requirements
- **기술 스택**: SPEC-001 기반 + 우선순위 시스템 추가
- **아키텍처**: 기존 4계층 구조 확장 (Business Logic 계층 정렬 로직 강화)
- **우선순위 레벨**: 5단계 우선순위 (URGENT, HIGH, MEDIUM, LOW, NONE)
- **정렬 전략**: 우선순위 기반 스마트 정렬 + 생성일 조합

### Acceptance Criteria
1. 사용자는 할일에 5단계 우선순위를 설정할 수 있다
2. 사용자는 우선순위에 따라 할일 목록을 정렬할 수 있다
3. 사용자는 우선순위별로 할일을 필터링할 수 있다
4. 각 우선순위에 따라 시각적 구분이 명확하다 (색상, 아이콘)
5. 우선순위 변경 시 자동 정렬 업데이트가 적용된다

### Rationale
- **업무 효율성**: 중요한 작업을 다른 작업보다 우선 처리
- **인지 부하 감소**: 매번 중요도 판단하지 않고 우선순위 보고 처리
- **직관적 정렬**: 5단계 우선순위로 매우 긴급 ~ 중요도 없음까지 균직
- **지능형 정렬**: 우선순위 + 생성일 조합으로 스마트 정렬

### Source
- @REQ:PROBLEM-001: 우선순위 없이 나열만 되어 중요한 일을 놓치는 문제 해결
- @VISION:STRATEGY-001: 단순함과 직관성을 유지하며 우선순위 관리 기능 추가
- SPEC-001: 기본 CRUD 기능 위에 구축

## @DESIGN:PRIORITY-MODEL-001 우선순위 모델 설계

### 우선순위 열거형 정의
```typescript
enum TodoPriority {
  URGENT = 'URGENT',     // 매우 긴급 (빨강색)
  HIGH = 'HIGH',         // 높음 (주황색)
  MEDIUM = 'MEDIUM',     // 보통 (노란색, 기본값)
  LOW = 'LOW',           // 낮음 (파란색)
  NONE = 'NONE'          // 없음 (회색)
}

interface TodoWithPriority extends Todo {
  priority: TodoPriority;
  priorityUpdatedAt: Date;     // 우선순위 변경 시간
  sortOrder?: number;          // 사용자 정의 정렬 순서 (선택사항)
}
```

### 데이터베이스 스키마 확장
```prisma
model Todo {
  id                  String       @id @default(uuid())
  title               String
  description         String?
  priority            TodoPriority @default(MEDIUM)
  priorityUpdatedAt   DateTime     @default(now())
  sortOrder           Int?
  createdAt           DateTime     @default(now())
  updatedAt           DateTime     @updatedAt
  
  @@index([priority, createdAt])  // 우선순위 + 생성일 정렬 인덱스
  @@index([sortOrder])            // 사용자 정의 정렬 인덱스
}

enum TodoPriority {
  URGENT
  HIGH
  MEDIUM
  LOW
  NONE
}
```

### 우선순위 값 매핑
```typescript
// 정렬용 우선순위 가중치
const PRIORITY_WEIGHT: Record<TodoPriority, number> = {
  URGENT: 1000,    // 최우선
  HIGH: 100,
  MEDIUM: 10,
  LOW: 1,
  NONE: 0          // 최하위
};

// 스마트 정렬: 우선순위 + 생성일 조합
function calculateSortScore(todo: TodoWithPriority): number {
  const priorityScore = PRIORITY_WEIGHT[todo.priority];
  const recencyScore = Date.now() - todo.createdAt.getTime();
  return priorityScore * 1000000 - recencyScore;  // 우선순위 우선, 최신순
}
```

## @DESIGN:PRIORITY-API-001 우선순위 API 설계

### 우선순위 관리 API
```typescript
// PATCH /api/todos/[id]/priority - 우선순위 변경
type UpdatePriorityRequest = {
  priority: TodoPriority;
};

type UpdatePriorityResponse = {
  id: string;
  priority: TodoPriority;
  priorityUpdatedAt: Date;
};

// GET /api/todos?priority={priority}&sort={sortBy} - 우선순위 필터링 & 정렬
type PriorityFilteredTodosResponse = {
  todos: TodoWithPriority[];
  total: number;
  filter: {
    priority?: TodoPriority;
    sortBy: 'priority' | 'created' | 'custom';
  };
  pagination?: {
    page: number;
    limit: number;
    totalPages: number;
  };
};
```

### 정렬 및 대량 데이터 API
```typescript
// POST /api/todos/reorder - 사용자 정의 정렬
type ReorderTodosRequest = {
  todoIds: string[];           // 새로운 순서대로 정렬된 ID 배열
  referenceId?: string;        // 기준이 되는 todo ID (선택사항)
  position?: 'before' | 'after'; // referenceId 기준 위치
};

type ReorderTodosResponse = {
  updatedTodos: TodoWithPriority[];
  affectedCount: number;
};

// GET /api/todos/priorities/statistics - 우선순위 통계
type PriorityStatisticsResponse = {
  total: number;
  byPriority: {
    [key in TodoPriority]: number;
  };
  urgentOverdue: number;        // 기한 지난 URGENT 항목
  highPriorityPending: number;  // 미완료 HIGH 항목
  averageCompletionTime: {      // 우선순위별 평균 완료 시간
    [key in TodoPriority]: number; // 단위: 시간
  };
};
```

## @DESIGN:PRIORITY-UI-001 우선순위 UI 설계

### 우선순위 시각화 컴포넌트
```typescript
// 우선순위 배지 컴포넌트
function PriorityBadge({ priority }: { priority: TodoPriority }) {
  const priorityConfig = {
    URGENT: { label: '매우 긴급', color: 'red', icon: '🔥', pulse: true },
    HIGH: { label: '높음', color: 'orange', icon: '⚠️', pulse: false },
    MEDIUM: { label: '보통', color: 'yellow', icon: '🟡', pulse: false },
    LOW: { label: '낮음', color: 'blue', icon: '🟦', pulse: false },
    NONE: { label: '없음', color: 'gray', icon: '⚪', pulse: false }
  };
  
  const config = priorityConfig[priority];
  
  return (
    <Badge 
      color={config.color} 
      className={config.pulse ? 'animate-pulse' : ''}
    >
      {config.icon} {config.label}
    </Badge>
  );
}

// 우선순위 선택자 컴포넌트
function PrioritySelector({ currentPriority, onPriorityChange }: PrioritySelectorProps) {
  return (
    <Select value={currentPriority} onChange={onPriorityChange}>
      <Option value="URGENT" className="text-red-600">
        🔥 매우 긴급
      </Option>
      <Option value="HIGH" className="text-orange-600">
        ⚠️ 높음
      </Option>
      <Option value="MEDIUM" className="text-yellow-600">
        🟡 보통 (기본)
      </Option>
      <Option value="LOW" className="text-blue-600">
        🟦 낮음
      </Option>
      <Option value="NONE" className="text-gray-600">
        ⚪ 없음
      </Option>
    </Select>
  );
}
```

### 정렬 및 필터 컴포넌트
```typescript
// 정렬 및 필터 컴포넌트
function TodoSortAndFilter({ onSortChange, onFilterChange }: SortFilterProps) {
  return (
    <div className="flex gap-4 items-center">
      <Select placeholder="우선순위 필터" onChange={onFilterChange}>
        <Option value="">모든 우선순위</Option>
        <Option value="URGENT">매우 긴급만</Option>
        <Option value="HIGH">높음 이상</Option>
        <Option value="MEDIUM">보통 이상</Option>
        <Option value="LOW">낮음 이상</Option>
      </Select>
      
      <Select defaultValue="priority" onChange={onSortChange}>
        <Option value="priority">우선순위 순</Option>
        <Option value="created">생성 시간 순</Option>
        <Option value="smart">스마트 정렬</Option>
        <Option value="custom">사용자 정의</Option>
      </Select>
      
      <Button 
        variant="outline" 
        onClick={() => toggleSortDirection()}
        className="flex items-center gap-1"
      >
        {ascending ? '↑' : '↓'} 정렬 순서
      </Button>
    </div>
  );
}

// 드래그 앤 드롭 정렬 컴포넌트
function DragDropTodoList({ todos, onReorder }: DragDropProps) {
  return (
    <SortableContext items={todos.map(todo => todo.id)}>
      <div className="space-y-2">
        {todos.map(todo => (
          <SortableItem key={todo.id} id={todo.id}>
            <TodoItemWithPriority 
              todo={todo} 
              onPriorityChange={(priority) => onPriorityUpdate(todo.id, priority)}
              draggable={true}
            />
          </SortableItem>
        ))}
      </div>
    </SortableContext>
  );
}
```

### 우선순위 대시보드
```typescript
// 우선순위 분석 대시보드
function PriorityDashboard({ statistics }: { statistics: PriorityStatisticsResponse }) {
  return (
    <div className="grid grid-cols-2 lg:grid-cols-4 gap-4">
      <PriorityCard 
        title="매우 긴급"
        count={statistics.byPriority.URGENT}
        color="red"
        urgent={true}
        description={`${statistics.urgentOverdue}개 기한 초과`}
      />
      <PriorityCard 
        title="높은 우선순위"
        count={statistics.byPriority.HIGH}
        color="orange"
        description={`${statistics.highPriorityPending}개 미완료`}
      />
      <PriorityCompletionChart 
        averageTimes={statistics.averageCompletionTime}
      />
      <QuickActions />
    </div>
  );
}

function PriorityCard({ title, count, color, urgent, description }: PriorityCardProps) {
  return (
    <Card className={`${urgent ? 'animate-pulse border-red-500' : ''}`}>
      <CardContent>
        <div className={`text-2xl font-bold text-${color}-600`}>{count}</div>
        <div className="text-sm text-gray-600">{title}</div>
        {description && (
          <div className="text-xs text-gray-500 mt-1">{description}</div>
        )}
      </CardContent>
    </Card>
  );
}
```

## @TASK:PRIORITY-IMPLEMENTATION-001 구현 작업 분해

### Phase 1: 데이터 모델 확장
- [ ] Prisma 스키마에 priority 필드 및 enum 추가 (@DATA:PRIORITY-SCHEMA-001)
- [ ] 데이터베이스 마이그레이션 (기존 데이터 MEDIUM으로 초기화) (@DATA:PRIORITY-MIGRATION-001)
- [ ] TodoWithPriority 인터페이스 및 타입 정의 (@DATA:PRIORITY-TYPES-001)
- [ ] 우선순위 인덱스 최적화 (@DATA:PRIORITY-INDEX-001)

### Phase 2: 우선순위 비즈니스 로직 구현
- [ ] 우선순위 가중치 및 점수 계산 로직 (@API:PRIORITY-SCORING-001)
- [ ] 스마트 정렬 알고리즘 구현 (@API:PRIORITY-SMART-SORT-001)
- [ ] 우선순위별 통계 계산 로직 (@API:PRIORITY-STATS-001)
- [ ] 대량 데이터 정렬 최적화 (@API:PRIORITY-PERFORMANCE-001)

### Phase 3: API 엔드포인트 확장
- [ ] PATCH /api/todos/[id]/priority 엔드포인트 (@API:PRIORITY-UPDATE-001)
- [ ] GET /api/todos 우선순위 필터링 & 정렬 기능 (@API:PRIORITY-FILTER-SORT-001)
- [ ] POST /api/todos/reorder 사용자 정의 정렬 (@API:PRIORITY-REORDER-001)
- [ ] GET /api/todos/priorities/statistics 엔드포인트 (@API:PRIORITY-STATISTICS-001)
- [ ] 기존 CRUD API에 priority 필드 포함 (@API:PRIORITY-INTEGRATION-001)

### Phase 4: UI 컴포넌트 구현
- [ ] PriorityBadge 컴포넌트 (@UI:PRIORITY-BADGE-001)
- [ ] PrioritySelector 컴포넌트 (@UI:PRIORITY-SELECTOR-001)
- [ ] TodoSortAndFilter 컴포넌트 (@UI:PRIORITY-SORT-FILTER-001)
- [ ] DragDropTodoList 컴포넌트 (@UI:PRIORITY-DRAG-DROP-001)
- [ ] PriorityDashboard 컴포넌트 (@UI:PRIORITY-DASHBOARD-001)
- [ ] 기존 TodoItem에 우선순위 기능 통합 (@UI:PRIORITY-INTEGRATION-001)

### Phase 5: 고급 기능 및 성능 최적화
- [ ] 대량 데이터 정렬 성능 최적화 (@PERF:PRIORITY-BULK-SORT-001)
- [ ] 우선순위 변경 이력 추적 (@FEATURE:PRIORITY-HISTORY-001)
- [ ] 자동 우선순위 제안 기능 (@FEATURE:PRIORITY-SMART-SUGGEST-001)
- [ ] 우선순위 기반 알림 시스템 (@FEATURE:PRIORITY-NOTIFICATIONS-001)

### Phase 6: 품질 보증
- [ ] 우선순위 설정 단위 테스트 (@TEST:PRIORITY-UNIT-001)
- [ ] 정렬 알고리즘 통합 테스트 (@TEST:PRIORITY-INTEGRATION-001)
- [ ] 대량 데이터 정렬 성능 테스트 (@TEST:PRIORITY-PERFORMANCE-001)
- [ ] 드래그 앤 드롭 UI 테스트 (@TEST:PRIORITY-UI-001)

## @TEST:PRIORITY-STRATEGY-001 우선순위 테스트 전략

### 우선순위 설정 테스트 시나리오
1. **5단계 우선순위 설정**: 모든 레벨 설정 가능
2. **우선순위 변경**: 기존 우선순위에서 다른 레벨로 변경
3. **기본값 처리**: 우선순위 미지정 시 MEDIUM 자동 설정
4. **잘못된 우선순위**: 없는 우선순위 설정 시도
5. **우선순위 삭제**: NONE으로 설정하여 우선순위 제거

### 정렬 알고리즘 테스트
1. **기본 우선순위 정렬**: URGENT → HIGH → MEDIUM → LOW → NONE 순서
2. **생성일 조합 정렬**: 동일 우선순위 내에서 생성일 순
3. **스마트 정렬**: 우선순위 + 생성일 가중치 조합
4. **사용자 정의 정렬**: sortOrder 필드 기반 정렬
5. **대량 데이터 정렬**: 1000개 이상 데이터 정렬 성능

### 성능 테스트 고려사항
- **인덱스 효과**: priority + createdAt 복합 인덱스 성능
- **대량 업데이트**: 우선순위 일괄 변경 성능
- **동시 접속**: 20명 동시 우선순위 변경 처리

## 의존성 및 통합

### SPEC-001과의 의존성
- **필수**: SPEC-001의 기본 CRUD 기능이 완전히 구현되어야 함
- **확장**: 기존 Todo 엔티티에 priority 필드 추가
- **역호환성**: 기존 API는 priority 필드 없이도 정상 동작

### SPEC-002와의 병렬 구현 가능성
- **독립적**: 상태 관리 기능과 독립적으로 범위
- **합성 가능**: 추후 상태+우선순위 결합 정렬 (예: 진행중이면서 URGENT 우선)
- **데이터 공존**: 같은 Todo 엔티티를 확장하는 방식

### 미래 확장 고려사항
- **상태+우선순위 콤비네이션**: "진행중 & 높은 우선순위" 정렬
- **스마트 알림**: URGENT 항목 대한 알림 시스템
- **AI 기반 우선순위 제안**: 사용자 패턴 학습으로 자동 우선순위 제안

## 추적성 태그 체계

**Primary Chain**:
- @REQ:TODO-PRIORITY-001 → @DESIGN:PRIORITY-MODEL-001 → @TASK:PRIORITY-IMPLEMENTATION-001 → @TEST:PRIORITY-STRATEGY-001

**Implementation**:
- @FEATURE:PRIORITY-MANAGEMENT → @API:PRIORITY-ENDPOINTS → @UI:PRIORITY-COMPONENTS → @DATA:PRIORITY-SCHEMA

**Quality**:
- @PERF:PRIORITY-SORTING → @SEC:PRIORITY-VALIDATION → @DOCS:PRIORITY-API → @TAG:PRIORITY-TRACEABILITY

**Integration**:
- @INTEGRATION:SPEC-001-PRIORITY → @INTEGRATION:SPEC-002-PRIORITY → @MIGRATION:PRIORITY-DATA → @COMPATIBILITY:PRIORITY-API

---

*이 명세는 SPEC-001의 기본 CRUD 기능 위에 5단계 우선순위 관리 체계를 추가하여, 사용자가 중요한 작업을 더 효율적으로 관리할 수 있도록 합니다. 스마트 정렬 알고리즘과 직관적인 UI로 업무 효율성과 인지 부하 감소를 동시에 달성하는 것이 목표입니다.*