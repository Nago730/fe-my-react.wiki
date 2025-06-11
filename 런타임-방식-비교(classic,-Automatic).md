<html>
<body>
<!--StartFragment--><p>아래 표와 설명은 <strong>클래식 런타임</strong>(Classic)과 <strong>오토매틱 런타임</strong>(Automatic)의 주요 차이를 한눈에 보여줍니다.</p>

구분 | 클래식 런타임 | 오토매틱 런타임
-- | -- | --
JSX 변환 방식 | JSX → React.createElement(...) 호출 | JSX → jsx(...), jsxs(...) 호출
React import | 모든 JSX 파일 상단에 import React from 'react' 필수 | 별도 import React 불필요 (Auto 삽입)
설정 위치 | Babel 설정(@babel/preset-react 옵션) | TS/Vite 설정(jsxImportSource 또는 Babel 옵션)
프래그먼트 | JSX Fragment → React.Fragment | Fragment도 자동 삽입 (import { Fragment } from '…')
번들 사이즈 | 번들에 React 네임스페이스 포함 | 사용된 함수(jsx 등)만 번들에 포함
호환성 | React 16 이하, 기존 코드 그대로 적용 | React 17+ 전용
장점 | 설정 간단·직관적, 익숙함 | 코드 간결, 트리 쉐이킹 최적화, 번들 경량
단점 | 불필요하게 React 네임스페이스 포함 | 설정이 약간 복잡할 수 있음


<hr>
<h2>1. 핵심 차이</h2>
<ol>
<li>
<p><strong><code>import React</code>의 유무</strong></p>
<ul>
<li><strong>클래식</strong>: JSX를 만나면 무조건 <code>React.createElement</code>를 호출하므로, 파일마다 <code>import React from 'react'</code>가 필요</li>
<li><strong>오토매틱</strong>: Babel/Vite가 컴파일 시점에 자동으로 <code>import { jsx, jsxs, Fragment } from 'react/jsx-runtime'</code> 을 삽입해 주므로, 별도 React import 불필요</li>
</ul>
</li>
<li>
<p><strong>컴파일 결과</strong></p>
<ul>
<li>
<p><strong>클래식</strong></p>
<pre><code class="language-jsx">// JSX
const el = &lt;div&gt;Hello&lt;/div&gt;;
// ↓ 변환
const el = React.createElement(&quot;div&quot;, null, &quot;Hello&quot;);

</code></pre>
</li>
<li>
<p><strong>오토매틱</strong></p>
<pre><code class="language-jsx">// JSX
const el = &lt;div&gt;Hello&lt;/div&gt;;
// ↓ 변환 (단일 child일 땐 jsx, 다수 child일 땐 jsxs)
const el = jsx(&quot;div&quot;, { children: &quot;Hello&quot; });

</code></pre>
</li>
</ul>
</li>
<li>
<p><strong>설정 방법</strong></p>
<ul>
<li>
<p><strong>클래식 (Babel)</strong></p>
<pre><code>// babel.config.js
module.exports = {
  presets: [
    [&quot;@babel/preset-react&quot;, {
      runtime: &quot;classic&quot;,
      pragma: &quot;MyReact.createElement&quot;,     // (커스텀 라이브러리일 경우)
      pragmaFrag: &quot;MyReact.Fragment&quot;,
    }]
  ]
}

</code></pre>
</li>
<li>
<p><strong>오토매틱 (TypeScript / Vite)</strong></p>
<pre><code>// tsconfig.json
{
  &quot;compilerOptions&quot;: {
    &quot;jsx&quot;: &quot;react-jsx&quot;,                  // automatic runtime
    &quot;jsxImportSource&quot;: &quot;my-react-lib&quot;    // 커스텀 JSX 런타임 소스
  }
}

</code></pre>
<pre><code>// vite.config.ts
import { defineConfig } from &quot;vite&quot;;
export default defineConfig({
  esbuild: {
    jsxFactory: &quot;__jsx&quot;,                 // 직접 설정 가능 (esbuild)
    jsxFragment: &quot;__Fragment&quot;,
  }
});

</code></pre>
</li>
</ul>
</li>
</ol>
<hr>
<h2>2. 언제 무엇을 선택할까?</h2>
<ul>
<li><strong>클래식 런타임</strong>
<ul>
<li>이미 방대한 코드베이스가 있고, React import 관습에 익숙하다면</li>
<li>React 16 이하 호환이 필요하거나, 별도 빌드 설정 변경이 어렵다면</li>
</ul>
</li>
<li><strong>오토매틱 런타임</strong>
<ul>
<li>신규 프로젝트이며, 파일마다 <code>import React</code>가 번거롭다면</li>
<li>트리 쉐이킹을 최대한 살리고 번들을 경량화하고 싶다면</li>
<li>커스텀 React-like 라이브러리를 만들 때, 자동으로 <code>createElement</code>(혹은 <code>jsx</code>)를 import 하도록 구성하고 싶다면</li>
</ul>
</li>
</ul>
<hr>
<h2>3. 결론</h2>
<blockquote>
<p>클래식은 “기존 방식”의 직관성과 호환성을 제공하지만, 각 파일에 import React가 반드시 필요하고 번들에 불필요한 네임스페이스가 포함될 수 있습니다.</p>
<p><strong>오토매틱</strong>은 “모던 방식”으로, 컴파일러가 자동으로 필요한 함수만 import 하므로 코드가 깔끔해지고 번들이 가벼워집니다. 다만 초기 설정이 조금 더 필요하며, React 17 이상 환경에서만 동작한다는 점을 유의하세요.</p>
</blockquote>
<!-- notionvc: 8843953f-1c2d-4724-95d5-b969e2130195 --><!--EndFragment-->
</body>
</html>