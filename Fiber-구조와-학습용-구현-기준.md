# React Fiber 구조와 학습용 구현 기준

## 📌 Fiber란?

**React Fiber는 렌더링 및 업데이트 과정을 더 유연하고 효율적으로 만들기 위해 도입된 내부 아키텍처다.**  
React 16부터 도입되었으며, 가상 DOM을 더 세밀하고 통제 가능한 단위로 나누기 위한 기반이다.

---

## 🎯 Fiber 도입 배경 및 의도

### 기존 문제점 (React 15 이하)
- 동기적 재귀 렌더링으로 인해 긴 트리를 렌더할 때 **브라우저 응답성 저하**
- **렌더링 우선순위 조정 불가**
- **비동기 작업 중단 불가**

### Fiber의 해결 목표
| 목적                        | 설명 |
|-----------------------------|------|
| **Interruptible rendering** | 렌더링 작업 중단 및 재개 가능 |
| **Scheduling**              | 렌더링 우선순위 지정 가능 |
| **Incremental rendering**   | 렌더링 작업 분할 처리 |
| **Concurrency**             | 동시성 지원 (React 18+ 기능 기반) |
| **Better error handling**   | 컴포넌트 단위 오류 격리 가능 |

---

## 🧱 Fiber 구조 핵심 필드

| 필드 | 설명 |
|------|------|
| `type` | 컴포넌트 타입 (`string` / `function` / `symbol`) |
| `props` | 전달된 속성 객체 |
| `dom` | 연결된 실제 DOM 노드 |
| `parent` | 부모 Fiber |
| `child` | 첫 번째 자식 Fiber |
| `sibling` | 다음 형제 Fiber |
| `memoizedState` | 훅 상태 배열 (`useState` 등) |
| `hookIndex` | 훅 호출 순서 추적 |
| `alternate` | 이전 렌더 트리의 Fiber (비교용) |
| `effectTag` | 커밋 단계 작업 태그 (`'PLACEMENT' | 'UPDATE' | 'DELETION'`) |

---

## 🧪 학습용 구현 기준

### 포함해야 할 최소 필드

| 필드 | 이유 |
|------|------|
| `type` | 무엇을 렌더링할지 판단 |
| `props` | 렌더링에 필요한 데이터 |
| `dom` | 실제 DOM 반영 시 필요 |
| `parent` / `child` / `sibling` | 트리 구조 순회용 |
| `memoizedState` | 훅 상태 저장 (`useState`) |
| `hookIndex` | 훅 순서 추적 |
| `alternate` | 이전 트리와 비교 위해 필요 |
| `effectTag` | 커밋 단계 작업 결정 |

### 생략 가능한 필드 (학습 단계 한정)

| 필드 | 설명 |
|------|------|
| `return` | `parent`로 대체 가능 |
| `updateQueue` | `useReducer` 등 고급 훅 구현 시 필요 |
| `lanes`, `expirationTime` | 우선순위 기반 스케줄링 용도 |
| `flags`, `mode` | React 내부 제어용 |
| `ref`, `effectList`, `deletions` | 최적화 및 고급 기능용 |

---

## ✅ 요약

- **Fiber는 React 렌더링의 최소 단위이자 상태 단위**
- **렌더링을 유휴 시간에 나눠 실행하고, 중단과 재개를 가능케 함**
- **학습용 구현에서는 핵심 렌더링 흐름 파악에 필요한 최소 필드만 구성해도 충분**
- **스케줄링, 최적화, 동시성 관련 기능은 학습 후반에 점진적으로 확장**

