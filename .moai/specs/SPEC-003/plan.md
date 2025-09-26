# SPEC-003 TDD 구현 계획: 할일 우선순위 설정 및 정렬

> **SPEC-001 기반 확장** - 기본 CRUD 위에 5단계 우선순위 체계 추가

## @TASK:PRIORITY-TDD-001 전체 TDD 사이클 개요

### 우선순위별 마일스톤

#### 1차 목표: 우선순위 기초 체계 구축
- 5단계 우선순위 열거형 및 가중치 체계
- 기본 우선순위 비즈니스 로직 구현

#### 2차 목표: 정렬 알고리즘 개발
- 우선순위 기반 정렬 로직
- 스마트 정렬 (우선순위 + 생성일 조합)

#### 3차 목표: API 및 데이터 계층 확장
- 우선순위 설정 엔드포인트
- 필터링 및 정렬 기능 API

#### 최종 목표: 고급 UI 및 UX 기능
- 드래그 앤 드롭 사용자 정의 정렬
- 우선순위 대시보드 및 시각화

## RED Phase: 실패 테스트 작성

### Step 1: 우선순위 비즈니스 로직 테스트 (@TEST:PRIORITY-LOGIC-001)

```typescript
// __tests__/lib/priorityService.test.ts
describe('Priority Management Logic', () => {
  describe('priority weight calculation', () => {
    it('should fail - no priority weight implementation', () => {
      // GIVEN: 아직 구현되지 않은 우선순위 가중치 체계
      const priority = TodoPriority.HIGH;
      
      // WHEN: 우선순위 가중치 계산 시도
      // THEN: 구현 에러 발생 (실패 예상)
      expect(() => {
        const weight = calculatePriorityWeight(priority);
      }).toThrow('Priority weight not implemented');
    });
    
    it('should fail with invalid priority value', () => {
      // 잘못된 우선순위값 입력 시 에러 처리
    });
  });
  
  describe('smart sorting algorithm', () => {
    it('should fail initially - no smart sort implementation', () => {
      // GIVEN: 다양한 우선순위와 생성일의 할일 배열
      const todos = [
        createTodo({ priority: TodoPriority.LOW, createdAt: new Date('2024-01-01') }),
        createTodo({ priority: TodoPriority.URGENT, createdAt: new Date('2024-01-02') })
      ];
      
      // WHEN: 스마트 정렬 시도
      // THEN: 구현되지 않았으므로 실패 (실패 예상)
      expect(() => {
        smartSortTodos(todos);
      }).toThrow();
    });
  });
});
```

### Step 2: 우선순위 API 엔드포인트 테스트 (@TEST:PRIORITY-API-001)

```typescript
// __tests__/api/todos/[id]/priority.test.ts
describe('/api/todos/[id]/priority endpoints', () => {
  describe('PATCH /api/todos/[id]/priority', () => {
    it('should fail initially - no priority update implementation', async () => {
      // GIVEN: 아직 구현되지 않은 우선순위 업데이트 API
      const todoId = 'existing-todo-id';
      const priorityUpdate = { priority: 'HIGH' };
      
      // WHEN: PATCH 요청
      const response = await fetch(`/api/todos/${todoId}/priority`, {
        method: 'PATCH',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(priorityUpdate)
      });
      
      // THEN: 404 또는 구현 에러 (실패 예상)
      expect(response.status).not.toBe(200);
    });
    
    it('should fail with invalid priority value', async () => {
      // 잘못된 우선순위값으로 PATCH 요청
    });
  });
});

// __tests__/api/todos.test.ts (기존 파일 확장)
describe('GET /api/todos with priority sorting', () => {
  it('should fail initially - no priority sorting implementation', async () => {
    // GIVEN: 우선순위 정렬 기능이 아직 구현되지 않음
    // WHEN: sort=priority 파라미터로 GET 요청
    const response = await fetch('/api/todos?sort=priority');
    
    // THEN: 정렬되지 않은 결과 또는 에러 (실패 예상)
    const data = await response.json();
    expect(data.todos[0].priority).toBeUndefined(); // 아직 priority 필드 없음
  });
});
```

### Step 3: 우선순위 UI 컴포넌트 테스트 (@TEST:PRIORITY-UI-001)

```typescript
// __tests__/components/PriorityBadge.test.tsx
describe('PriorityBadge Component', () => {
  it('should fail to render - component not implemented', () => {
    // GIVEN: 아직 구현되지 않은 PriorityBadge 컴포넌트
    // WHEN: HIGH 우선순위로 렌더링 시도
    // THEN: 에러 발생 (컴포넌트 없음)
    expect(() => {
      render(<PriorityBadge priority={TodoPriority.HIGH} />);
    }).toThrow();
  });
});

// __tests__/components/PrioritySelector.test.tsx
describe('PrioritySelector Component', () => {
  it('should fail to show all priority options - not implemented', () => {
    // GIVEN: 우선순위 선택자가 구현되지 않음
    const mockOnChange = jest.fn();
    
    // WHEN: 우선순위 선택자 렌더링
    render(
      <PrioritySelector 
        currentPriority={TodoPriority.MEDIUM} 
        onPriorityChange={mockOnChange} 
      />
    );
    
    // THEN: 5가지 우선순위 옵션이 표시되지 않음 (실패 예상)
    expect(screen.queryByText('매우 긴급')).toBeNull();
    expect(screen.queryByText('높음')).toBeNull();
  });
});

// __tests__/components/DragDropTodoList.test.tsx
describe('DragDropTodoList Component', () => {
  it('should fail to handle drag and drop - not implemented', () => {
    // GIVEN: 드래그 앤 드롭 기능이 구현되지 않음
    const mockOnReorder = jest.fn();
    const todos = [createTodo(), createTodo()];
    
    // WHEN: 드래그 앤 드롭 컴포넌트 렌더링
    // THEN: 에러 발생 또는 기능 없음 (실패 예상)
    expect(() => {
      render(<DragDropTodoList todos={todos} onReorder={mockOnReorder} />);
    }).toThrow();
  });
});
```

## GREEN Phase: 최소 구현

### Step 1: 우선순위 기본 체계 구현 (@TASK:IMPLEMENT-PRIORITY-SYSTEM-001)

```typescript
// src/lib/types.ts (기존 파일 확장)
export enum TodoPriority {
  URGENT = 'URGENT',
  HIGH = 'HIGH',
  MEDIUM = 'MEDIUM',
  LOW = 'LOW',
  NONE = 'NONE'
}

export interface TodoWithPriority extends Todo {
  priority: TodoPriority;
  priorityUpdatedAt: Date;
  sortOrder?: number;
}

// src/lib/priorityService.ts (새 파일)
export const PRIORITY_WEIGHT: Record<TodoPriority, number> = {
  URGENT: 1000,
  HIGH: 100,
  MEDIUM: 10,
  LOW: 1,
  NONE: 0
};

export function calculatePriorityWeight(priority: TodoPriority): number {
  const weight = PRIORITY_WEIGHT[priority];
  if (weight === undefined) {
    throw new Error(`Invalid priority: ${priority}`);
  }
  return weight;
}

export function calculateSortScore(todo: TodoWithPriority): number {
  const priorityScore = calculatePriorityWeight(todo.priority);
  const recencyScore = Date.now() - todo.createdAt.getTime();
  return priorityScore * 1000000 - recencyScore;  // 우선순위 우선, 최신순 보조
}

export function smartSortTodos(todos: TodoWithPriority[]): TodoWithPriority[] {
  return todos.sort((a, b) => {
    const scoreA = calculateSortScore(a);
    const scoreB = calculateSortScore(b);
    return scoreB - scoreA; // 내림차순 정렬
  });
}

export async function updateTodoPriority(id: string, priority: TodoPriority): Promise<TodoWithPriority> {
  // 최소 검증
  if (!Object.values(TodoPriority).includes(priority)) {
    throw new Error('Invalid priority value');
  }
  
  const existing = await prisma.todo.findUnique({ where: { id } });
  if (!existing) {
    throw new Error('Todo not found');
  }
  
  return prisma.todo.update({
    where: { id },
    data: {
      priority,
      priorityUpdatedAt: new Date()
    }
  });
}
```

### Step 2: 데이터베이스 스키마 확장 (@TASK:IMPLEMENT-PRIORITY-SCHEMA-001)

```prisma
// prisma/schema.prisma (기존 파일 수정)
model Todo {
  id                  String       @id @default(uuid())
  title               String
  description         String?
  priority            TodoPriority @default(MEDIUM)
  priorityUpdatedAt   DateTime     @default(now())
  sortOrder           Int?
  createdAt           DateTime     @default(now())
  updatedAt           DateTime     @updatedAt
  
  @@index([priority, createdAt])  // 우선순위 정렬 인덱스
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

```bash
# 마이그레이션 스크립트 개요
npx prisma migrate dev --name add_todo_priority
# 기존 데이터 MEDIUM으로 초기화 자동 처리
```

### Step 3: API 엔드포인트 최소 구현 (@TASK:IMPLEMENT-PRIORITY-API-001)

```typescript
// src/app/api/todos/[id]/priority/route.ts (새 파일)
import { updateTodoPriority } from '@/lib/priorityService';

export async function PATCH(request: Request, { params }: { params: { id: string } }) {
  try {
    const { priority } = await request.json();
    const updatedTodo = await updateTodoPriority(params.id, priority);
    return NextResponse.json(updatedTodo);
  } catch (error) {
    if (error.message === 'Todo not found') {
      return NextResponse.json({ error: 'Todo not found' }, { status: 404 });
    }
    if (error.message === 'Invalid priority value') {
      return NextResponse.json({ error: 'Invalid priority value' }, { status: 400 });
    }
    return NextResponse.json({ error: 'Internal server error' }, { status: 500 });
  }
}

// src/app/api/todos/route.ts (기존 파일 수정)
export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);
  const priorityFilter = searchParams.get('priority');
  const sortBy = searchParams.get('sort') || 'created';
  
  let whereClause = {};
  if (priorityFilter && Object.values(TodoPriority).includes(priorityFilter as TodoPriority)) {
    whereClause = { priority: priorityFilter };
  }
  
  let orderByClause;
  switch (sortBy) {
    case 'priority':
      // Prisma는 enum 정렬을 직접 지원하지 않으므로 raw SQL 사용
      orderByClause = [{ priority: 'asc' }, { createdAt: 'desc' }];
      break;
    case 'smart':
      // 스마트 정렬은 애플리케이션 레벨에서 처리
      orderByClause = { createdAt: 'desc' }; // 일단 기본 정렬
      break;
    default:
      orderByClause = { createdAt: 'desc' };
  }
  
  let todos = await prisma.todo.findMany({
    where: whereClause,
    orderBy: orderByClause
  });
  
  // 스마트 정렬이 요청된 경우 애플리케이션에서 업닸리처리
  if (sortBy === 'smart') {
    todos = smartSortTodos(todos as TodoWithPriority[]);
  }
  
  return NextResponse.json({ 
    todos, 
    total: todos.length,
    filter: { priority: priorityFilter, sortBy }
  });
}
```

### Step 4: UI 컴포넌트 최소 구현 (@TASK:IMPLEMENT-PRIORITY-UI-001)

```typescript
// src/components/PriorityBadge.tsx (새 파일)
import { TodoPriority } from '@/lib/types';

const PRIORITY_CONFIG = {
  URGENT: { label: '매우 긴급', color: 'red', icon: '🔥', pulse: true },
  HIGH: { label: '높음', color: 'orange', icon: '⚠️', pulse: false },
  MEDIUM: { label: '보통', color: 'yellow', icon: '🟡', pulse: false },
  LOW: { label: '낮음', color: 'blue', icon: '🟦', pulse: false },
  NONE: { label: '없음', color: 'gray', icon: '⚪', pulse: false }
};

export function PriorityBadge({ priority }: { priority: TodoPriority }) {
  const config = PRIORITY_CONFIG[priority];
  return (
    <span className={`inline-flex items-center px-2 py-1 rounded-full text-xs font-medium bg-${config.color}-100 text-${config.color}-800 ${config.pulse ? 'animate-pulse' : ''}`}>
      {config.icon} {config.label}
    </span>
  );
}

// src/components/PrioritySelector.tsx (새 파일)
import { TodoPriority } from '@/lib/types';

export function PrioritySelector({ 
  currentPriority, 
  onPriorityChange 
}: {
  currentPriority: TodoPriority;
  onPriorityChange: (priority: TodoPriority) => void;
}) {
  return (
    <select 
      value={currentPriority} 
      onChange={(e) => onPriorityChange(e.target.value as TodoPriority)}
      className="block w-full rounded-md border-gray-300 shadow-sm focus:border-indigo-500 focus:ring-indigo-500 sm:text-sm"
    >
      <option value="URGENT" className="text-red-600">🔥 매우 긴급</option>
      <option value="HIGH" className="text-orange-600">⚠️ 높음</option>
      <option value="MEDIUM" className="text-yellow-600">🟡 보통 (기본)</option>
      <option value="LOW" className="text-blue-600">🟦 낮음</option>
      <option value="NONE" className="text-gray-600">⚪ 없음</option>
    </select>
  );
}

// src/components/TodoSortAndFilter.tsx (새 파일)
export function TodoSortAndFilter({
  onSortChange,
  onFilterChange,
  currentSort = 'created',
  currentFilter = ''
}: {
  onSortChange: (sort: string) => void;
  onFilterChange: (filter: string) => void;
  currentSort?: string;
  currentFilter?: string;
}) {
  return (
    <div className="flex gap-4 items-center mb-4">
      <select 
        value={currentFilter} 
        onChange={(e) => onFilterChange(e.target.value)}
        className="rounded-md border-gray-300"
      >
        <option value="">모든 우선순위</option>
        <option value="URGENT">매우 긴급만</option>
        <option value="HIGH">높음 우선순위</option>
        <option value="MEDIUM">보통 우선순위</option>
        <option value="LOW">낮은 우선순위</option>
      </select>
      
      <select 
        value={currentSort} 
        onChange={(e) => onSortChange(e.target.value)}
        className="rounded-md border-gray-300"
      >
        <option value="priority">우선순위 순</option>
        <option value="created">생성 시간 순</option>
        <option value="smart">스마트 정렬</option>
      </select>
    </div>
  );
}
```

## REFACTOR Phase: 품질 개선

### Step 1: 우선순위 시스템 고도화 (@TASK:REFACTOR-PRIORITY-SYSTEM-001)

1. **우선순위 엠진 및 전략 예다 긁맀**
   ```typescript
   // src/lib/priorityEngine.ts
   export class PriorityEngine {
     private static instance: PriorityEngine;
     private strategies = new Map<string, SortStrategy>();
     
     static getInstance(): PriorityEngine {
       if (!PriorityEngine.instance) {
         PriorityEngine.instance = new PriorityEngine();
       }
       return PriorityEngine.instance;
     }
     
     registerSortStrategy(name: string, strategy: SortStrategy) {
       this.strategies.set(name, strategy);
     }
     
     sort(todos: TodoWithPriority[], strategyName: string): TodoWithPriority[] {
       const strategy = this.strategies.get(strategyName);
       if (!strategy) {
         throw new Error(`Sort strategy '${strategyName}' not found`);
       }
       return strategy.sort(todos);
     }
   }
   
   // 전략 패턴 구현
   export interface SortStrategy {
     sort(todos: TodoWithPriority[]): TodoWithPriority[];
   }
   
   export class PrioritySortStrategy implements SortStrategy {
     sort(todos: TodoWithPriority[]): TodoWithPriority[] {
       return todos.sort((a, b) => {
         const weightA = PRIORITY_WEIGHT[a.priority];
         const weightB = PRIORITY_WEIGHT[b.priority];
         return weightB - weightA;
       });
     }
   }
   
   export class SmartSortStrategy implements SortStrategy {
     sort(todos: TodoWithPriority[]): TodoWithPriority[] {
       return todos.sort((a, b) => {
         const scoreA = this.calculateSmartScore(a);
         const scoreB = this.calculateSmartScore(b);
         return scoreB - scoreA;
       });
     }
     
     private calculateSmartScore(todo: TodoWithPriority): number {
       const priorityScore = PRIORITY_WEIGHT[todo.priority];
       const ageInHours = (Date.now() - todo.createdAt.getTime()) / (1000 * 60 * 60);
       const agePenalty = Math.min(ageInHours * 0.1, 10); // 최대 10점 감점
       return priorityScore - agePenalty;
     }
   }
   
   export class CustomSortStrategy implements SortStrategy {
     sort(todos: TodoWithPriority[]): TodoWithPriority[] {
       return todos.sort((a, b) => {
         // sortOrder가 있으면 우선 사용
         if (a.sortOrder !== undefined && b.sortOrder !== undefined) {
           return a.sortOrder - b.sortOrder;
         }
         // 없으면 기본 우선순위 순으로
         return PRIORITY_WEIGHT[b.priority] - PRIORITY_WEIGHT[a.priority];
       });
     }
   }
   ```

2. **우선순위 및 타개 간 개선**
   ```typescript
   // src/lib/priorityValidation.ts
   export class PriorityValidator {
     static validatePriority(priority: string): TodoPriority {
       if (!Object.values(TodoPriority).includes(priority as TodoPriority)) {
         throw new PriorityValidationError(
           `Invalid priority: ${priority}. Must be one of: ${Object.values(TodoPriority).join(', ')}`
         );
       }
       return priority as TodoPriority;
     }
     
     static validateSortOrder(sortOrder: number): number {
       if (!Number.isInteger(sortOrder) || sortOrder < 0) {
         throw new PriorityValidationError('Sort order must be a non-negative integer');
       }
       return sortOrder;
     }
   }
   
   export class PriorityValidationError extends Error {
     constructor(message: string) {
       super(message);
       this.name = 'PriorityValidationError';
     }
   }
   ```

3. **우선순위 통계 및 분석 개선**
   ```typescript
   // src/lib/priorityAnalytics.ts
   export class PriorityAnalytics {
     static calculateStatistics(todos: TodoWithPriority[]): PriorityStatistics {
       const total = todos.length;
       const byPriority = this.countByPriority(todos);
       const completionTimes = this.calculateAverageCompletionTimes(todos);
       
       return {
         total,
         byPriority,
         urgentOverdue: this.countUrgentOverdue(todos),
         highPriorityPending: this.countHighPriorityPending(todos),
         averageCompletionTime: completionTimes,
         productivityScore: this.calculateProductivityScore(todos)
       };
     }
     
     private static countByPriority(todos: TodoWithPriority[]): Record<TodoPriority, number> {
       return todos.reduce((acc, todo) => {
         acc[todo.priority] = (acc[todo.priority] || 0) + 1;
         return acc;
       }, {} as Record<TodoPriority, number>);
     }
     
     private static calculateProductivityScore(todos: TodoWithPriority[]): number {
       // 우선순위에 따른 생산성 점수 알고리즘
       let score = 0;
       todos.forEach(todo => {
         const priorityMultiplier = PRIORITY_WEIGHT[todo.priority] / 100;
         score += priorityMultiplier;
       });
       return Math.round(score);
     }
   }
   ```

### Step 2: 고급 UI 및 UX 기능 개선 (@TASK:REFACTOR-PRIORITY-UX-001)

1. **드래그 앤 드롭 기능**
   ```typescript
   // src/components/DragDropTodoList.tsx
   import { DndContext, closestCenter, DragEndEvent } from '@dnd-kit/core';
   import { SortableContext, verticalListSortingStrategy } from '@dnd-kit/sortable';
   import { SortableItem } from './SortableItem';
   
   export function DragDropTodoList({
     todos,
     onReorder
   }: {
     todos: TodoWithPriority[];
     onReorder: (reorderedIds: string[]) => void;
   }) {
     const handleDragEnd = (event: DragEndEvent) => {
       const { active, over } = event;
       
       if (active.id !== over?.id) {
         const oldIndex = todos.findIndex(todo => todo.id === active.id);
         const newIndex = todos.findIndex(todo => todo.id === over?.id);
         
         const newOrder = arrayMove(todos, oldIndex, newIndex);
         onReorder(newOrder.map(todo => todo.id));
       }
     };
     
     return (
       <DndContext collisionDetection={closestCenter} onDragEnd={handleDragEnd}>
         <SortableContext items={todos.map(t => t.id)} strategy={verticalListSortingStrategy}>
           <div className="space-y-2">
             {todos.map(todo => (
               <SortableItem key={todo.id} id={todo.id}>
                 <TodoItemWithPriority todo={todo} />
               </SortableItem>
             ))}
           </div>
         </SortableContext>
       </DndContext>
     );
   }
   ```

2. **우선순위 시각화 대시보드**
   ```typescript
   // src/components/PriorityDashboard.tsx
   export function PriorityDashboard({ statistics }: { statistics: PriorityStatistics }) {
     return (
       <div className="bg-white rounded-lg shadow p-6">
         <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-6">
           <PriorityMetricCard 
             title="매우 긴급"
             count={statistics.byPriority.URGENT || 0}
             color="red"
             trend={statistics.trends?.urgent || 0}
             urgent={true}
           />
           <PriorityMetricCard 
             title="높은 우선순위"
             count={statistics.byPriority.HIGH || 0}
             color="orange"
             trend={statistics.trends?.high || 0}
           />
           <PriorityMetricCard 
             title="생산성 점수"
             count={statistics.productivityScore}
             color="green"
             trend={statistics.trends?.productivity || 0}
           />
           <QuickActionCard todos={statistics.total} />
         </div>
         
         <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
           <PriorityDistributionChart distribution={statistics.byPriority} />
           <CompletionTimeChart averageTimes={statistics.averageCompletionTime} />
         </div>
       </div>
     );
   }
   ```

3. **우선순위 자동 제안 기능**
   ```typescript
   // src/lib/prioritySuggestion.ts
   export class PriorityAI {
     static suggestPriority(todo: Partial<TodoWithPriority>): TodoPriority {
       // 간단한 키워드 기반 제안 알고리즘
       const title = todo.title?.toLowerCase() || '';
       const description = todo.description?.toLowerCase() || '';
       
       const urgentKeywords = ['긴급', '즉시', '오늘', '마감일', 'urgent', 'asap'];
       const highKeywords = ['중요', '빨리', '우선', 'important', 'priority'];
       const lowKeywords = ['나중', '여유', '참고', 'later', 'optional'];
       
       if (urgentKeywords.some(keyword => title.includes(keyword) || description.includes(keyword))) {
         return TodoPriority.URGENT;
       }
       
       if (highKeywords.some(keyword => title.includes(keyword) || description.includes(keyword))) {
         return TodoPriority.HIGH;
       }
       
       if (lowKeywords.some(keyword => title.includes(keyword) || description.includes(keyword))) {
         return TodoPriority.LOW;
       }
       
       return TodoPriority.MEDIUM; // 기본값
     }
     
     static provideSuggestionReason(todo: Partial<TodoWithPriority>, suggestedPriority: TodoPriority): string {
       // 제안 이유 설명
       const title = todo.title?.toLowerCase() || '';
       
       switch (suggestedPriority) {
         case TodoPriority.URGENT:
           return '"긴급", "오늘" 같은 키워드를 바탕으로 매우 긴급으로 제안됩니다.';
         case TodoPriority.HIGH:
           return '"중요", "우선" 같은 키워드를 바탕으로 높은 우선순위로 제안됩니다.';
         case TodoPriority.LOW:
           return '"나중", "여유" 같은 키워드를 바탕으로 낮은 우선순위로 제안됩니다.';
         default:
           return '특별한 키워드가 감지되지 않아 보통 우선순위로 제안됩니다.';
       }
     }
   }
   ```

### Step 3: 성능 및 대량 데이터 최적화 (@TASK:REFACTOR-PRIORITY-PERF-001)

1. **데이터베이스 인덱스 최적화**
   ```sql
   -- 우선순위 정렬용 복합 인덱스
   CREATE INDEX idx_todos_priority_created ON "Todo" (priority, "createdAt" DESC);
   
   -- 사용자 정의 정렬용 인덱스
   CREATE INDEX idx_todos_sort_order ON "Todo" ("sortOrder") WHERE "sortOrder" IS NOT NULL;
   
   -- 우선순위별 통계용 인덱스
   CREATE INDEX idx_todos_priority_stats ON "Todo" (priority, "completedAt");
   ```

2. **대량 데이터 정렬 최적화**
   ```typescript
   // src/lib/priorityPerformance.ts
   export class PriorityPerformanceOptimizer {
     static async sortTodosOptimized(
       filters: PriorityFilters,
       sortStrategy: string,
       pagination: { page: number; limit: number }
     ): Promise<PaginatedTodos> {
       const { page, limit } = pagination;
       const offset = (page - 1) * limit;
       
       // 대량 데이터 시 애플리케이션 정렬 대신 DB 정렬 활용
       if (sortStrategy === 'priority') {
         return this.sortByPriorityInDB(filters, offset, limit);
       }
       
       // 스마트 정렬은 애플리케이션에서 처리 (상대적으로 적은 데이터만)
       if (sortStrategy === 'smart') {
         const todos = await this.getBaseTodos(filters, 1000); // 최대 1000개만
         const smartSorted = smartSortTodos(todos);
         return {
           todos: smartSorted.slice(offset, offset + limit),
           total: smartSorted.length,
           page,
           limit
         };
       }
       
       return this.sortByCreatedInDB(filters, offset, limit);
     }
     
     private static async sortByPriorityInDB(
       filters: PriorityFilters, 
       offset: number, 
       limit: number
     ): Promise<PaginatedTodos> {
       // Prisma로 우선순위 열거형 정렬
       const todos = await prisma.todo.findMany({
         where: filters,
         orderBy: [
           { priority: 'asc' },  // URGENT(0) -> HIGH(1) -> ... 순서
           { createdAt: 'desc' }
         ],
         skip: offset,
         take: limit
       });
       
       const total = await prisma.todo.count({ where: filters });
       
       return { todos, total, page: Math.floor(offset / limit) + 1, limit };
     }
   }
   ```

3. **쿠리 및 이벤트 기반 캐싱**
   ```typescript
   // src/lib/priorityCache.ts
   export class PriorityCacheManager {
     private static cache = new Map<string, CachedResult>();
     private static readonly TTL = 5 * 60 * 1000; // 5분
     
     static async getCachedTodos(
       cacheKey: string,
       fetchFunction: () => Promise<TodoWithPriority[]>
     ): Promise<TodoWithPriority[]> {
       const cached = this.cache.get(cacheKey);
       
       if (cached && Date.now() - cached.timestamp < this.TTL) {
         return cached.data;
       }
       
       const freshData = await fetchFunction();
       this.cache.set(cacheKey, {
         data: freshData,
         timestamp: Date.now()
       });
       
       return freshData;
     }
     
     static invalidateCache(pattern?: string) {
       if (pattern) {
         // 패턴에 맞는 캐시만 제거
         for (const key of this.cache.keys()) {
           if (key.includes(pattern)) {
             this.cache.delete(key);
           }
         }
       } else {
         // 전체 캐시 제거
         this.cache.clear();
       }
     }
   }
   
   interface CachedResult {
     data: TodoWithPriority[];
     timestamp: number;
   }
   ```

## 기술적 접근 방법

### 우선순위 시스템 설계 원칙

1. **전략 패턴 활용**
   ```typescript
   // 정렬 전략을 런타임에 바꾸기 가능
   const engine = PriorityEngine.getInstance();
   engine.registerSortStrategy('priority', new PrioritySortStrategy());
   engine.registerSortStrategy('smart', new SmartSortStrategy());
   engine.registerSortStrategy('custom', new CustomSortStrategy());
   
   const sorted = engine.sort(todos, userSelectedStrategy);
   ```

2. **성능 최적화 계층**
   - **DB 레벨**: 복합 인덱스로 우선순위 정렬 최적화
   - **API 레벨**: 페이지네이션과 전략별 버퍼링
   - **애플리케이션 레벨**: 스마트 정렬은 제한된 데이터에만 적용
   - **브라우저 레벨**: 캐싱과 Virtual Scrolling

3. **확장성 고려**
   ```typescript
   // 미래 AI 기낥 통합을 위한 인터페이스
   interface IPrioritySuggestionEngine {
     suggestPriority(todo: Partial<TodoWithPriority>): Promise<PrioritySuggestion>;
     learnFromUserChoice(todo: TodoWithPriority, userChoice: TodoPriority): void;
   }
   
   class KeywordBasedSuggestionEngine implements IPrioritySuggestionEngine {
     // 현재 구현: 키워드 기반
   }
   
   class MLBasedSuggestionEngine implements IPrioritySuggestionEngine {
     // 미래 구현: 머신러닝 기반
   }
   ```

### 사용자 경험 설계 원칙

1. **직관적 우선순위 체계**
   - URGENT (빨간색, 깜박임): 매우 긴급한 작업
   - HIGH (주황색): 중요한 작업
   - MEDIUM (노란색): 일반적인 작업
   - LOW (파란색): 낮은 우선순위
   - NONE (회색): 우선순위 없음

2. **점진적 공개 (Progressive Disclosure)**
   - 기본: 간단한 우선순위 선택자
   - 고급: 드래그 앤 드롭 사용자 정의 정렬
   - 전문: 우선순위 대시보드와 분석

3. **피드백 시스템**
   - 우선순위 변경 시 실시간 시각적 피드백
   - 스마트 정렬 시 정렬 이유 설명
   - 우선순위 제안 시 제안 근거 제시

## 리스크 및 대응 방안

### 기술적 리스크

1. **대량 데이터 정렬 성능**
   - **위험도**: 중간
   - **대응**: 페이지네이션 + DB 인덱스 활용
   - **모니터링**: 정렬 연산 시간 추적

2. **우선순위 데이터 비일관성**
   - **위험도**: 낮음
   - **대응**: 열거형 제약 조건 + 입력 검증
   - **모니터링**: 우선순위 값 이상 감지

3. **사용자 정의 정렬 충돌**
   - **위험도**: 중간
   - **대응**: sortOrder 필드와 냉시적 업데이트
   - **모니터링**: 정렬 순서 충돌 감지

### UX 리스크

1. **우선순위 피로도**
   - **대응**: 기본값 MEDIUM 및 자동 제안 기능
   - **완화**: 우선순위 설정을 선택사항으로

2. **복잡한 UI**
   - **대응**: 점진적 공개로 고급 기능 숨기기
   - **완화**: 기본 UI로도 80% 기능 사용 가능

## 완료 조건 (Definition of Done)

### 기능적 요구사항
- [ ] 5단계 우선순위 설정 및 변경 기능
- [ ] 우선순위/생성일/스마트/사용자정의 정렬 모드
- [ ] 우선순위별 필터링 기능
- [ ] 드래그 앤 드롭 사용자 정의 정렬
- [ ] 우선순위 대시보드 및 통계

### 기술적 요구사항
- [ ] SPEC-001 API 역호환성 100% 보장
- [ ] 데이터베이스 마이그레이션 무사고 완료
- [ ] 1000개 할일 우선순위 정렬 300ms 미만
- [ ] 전략 패턴 기반 유연한 정렬 체계
- [ ] 우선순위 비즈니스 로직 완료성

### 품질 요구사항
- [ ] 우선순위 관리 모듈 커버리지 90% 이상
- [ ] 대량 데이터 성능 테스트 통과
- [ ] 드래그 앤 드롭 UI 사용성 테스트 통과
- [ ] 우선순위 자동 제안 정확도 80% 이상
- [ ] 접근성 지침 준수 (색각, 키보드 사용)

### 사용자 경험 요구사항
- [ ] 초보 사용자 3분 내 우선순위 설정 성공
- [ ] 5가지 우선순위 시각적 구분 명확성
- [ ] 대시보드에서 우선순위 현황 한눈에 파악 가능
- [ ] 모바일 브라우저 드래그 앤 드롭 사용성

---

*이 계획은 SPEC-001의 기본 CRUD 기능 위에 5단계 우선순위 관리 체계를 추가합니다. 전략 패턴을 활용한 유연한 정렬 시스템과 직관적인 UI/UX로 사용자의 업무 효율성을 극대화하고 인지 부하를 최소화하는 것이 목표입니다.*