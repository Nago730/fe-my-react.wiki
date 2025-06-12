<html>
<body>
<!--StartFragment--><html><head></head><body><p>두 가지 JSX 변환 방식이 공존하게 된 배경은 크게 <strong>이전 버전과의 호환성</strong>, <strong>번들 크기 최적화</strong>, 그리고 <strong>개발자 경험(Developer Experience)</strong> 향상 요구 때문입니다. 아래에서 차례로 살펴보겠습니다.</p>
<hr>
<h2>1. Classic Runtime의 탄생 배경</h2>
<ul>
<li>
<p><strong>React 0.14 – 16</strong> 시절에는 JSX를 쓰기 위해 항상</p>
<pre><code class="language-js">import React from 'react';
</code></pre>
<p>를 선언해야 했습니다.</p>
</li>
<li>
<p>JSX 트랜스파일러(Babel의 <code inline="">@babel/preset-react</code> 등)는 <code inline="">&lt;Foo /&gt;</code>를</p>
<pre><code class="language-js">React.createElement(Foo, null)
</code></pre>
<p>로 바꿔 주었고, 이때 <code inline="">React</code> 식별자가 반드시 존재해야 했어요.</p>
</li>
<li>
<p><strong>장점</strong></p>
<ul>
<li>
<p>매우 단순한 모델: 모든 JSX 호출이 <code inline="">React.createElement</code>로 집중</p>
</li>
<li>
<p>어느 도구를 써도(에디터, 빌드, 테스트) 동일한 호출 규칙</p>
</li>
</ul>
</li>
<li>
<p><strong>단점</strong></p>
<ul>
<li>
<p>JSX를 쓰는 파일마다 <code inline="">import React</code>가 반복</p>
</li>
<li>
<p>JSX 호출과 별도 리액트 요소 함수 간의 분리가 없어, 런타임에 불필요한 React 객체 로딩</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>2. Automatic Runtime 도입 이유</h2>
<p>React 팀과 Babel 커뮤니티는 다음과 같은 개선점을 목표로 <strong>React 17</strong> 버전 즈음에 새로운 JSX 트랜스폼(Automatic Runtime)을 설계했습니다.</p>
<ol>
<li>
<p><strong><code inline="">import React</code> 생략</strong></p>
<ul>
<li>
<p>JSX 코드에 더 이상 <code inline="">import React</code>가 필요 없도록</p>
</li>
<li>
<p>불필요한 식별자 선언을 줄여 코드가 깔끔해짐</p>
</li>
</ul>
</li>
<li>
<p><strong>번들 최적화</strong></p>
<ul>
<li>
<p>호출한 JSX 타입에 따라 필요한 헬퍼(함수)만 가져오도록</p>
</li>
<li>
<p>예를 들어 단일 자식이면 <code inline="">jsx</code>만, 다중 자식이면 <code inline="">jsxs</code>만 임포트 → 번들 크기 감소</p>
</li>
</ul>
</li>
<li>
<p><strong>Tree-shaking 강화</strong></p>
<ul>
<li>
<p>이전에는 <code inline="">React</code> 네임스페이스 전체를 묶어서 가져왔지만, 이제는 개별 헬퍼만 가져옴</p>
</li>
<li>
<p>남는 unused 코드를 효과적으로 제거</p>
</li>
</ul>
</li>
<li>
<p><strong>더 유연한 헬퍼 확장</strong></p>
<ul>
<li>
<p><code inline="">jsxDEV</code> 같은 개발 전용 헬퍼를 분리하여, 개발 모드에서만 추가 검사 삽입 가능</p>
</li>
<li>
<p>커스텀 런타임(예: Preact, 여러분의 <code inline="">@my-react</code>) 도 쉽게 연결할 수 있게 설계</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>3. 두 방식의 비교</h2>

항목 | Classic Runtime | Automatic Runtime
-- | -- | --
필수 import | import React from 'react' | 없음 (자동으로 헬퍼 import)
변환 결과 | React.createElement(...) | import { jsx, jsxs } from 'react/jsx-runtime'jsx(...)/jsxs(...)
번들 크기 | 크다 (React 네임스페이스 전체) | 작다 (사용한 헬퍼만 가져옴)
사용 편의성 | JSX마다 React 선언 필요 | 선언 없이 바로 JSX 사용 가능
커스텀 런타임 | pragma 주석(@jsx)로만 대응 | jsxImportSource 옵션으로 간편 지정 가능


<hr>
<h2>4. 실전에서의 선택</h2>
<ul>
<li>
<p><strong>레거시 프로젝트</strong>나 <strong>간단한 라이브러리</strong> 개발 시<br>
Classic Runtime을 여전히 쓰기도 합니다. (<code inline="">jsxRuntime: 'classic'</code>)</p>
</li>
<li>
<p><strong>신규 React 17+ 프로젝트</strong>, 혹은 <strong>번들 크기와 빌드 속도 최적화</strong>가 필요할 때<br>
Automatic Runtime(<code inline="">jsxRuntime: 'automatic'</code>)을 기본으로 사용합니다.</p>
</li>
<li>
<p><strong>Vite/esbuild 환경</strong>에서는 Classic Runtime이 기본이고, Automatic Runtime을 쓰려면 Babel 플러그인(<code inline="">@vitejs/plugin-react</code>)을 이용하는 편이 가장 수월합니다.</p>
</li>
</ul>
<hr>
<h3>결론</h3>
<ul>
<li>
<p><strong>호환성과 단순성</strong>을 위해 Classic Runtime이 오랫동안 기본이었고,</p>
</li>
<li>
<p><strong>최적화 및 DX 향상</strong>을 위해 Automatic Runtime이 새롭게 설계되어 선택지가 늘어난 형태입니다.</p>
</li>
</ul>
<p>이제 프로젝트 성격과 목표에 맞춰, 두 가지 방식 중 적합한 쪽을 골라 사용하시면 됩니다!</p></body></html><!--EndFragment-->
</body>
</html>