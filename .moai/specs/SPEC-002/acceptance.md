# SPEC-002 수락 기준: 할일 상태 관리

> **3단계 상태 머신** - PENDING → IN_PROGRESS → COMPLETED의 직관적 진행 관리

## @TEST:STATUS-ACCEPTANCE-001 핵심 수락 기준

### AC-1: 상태 전환 기능
**Given-When-Then 시나리오 6개**

#### 시나리오 1.1: 정상적인 상태 전환 - PENDING에서 IN_PROGRESS (성공 경로)
```gherkin
Given "예시 할일"이 PENDING 상태로 존재하는 상태
When 사용자가 "시작하기" 버튼을 클릭하면
Then 할일의 상태가 IN_PROGRESS로 변경되고
  And 상태 배지가 ▶️ 진행중으로 표시되며
  And statusUpdatedAt이 현재 시간으로 업데이트된다
```

#### 시나리오 1.2: 건너뛰기 전환 - PENDING에서 COMPLETED (성공 경로)
```gherkin
Given "예시 할일"이 PENDING 상태로 존재하는 상태
When 사용자가 "완료 처리" 버튼을 클릭하면
Then 할일의 상태가 COMPLETED로 변경되고
  And 상태 배지가 ✓ 완료로 표시되며
  And completedAt이 현재 시간으로 설정되고
  And statusUpdatedAt도 함께 업데이트된다
```

#### 시나리오 1.3: 비즈니스 규칙 위반 - COMPLETED에서 IN_PROGRESS (실패 경로)
```gherkin
Given "예시 할일"이 COMPLETED 상태로 존재하는 상태
When 사용자가 IN_PROGRESS로 상태 전환을 시도하면
Then "잘못된 상태 전환입니다" 오류 메시지가 표시되고
  And 할일의 상태는 COMPLETED로 유지되며
  And statusUpdatedAt도 변경되지 않는다
```

#### 시나리오 1.4: 다시 열기 - COMPLETED에서 PENDING (성공 경로)
```gherkin
Given "예시 할일"이 COMPLETED 상태로 완료된 상태
When 사용자가 "다시 열기" 버튼을 클릭하면
Then 할일의 상태가 PENDING으로 변경되고
  And completedAt이 null로 초기화되며
  And statusUpdatedAt이 현재 시간으로 업데이트된다
```

#### 시나리오 1.5: 동일 상태 전환 시도 (엣지 케이스)
```gherkin
Given "예시 할일"이 IN_PROGRESS 상태로 존재하는 상태
When API를 통해 동일한 IN_PROGRESS 상태로 전환을 시도하면
Then "동일한 상태로는 전환할 수 없습니다" 메시지가 반환되고
  And 어떤 데이터도 변경되지 않는다
```

#### 시나리오 1.6: 존재하지 않는 할일 상태 전환 (오류 처리)
```gherkin
Given 데이터베이스에 존재하지 않는 todo ID가 있는 상태
When 해당 ID로 상태 전환을 시도하면
Then "404 Not Found" HTTP 상태 코드가 반환되고
  And "할일을 찾을 수 없습니다" 오류 메시지가 포함된다
```

### AC-2: 상태별 필터링 기능

#### 시나리오 2.1: PENDING 상태 할일만 조회 (성공 경로)
```gherkin
Given 3개의 할일이 있고 각각 PENDING, IN_PROGRESS, COMPLETED 상태인 상태
When 사용자가 "미완료" 필터를 선택하면
Then PENDING 상태의 할일 1개만 목록에 표시되고
  And 총 개수가 1개로 표시되며
  And 필터 상태가 UI에 올바르게 표시된다
```

#### 시나리오 2.2: 모든 상태 할일 조회 (기본 상태)
```gherkin
Given 여러 상태의 할일들이 있는 상태
When 사용자가 "모든 할일" 필터를 선택하면
Then 모든 상태의 할일이 표시되고
  And 각 할일에 적절한 상태 배지가 표시되며
  And 생성 시간 역순으로 정렬된다
```

#### 시나리오 2.3: 완료된 할일만 조회 (성취감 확인)
```gherkin
Given 5개의 할일 중 3개가 COMPLETED 상태인 상태
When 사용자가 "완료" 필터를 선택하면
Then COMPLETED 상태의 할일 3개만 표시되고
  And 각 할일에 completedAt 시간이 표시되며
  And ✓ 완료 배지가 녹색으로 강조 표시된다
```

#### 시나리오 2.4: 빈 필터 결과 (엣지 케이스)
```gherkin
Given 모든 할일이 PENDING 상태인 상태
When 사용자가 "완료" 필터를 선택하면
Then "완료된 할일이 없습니다" 메시지가 표시되고
  And 빈 목록 안내가 적절히 표시되며
  And 필터 설정은 유지된다
```

### AC-3: 상태 시각화 및 UI 기능

#### 시나리오 3.1: 상태별 색상 및 아이콘 구분 (시각적 피드백)
```gherkin
Given 서로 다른 3가지 상태의 할일이 있는 상태
When 사용자가 할일 목록을 확인하면
Then PENDING 할일에는 회색 ⏳ 배지가 표시되고
  And IN_PROGRESS 할일에는 파란색 ▶️ 배지가 표시되며
  And COMPLETED 할일에는 녹색 ✓ 배지가 표시된다
```

#### 시나리오 3.2: 동적 상태 전환 버튼 (컴텍스트 인식 인터페이스)
```gherkin
Given 할일이 IN_PROGRESS 상태인 상태
When 사용자가 해당 할일의 상태 전환 영역에 마우스를 올리면
Then "완료" 및 "대기로 복귀" 버튼만 표시되고
  And 비허용 전환은 버튼이 나타나지 않으며
  And 각 버튼에 적절한 라벨이 표시된다
```

#### 시나리오 3.3: 진행률 인디케이터 표시 (성취감 시각화)
```gherkin
Given 10개 할일 중 3개가 COMPLETED, 2개가 IN_PROGRESS, 5개가 PENDING 상태
When 사용자가 메인 대시보드를 확인하면
Then 진행률이 30% (3/10)로 표시되고
  And 상태별 개수가 시각적으로 표시되며
  And 전체 진행 바에 30% 쳄워진 상태로 나타난다
```

### AC-4: 상태 통계 및 분석 기능

#### 시나리오 4.1: 상태별 개수 통계 (데이터 정확성)
```gherkin
Given 100개의 할일이 있고 40개는 PENDING, 35개는 IN_PROGRESS, 25개는 COMPLETED 상태
When /api/todos/statistics API를 호출하면
Then 응답에 total: 100이 포함되고
  And byStatus.PENDING: 40, byStatus.IN_PROGRESS: 35, byStatus.COMPLETED: 25가 포함되며
  And completionRate: 25.0 (백분율)이 올바르게 계산된다
```

#### 시나리오 4.2: 최근 완료 항목 표시 (동기 부여)
```gherkin
Given 최근 1시간 내에 5개의 할일이 COMPLETED로 전환된 상태
When 사용자가 대시보드를 열면
Then "최근 완료" 섹션에 5개 항목이 표시되고
  And 각 항목에 완료 시간이 상대적으로 표시되며 ("10분 전", "한 시간 전")
  And 시간 역순으로 정렬된다
```

#### 시나리오 4.3: 빈 데이터 상황 통계 (엣지 케이스)
```gherkin
Given 데이터베이스에 할일이 전혀 없는 상태
When /api/todos/statistics API를 호출하면
Then total: 0, completionRate: 0.0이 반환되고
  And byStatus 객체에 모든 상태가 0으로 설정되며
  And recentCompleted 배열이 비어있다
```

## @TEST:STATUS-PERFORMANCE-001 상태 관리 성능 수락 기준

### 상태 전환 성능 기준

#### 성능 시나리오 P-1: 단일 상태 전환 응답 시간
```gherkin
Given 1000개의 할일이 데이터베이스에 있는 상태
When PATCH /api/todos/[id]/status API로 상태 전환을 요청하면
Then API 응답 시간이 100ms 미만이어야 하고
  And 데이터베이스 업데이트가 정상적으로 완료되어야 한다
```

#### 성능 시나리오 P-2: 대량 데이터 상태 필터링
```gherkin
Given 10,000개의 할일이 다양한 상태로 존재하는 상태
When GET /api/todos?status=COMPLETED 요청을 전송하면
Then API 응답 시간이 300ms 미만이어야 하고
  And 필터링된 결과가 올바르게 반환되어야 한다
```

#### 성능 시나리오 P-3: 동시 상태 전환 처리
```gherkin
Given 동시에 20명의 사용자가 서로 다른 할일의 상태를 변경하는 상태
When 모든 사용자가 동시에 상태 전환을 요청하면
Then 모든 요청이 200ms 내에 완료되고
  And 데이터 무결성이 유지되어야 하며
  And 충돌이나 데이터 손실이 발생하지 않아야 한다
```

### 상태 통계 계산 성능

#### 성능 시나리오 P-4: 대량 데이터 통계 계산
```gherkin
Given 50,000개의 할일 데이터가 다양한 상태로 존재하는 상태
When /api/todos/statistics API를 호출하면
Then 통계 계산 응답 시간이 500ms 미만이어야 하고
  And CPU 사용률이 80% 미만을 유지해야 하며
  And 메모리 사용량이 500MB 미만을 유지해야 한다
```

## @TEST:STATUS-RELIABILITY-001 신뢰성 수락 기준

### 상태 전환 데이터 무결성

#### 신뢰성 시나리오 R-1: 트랜잭션 롤백 시 상태 유지
```gherkin
Given 할일이 IN_PROGRESS 상태인 상태
When 상태 전환 중 데이터베이스 연결이 끊어지면
Then 트랜잭션이 롤백되고
  And 할일의 상태는 원래의 IN_PROGRESS로 유지되며
  And statusUpdatedAt도 변경되지 않아야 한다
```

#### 신뢰성 시나리오 R-2: 동시 수정 충돌 처리
```gherkin
Given 같은 할일에 대해 두 사용자가 동시에 상태 전환을 시도하는 상태
When 첫 번째 사용자는 IN_PROGRESS로, 두 번째 사용자는 COMPLETED로 전환을 시도하면
Then 한 사용자의 요청만 성공하고
  And 다른 사용자는 "충돌 발생" 오류를 받는다
  And 데이터베이스에 두 번의 변경이 모두 적용되지 않아야 한다
```

#### 신뢰성 시나리오 R-3: 네트워크 장애 시 상태 복구
```gherkin
Given 상태 전환 과정에서 일시적인 네트워크 오류가 발생한 상태
When 네트워크가 복구된 후 재시도하면
Then 상태 전환이 정상적으로 완료되고
  And 데이터 비일관성이 발생하지 않으며
  And 모든 타임스탬프가 올바르게 기록된다
```

## @TEST:STATUS-USABILITY-001 상태 관리 사용성 수락 기준

### 직관적 상태 전환 인터페이스

#### 사용성 시나리오 U-1: 상태 전환 첫 사용
```gherkin
Given 상태 관리 기능을 처음 사용하는 사용자
When 할일 항목에 마우스를 호버하면
Then 가능한 상태 전환 버튼들이 명확하게 표시되고
  And 각 버튼에 직관적인 라벨이 사용되며 ("시작하기", "완료") 
  And 도움말 없이 3분 내에 상태 전환을 성공할 수 있어야 한다
```

#### 사용성 시나리오 U-2: 상태별 시각적 구분
```gherkin
Given 서로 다른 상태의 할일들이 학배된 상태
When 사용자가 목록을 스캔할 때
Then 2초 내에 각 상태를 색상과 아이콘만으로 구분할 수 있고
  And 색상 인지 어려움이 있는 사용자도 아이콘으로 구분 가능하다
```

#### 사용성 시나리오 U-3: 모바일 상태 관리 인터페이스
```gherkin
Given 모바일 브라우저에서 상태 관리 기능을 사용하는 상태
When 사용자가 할일의 상태 전환을 시도하면
Then 터치 인터페이스가 대화형 방식으로 설계되어 있고
  And 버튼 크기가 터치하기 적절한 크기로 설정되어 있으며
  And 상태 전환 후 시각적 피드백이 명확하다
```

### 진행상황 트래킹 경험

#### 사용성 시나리오 U-4: 진행률 대시보드 사용성
```gherkin
Given 다양한 진행 단계의 할일들이 있는 상태
When 사용자가 대시보드를 확인하면
Then 한 눈에 전체 진행 상황을 파악할 수 있고
  And "얼마나 많이 완료했는지" 즉시 인지 가능하며
  And 성취감을 느낄 수 있는 시각적 요소들이 포함되어 있다
```

## @TEST:INTEGRATION-001 통합 테스트 수락 기준

### SPEC-001 기능과의 통합

#### 통합 시나리오 I-1: 기존 CRUD 역호환성
```gherkin
Given SPEC-001의 기본 CRUD 기능이 이미 구현된 상태
When SPEC-002의 상태 관리 기능을 추가한 후
Then 기존 할일 생성/수정/삭제 기능이 모두 정상 동작하고
  And 기존 API 엔드포인트가 모두 올바르게 작동하며
  And 새로 생성되는 할일은 자동으로 PENDING 상태로 설정된다
```

#### 통합 시나리오 I-2: 데이터베이스 스키마 마이그레이션
```gherkin
Given SPEC-001로 생성된 기존 할일 데이터가 있는 상태
When 상태 관리 마이그레이션을 실행하면
Then 기존 모든 할일의 status가 PENDING으로 초기화되고
  And statusUpdatedAt이 적절한 기본값으로 설정되며
  And 데이터 손실 없이 스키마 변경이 완료된다
```

#### 통합 시나리오 I-3: 전체 워크플로우 통합 테스트
```gherkin
Given 빈 데이터베이스 상태
When 사용자가 "새 프로젝트 기획"이라는 할일을 생성하고
  And IN_PROGRESS로 상태를 변경하고
  And 나중에 COMPLETED로 상태를 변경하면
Then 전체 과정이 아무 오류 없이 완료되고
  And 진행률이 100%로 표시되며
  And 완료 시간이 올바르게 기록된다
```

## 예외 상황 및 오류 처리

### 오류 메시지 수락 기준

1. **비즈니스 규칙 위반**: "잘못된 상태 전환입니다. COMPLETED 상태에서는 PENDING으로만 전환 가능합니다."
2. **존재하지 않는 리소스**: "할일을 찾을 수 없습니다. 삭제되었거나 존재하지 않는 ID입니다."
3. **잘못된 상태값**: "올바르지 않은 상태값입니다. PENDING, IN_PROGRESS, COMPLETED 중 하나를 선택하세요."
4. **동시성 충돌**: "상태 변경 중 충돌이 발생했습니다. 잠시 후 다시 시도해주세요."

### 사용자 경험 가이드라인

1. **오류 메시지**: 단순하고 이해하기 쉬운 한국어
2. **시각적 피드백**: 성공/실패에 따른 색상 및 아이콘 차별화
3. **진행 상태 표시**: 상태 전환 중 로딩 인디케이터 제공
4. **디바운스 정책**: 빠른 연속 클릭 방지

## 테스트 도구 및 환경

### 상태 관리 전용 테스트 퍘

- **상태 전환 목 객체**: 비즈니스 로직 테스트
- **대량 데이트 설릿**: 성능 테스트용 가짜 데이터
- **동시성 시뮬레이터**: 레이스 컨디션 테스트
- **시각적 회귀 테스트**: UI 컴포넌트 스냅샷 비교

### 테스트 데이터 관리

```typescript
// 테스트 데이터 팩토리 패턴
class TodoStatusTestFactory {
  static createTodoWithStatus(status: TodoStatus, overrides?: Partial<Todo>) {
    return {
      id: uuid(),
      title: `Test Todo - ${status}`,
      description: `Test description for ${status} todo`,
      status,
      statusUpdatedAt: new Date(),
      completedAt: status === TodoStatus.COMPLETED ? new Date() : undefined,
      createdAt: new Date(),
      updatedAt: new Date(),
      ...overrides
    };
  }
  
  static createBulkTodosWithDistribution(total: number, distribution: Record<TodoStatus, number>) {
    // 대량 데이터 생성 로직
  }
}
```

## 완료 및 검증 기준

### Definition of Done 체크리스트

**기능적 완료 기준**
- [ ] 3단계 상태 전환 모든 경로 테스트 통과
- [ ] 비즈니스 규칙 위반 시 제시입 오류 처리
- [ ] 상태별 필터링 모든 경우 동작 확인
- [ ] 대시보드 통계 정확성 검증
- [ ] 모바일/데스크톱 UI 반응형 디자인

**기술적 완료 기준**
- [ ] SPEC-001 API 역호환성 100% 보장
- [ ] 데이터베이스 마이그레이션 무사고 완료
- [ ] 상태 전환 성능 100ms 미만 달성
- [ ] 대량 데이터(10K 개) 필터링 300ms 미만
- [ ] 동시 상태 변경 충돌 시나리오 대응

**품질 완룼 기준**
- [ ] 상태 관리 모듈 커버리지 90% 이상
- [ ] 비즈니스 로직 단위 테스트 100% 커버리지
- [ ] E2E 테스트 모든 상태 전환 시나리오 통과
- [ ] 접근성 지침 준수 (키보드, 스크린 리더)
- [ ] 다국어 지원 준비 (문자열 외부화)

**사용자 경험 완료 기준**
- [ ] 초보 사용자 3분 내 상태 전환 성공
- [ ] 상태 전환 오류 메시지 이해도 90% 이상
- [ ] 모바일 브라우저 터치 인터페이스 사용성 인증
- [ ] 진행률 대시보드 성취감 피드백 효과 확인

---

*이 수락 기준은 3단계 상태 관리 체계를 통해 사용자의 할일 진행 상황 추적과 생산성 향상을 담보합니다. SPEC-001의 기본 CRUD 기능 위에 자연스럽게 확장되도록 설계되었으며, 비즈니스 로직의 정확성과 사용자 경험의 직관성을 동시에 충족시킵니다.*