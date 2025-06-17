<html>
<body>
<!--StartFragment--><html><head></head><body><p><code inline="">Fiber</code>는 React의 <strong>렌더링 및 업데이트 성능 개선</strong>을 위해 도입된 핵심 아키텍처다. 간단히 말해:</p>
<blockquote>
<p><strong>"과거의 Stack 기반 재귀 렌더링의 한계를 극복하기 위한, React의 가상 DOM 트리의 구조화된 표현체이자 스케줄링 유닛이다."</strong></p>
</blockquote>
<hr>
<h2>1. 왜 React는 <code inline="">Fiber</code> 구조를 도입했나?</h2>
<h3>배경</h3>
<p>React 15까지는 <strong>재귀 호출 기반의 동기적 트리 렌더링</strong>을 사용했다. 이 구조의 단점은 다음과 같다:</p>
<ul>
<li>
<p><strong>렌더링이 중단 불가</strong>: 큰 컴포넌트 트리는 렌더링 중 JS 이벤트나 애니메이션 응답을 막음 (jank 발생)</p>
</li>
<li>
<p><strong>우선순위 제어 불가</strong>: 사용자 입력보다 로그 출력이나 애니메이션이 먼저 그려질 수 있음</p>
</li>
<li>
<p><strong>비동기 렌더링 불가능</strong></p>
</li>
</ul>
<h3>Fiber의 목적</h3>
<p><code inline="">Fiber</code>는 이 문제를 해결하기 위한 <strong>새로운 렌더링 엔진</strong>으로, 다음 목적을 가진다:</p>

목적 | 설명
-- | --
Interruptible rendering | 렌더링 중 requestIdleCallback 또는 scheduler를 통해 중단하고 나중에 이어 가능
Scheduling with priority | 작업의 중요도 기반으로 렌더 순서를 조정 가능
Incremental rendering | 렌더링 작업을 쪼개서 frame 단위로 수행
Concurrency | React 18부터 지원되는 startTransition, useDeferredValue 등과 연결됨
Better error handling | 각 fiber 단위로 오류 격리 (ErrorBoundary) 가능


<hr>
<h2>5. 생략 가능한 필드 (기초 학습 목적 기준)</h2>
<ul>
<li>
<p><code inline="">return</code> (parent로 충분)</p>
</li>
<li>
<p><code inline="">updateQueue</code> (useReducer 등에서나 필요)</p>
</li>
<li>
<p><code inline="">lanes</code>, <code inline="">expirationTime</code>, <code inline="">flags</code>, <code inline="">mode</code> 등: 고급 렌더링 제어</p>
</li>
<li>
<p><code inline="">ref</code>, <code inline="">deletions</code>, <code inline="">effectList</code>: 복잡한 동작 제어 시 사용</p>
</li>
</ul>
<hr>
<h2>✅ 요약</h2>
<ul>
<li>
<p><code inline="">Fiber</code>는 "렌더링의 단위이자 상태 보존 단위"다.</p>
</li>
<li>
<p>렌더링을 중단하고 다시 이어갈 수 있게 해주며, React의 동시성, 에러 경계, 최적화의 기반이 된다.</p>
</li>
<li>
<p>학습용 구현에서는 <strong>트리 구조, 훅 상태, DOM 참조, 이전 트리 비교, 커밋 정보</strong> 정도로 구성해도 충분하다.</p>
</li>
<li>
<p>처음엔 간단하게 시작하고, 동시성이나 스케줄링 등은 나중에 확장해도 늦지 않다.</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>