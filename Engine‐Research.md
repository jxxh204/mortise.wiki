# Mortise 엔진 사전조사

조사일: 2026-10-25. 공식 문서와 일부 공식 저장소 소스를 조사했다. 벤치마크나 실제 통합 실험은 수행하지 않았다. 아래의 Mortise 제안은 조사 결과에 대한 설계적 해석이며 확정 사양이 아니다.

## 조사 결론

Mortise와 부분적으로 겹치는 선행 사례는 분명히 존재한다. Next.js App Router와 SvelteKit은 파일 구조를 실행 가능한 화면 구조로 바꾼다. Nuxt는 폴더 규칙으로 import를 자동 생성하며, Umi는 Model 파일 경로를 상태 접근 이름으로 연결한다. Angular는 계층형 의존성 주입으로 인스턴스 범위를 관리한다. FSD·Steiger와 Nx는 아키텍처 경계를 검사한다.

이들을 조합해 보면 Mortise의 후보 정체성은 **파일 구조를 도메인 소속·허용된 의존성·런타임 조립 정의로 변환하는 프레임워크**다.

이번에 확인한 사례에서는 이 세 가지를 Mortise의 제안과 동일한 규칙으로 묶은 제품을 확인하지 못했다. 이것이 동일한 제품의 부재나 최초성을 증명하지는 않는다. 현재 Mortise의 명세도 확정 전이므로 동일성 판정은 잠정적이다.

## 먼저 구분할 세 엔진

| 엔진의 종류 | 해결하는 문제 | 입력과 출력 |
|---|---|---|
| 렌더링 엔진 | 화면을 어떻게 만들고 갱신할까? | UI 선언 → DOM 또는 HTML |
| 반응성 엔진 | 상태 변경이 어떤 계산과 화면에 영향을 줄까? | 상태 읽기·변경 → 구독 갱신 |
| 구조·조립 엔진 | 어떤 요소가 어디에 속하고 무엇을 사용할까? | 파일·폴더·계약 → 의존성 검사와 조립 코드 |

React·Vue·Svelte를 조사할 때는 앞의 두 축을, Mortise의 핵심을 평가할 때는 마지막 축을 중심으로 봐야 한다. 렌더러를 새로 만드는 일과 도메인 프레임워크를 만드는 일은 서로 다른 범위다.

## React: 상태에서 화면을 계산하는 런타임

```text
JSX/TSX 변환 → JavaScript
상태 업데이트 → 렌더 예약 → 컴포넌트 실행 → 변경 계산 → DOM 커밋
```

공식 문서는 화면 갱신을 trigger·render·commit으로 구분한다. 렌더는 컴포넌트를 호출해 화면을 계산하는 단계이며 DOM 수정과 동일하지 않다. 일반적인 클라이언트 렌더링에서는 React 런타임이 갱신을 조정한다. [Render and Commit](https://react.dev/learn/render-and-commit)

React Compiler도 존재한다. 빌드 시 컴포넌트와 계산에 메모이제이션 최적화를 적용하므로 React를 단순히 컴파일 없는 프레임워크로 설명하면 부정확하다. 이 컴파일러의 목적은 업무 도메인이나 폴더 경계를 정의하는 것이 아니다. [React Compiler](https://react.dev/learn/react-compiler/introduction)

Mortise가 React를 활용한다면 도메인 저장소와 React 구독을 연결하는 지점이 필요하다. 외부 저장소용 `useSyncExternalStore`는 그 후보이며 서버 스냅샷과 안정적인 구독·스냅샷 규칙을 따라야 한다. [외부 저장소 구독](https://react.dev/reference/react/useSyncExternalStore)

**해석:** React 렌더러를 재구현하기보다 도메인 실행과 연결을 Mortise가 담당하는 첫 버전이 검증 범위를 줄인다.

## Vue: 컴파일러가 런타임의 일을 줄이는 구조

```text
템플릿 → 렌더 함수와 최적화 정보
반응형 값 변경 → 관련 effect 갱신 → VNode 생성 → 필요한 DOM 패치
```

일반적인 Virtual DOM 경로에서 Vue는 템플릿을 분석해 정적인 부분과 동적인 부분을 구별한다. patch flag 같은 정보를 생성해 런타임이 검사할 범위를 줄이는 Compiler-Informed Virtual DOM 구조다. 템플릿 컴파일은 빌드 시 수행할 수 있고 런타임 컴파일 방식도 있다. [Rendering Mechanism](https://vuejs.org/guide/extras/rendering-mechanism)

반응성은 실행 중 상태 접근을 추적한다. Vue 3의 반응형 객체에는 Proxy가, ref에는 getter/setter 방식이 사용된다. 이 상태 추적과 템플릿 컴파일은 서로 협력하지만 같은 기능은 아니다. [Reactivity in Depth](https://vuejs.org/guide/extras/reactivity-in-depth)

**해석:** Mortise도 빌드 때 도메인과 연결을 분석해두고, 런타임에는 이미 계산된 정의를 넘길 수 있다. DOM 최적화 기법 자체보다 컴파일러와 런타임의 역할 분담이 참고점이다.

## Svelte: 소스를 실행 코드로 변환하는 컴파일러 중심 구조

```text
.svelte 소스 → 파싱 → 분석 → 변환 → JavaScript/CSS
생성 코드 + 반응성 런타임 → 관련 계산과 DOM 갱신
```

`svelte/compiler`의 `compile`은 컴포넌트 소스를 JavaScript 모듈로 바꾼다. 공식 소스 진입점에서도 parse·analyze·transform 단계가 확인된다. [컴파일러 API](https://svelte.dev/docs/svelte/svelte-compiler), [공식 소스](https://github.com/sveltejs/svelte/blob/main/packages/svelte/src/compiler/index.js)

Svelte 5의 runes는 컴파일러가 이해하는 반응성 선언이다. `$derived`는 실행 중 읽는 값에서 의존성을 추적하고, 변경된 파생 값은 필요할 때 다시 계산된다. 따라서 “컴파일 때 모든 연결을 알아내고 런타임은 없다”는 설명은 맞지 않는다. [파생 상태와 의존성](https://svelte.dev/docs/svelte/$derived)

**해석:** Mortise가 새 문법 없이 `.model.ts` 등의 의미를 분석하고 연결 코드를 생성하는 접근도 가능하다. 다만 도메인 AST 분석과 새로운 UI 템플릿 언어 구현은 별개의 선택이다.

## 세 UI 엔진 비교

| 대상 | 빌드 시 핵심 | 실행 시 핵심 | Mortise에 주는 참고점 |
|---|---|---|---|
| React | JSX/TSX 변환, 선택적으로 Compiler 최적화 | 렌더 계산과 커밋 조정 | 렌더링을 맡길 기반 |
| Vue | 템플릿 분석과 갱신 힌트 생성 | 의존성 추적과 VDOM 패치 | 분석 결과로 런타임 단순화 |
| Svelte | 컴포넌트 파싱·분석·실행 코드 생성 | 반응성 추적과 생성 코드 실행 | 소스의 의미를 실행 코드로 변환 |

표는 전체 기능 목록이 아닌 엔진의 주된 분업 비교다. 구현 경로와 컴파일 설정에 따른 차이가 있으며 성능 순위를 뜻하지 않는다.

## 가장 중요한 비교: Next.js App Router

```text
app/
├── layout.tsx
└── shop/
    ├── layout.tsx
    └── page.tsx
```

App Router는 이 구조를 루트 레이아웃 안에 shop 레이아웃과 페이지가 들어가는 화면 구조로 연결한다. 개발자가 모든 레이아웃을 직접 import하고 감싸지 않아도 파일 규칙이 조립을 담당한다. [Layouts and Pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages)

이것은 Mortise의 출발점과 매우 가깝다. 다만 도메인의 Model·Action·Service 접근 권한까지 해당 디렉터리에서 자동으로 정의하는 규칙은 아니다.

또 App Router의 모든 경계가 폴더로 정해지지는 않는다. `'use client'`는 모듈 의존성 트리에 서버·클라이언트 경계를 만든다. 렌더 트리와 import 트리가 다르다는 공식 설명은 Mortise에도 중요하다. [React의 모듈 경계 설명](https://react.dev/reference/rsc/use-client)

| 축 | App Router의 대표 규칙 | Mortise의 후보 규칙 |
|---|---|---|
| 소속 | 경로 세그먼트 | 업무 도메인 |
| 감싸기 | layout이 하위 화면을 감쌈 | domain이 UI에 실행 인스턴스를 제공 |
| 파일 역할 | page, layout, error 등 | model, action, service, component 등 |
| import 접근 권한 | 서버·클라이언트 관련 규칙 등 | 도메인 내부·공개 계약·역할별 규칙 |
| 상태 | 실제 컴포넌트와 실행 경계에 따라 결정 | 별도의 인스턴스 수명 명세 필요 |

**해석:** “App Router의 파일 규칙을 업무 도메인 조립으로 확장한다”는 설명이 Mortise를 이해하는 데 유용하다. App Router를 그대로 복제한다는 의미는 아니다.

## 다른 유사 사례

### Nuxt: 폴더 기반 자동 import

Nuxt는 components·composables·utils 등의 규칙을 통해 import를 자동화하고 타입 지원을 제공한다. 공식 소스에는 import 목록 재생성, 파일 변경 감시, 선언 파일 생성이 구현돼 있다. [Auto-imports](https://nuxt.com/docs/4.x/guide/concepts), [import 모듈 소스](https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/imports/module.ts)

**유사점:** 파일 탐색 → 사용 가능한 요소 수집 → import와 타입 생성.

**차이:** auto-import가 곧 도메인 내부 접근 제한이나 도메인별 상태 인스턴스를 의미하지는 않는다. 기능의 발견과 접근 권한을 구분해야 한다.

### Umi / Umi Max: 파일 경로에서 Model 연결

Umi Max는 `src/models`와 페이지별 Model 파일 규칙을 제공한다. 경로에서 namespace를 만들고 `useModel(namespace)`로 공유 상태와 함수를 사용한다. 예를 들어 `src/pages/pageA/model.ts`의 경로 기반 이름은 `pageA.model`이다. [데이터 흐름 공식 문서](https://umijs.org/docs/max/data-flow/)

공식 플러그인은 Model을 수집해 임시 등록 파일과 Provider 래퍼를 생성한다. 런타임은 Model hook 실행 결과를 namespace별로 저장하고 구독자에게 전달한다. [생성 코드 구현](https://github.com/umijs/umi/blob/master/packages/plugins/src/model.ts), [런타임 구현](https://github.com/umijs/umi/blob/master/packages/plugins/libs/model.tsx)

**유사점:** 폴더·파일 → Model 등록 → 자동 Provider → 상태와 동작 접근. 조사 대상 중 Mortise의 상태 연결과 특히 직접적으로 겹친다.

**차이:** 공식 문서는 이를 전역 공유 데이터 관리로 설명한다. 페이지 폴더에 Model이 있다는 사실만으로 해당 페이지 밖에서의 접근이 금지되거나 페이지 인스턴스별 상태가 생성되는 것은 아니다. Mortise가 이런 제약을 제공한다면 차별점을 명세로 보여줘야 한다.

### Angular: 계층형 의존성 주입

Angular는 컴포넌트 또는 환경의 injector 계층에서 Service를 찾는다. 컴포넌트 수준 provider를 사용하면 각 컴포넌트 인스턴스에 별도의 Service를 제공할 수 있다. [Hierarchical Injectors](https://angular.dev/guide/di/hierarchical-dependency-injection)

**유사점:** 상위 경계가 하위 UI에 기능을 제공하고, 인스턴스 범위를 관리한다.

**차이:** 이 범위는 provider와 실행 중의 논리적 트리로 정해진다. 소스 폴더의 포함 관계 자체가 injector 계층은 아니다.

### SvelteKit: 파일 기반 경로와 중첩 레이아웃

SvelteKit은 `src/routes`와 `+page`, `+layout` 파일로 경로와 화면을 연결한다. 해당 파일의 역할이 파일명에 담긴다는 점에서 유사하다. [Routing](https://svelte.dev/docs/kit/routing)

상태 관리 문서는 서버의 공유 변수에 사용자 상태를 저장하지 않도록 설명하며 context를 통한 상태 전달도 다룬다. 정적 파일 구조와 사용자별 실행 상태는 구분해야 한다. [State Management](https://svelte.dev/docs/kit/state-management)

### FSD + Steiger: 폴더에 담긴 아키텍처 규칙

Feature-Sliced Design은 레이어와 업무별 slice를 두고 import 방향과 public API를 정의한다. Steiger는 파일 구조와 아키텍처를 검사하는 도구다. [레이어와 import 규칙](https://feature-sliced.design/docs/reference), [Steiger](https://github.com/feature-sliced/steiger/)

**유사점:** 폴더의 의미로 접근 관계를 제한한다.

**차이:** 구조 규약과 검사는 도메인 상태 생성·Action 실행 엔진과는 다른 책임이다.

### Nx: 의존성 경계 검사

Nx는 프로젝트 태그와 의존성 제약을 이용해 허용되지 않은 참조를 검사한다. [Enforce Module Boundaries](https://nx.dev/docs/features/enforce-module-boundaries)

**유사점:** 선언한 구조를 검사 가능한 의존성 정책으로 만든다.

**차이:** 기본 비교 단위가 프로젝트이고 태그 정책을 사용한다. Mortise가 목표로 하는 폴더별 도메인 조립과 UI 바인딩 전체를 제공하는 것은 아니다.

### Awilix: 파일 자동 등록과 DI 수명

Awilix는 `loadModules`로 파일을 등록하며 transient·scoped·singleton 수명을 제공한다. 다만 브라우저 빌드에서 파일 자동 로딩은 지원하지 않는다고 명시한다. [공식 저장소](https://github.com/jeffijoe/awilix)

**유사점:** 파일에서 기능을 발견하고 의존성을 조립한다.

**차이:** 범용 DI 컨테이너이며 UI 도메인 구조와 반응성까지 정의하지 않는다. Mortise는 파일 탐색을 빌드 도구에서 수행하고 런타임에는 생성된 등록 정보를 전달하는 방향을 검토할 수 있다.

## 유사성 요약

| 사례 | 직접 겹치는 지점 | Mortise에서 추가로 검증할 지점 |
|---|---|---|
| App Router / SvelteKit | 파일 구조 → 화면 조립 | 도메인과 상태·Action의 연결 |
| Nuxt | 폴더 → 자동 import와 타입 | 도메인별 가시성 제한 |
| Umi Model | 파일 → 상태·함수 등록과 공유 | 지역성, 역할 분리, 다중 인스턴스 |
| Angular | 계층별 기능 제공과 인스턴스 | 소스 폴더에서 실행 경계 생성 |
| FSD / Steiger | 폴더 → 구조·import 정책 | 코드 생성과 런타임 조립 |
| Nx | 의존성 정책 검사 | 더 작은 도메인 단위의 통합 |
| Awilix | 자동 등록과 수명 관리 | 브라우저용 생성 코드와 UI 구독 |

이 표는 각 사례의 대표 기능 비교다. 다른 도구와 플러그인을 결합하면 유사 범위를 넓힐 수 있으므로, 개별 제품에 없는 기능이라는 이유만으로 구현 불가능하거나 경쟁 대안이 없다고 판단해서는 안 된다.

## Mortise의 엔진 형태에 대한 잠정 제안

```text
폴더·파일 + 명시적인 계약
          ↓
탐색 / TS 분석 / 모듈 경로 해석
          ↓
도메인 정의 + 허용된 의존성 그래프
          ↓
경계 검사 + 타입·등록·조립 코드 생성
          ↓
도메인 런타임: 인스턴스 / 상태 / Action / Service
          ↓
UI 어댑터 → 기존 UI 렌더러
```

빌드 도구 플러그인은 탐색과 생성 단계의 진입점이고, 런타임은 이미 만들어진 정의를 실행하는 작은 라이브러리로 둔다. 상태 변경 의미나 원격 작업의 성공 여부를 폴더 이름으로 추측하지 않는다.

특히 다음 세 구조를 각각 보관해야 한다.

1. **도메인 트리:** 소스가 어느 경계에 속하는가?
2. **의존성 그래프:** 실제로 어떤 코드를 참조하는가?
3. **인스턴스 트리:** 실행 중 상태와 자원은 누가 소유하는가?

도메인 트리를 이용해 의존성과 생성 코드를 제한할 수는 있지만, 세 구조가 항상 같다고 가정하면 공유 UI·중복 렌더·포털·서버 렌더링에서 문제가 생긴다.

## 구현 전에 검증할 질문

- 폴더를 옮기는 것만으로 바뀌는 의미는 정확히 무엇인가?
- 공용 UI는 여러 도메인에 어떤 계약으로 연결되는가?
- 상위 도메인 접근은 자동 상속인가, 명시적인 의존성인가?
- 하나의 도메인을 화면 두 곳에서 쓰면 상태는 몇 개 생기는가?
- 공개 Action과 내부 Model 변경 권한을 어떻게 분리하는가?
- 일반 import, re-export, 동적 import로 규칙을 우회할 수 있는가?
- 사용자별 서버 상태와 브라우저 상태의 경계는 어디인가?
- 생성된 연결과 실제 인스턴스를 개발자가 어떻게 추적하는가?

첫 비교 실험은 동일한 장바구니 예제를 일반 React, App Router의 Provider 구성, Umi Model, Mortise 최소 프로토타입으로 작성하는 방식이 유용하다. 코드량 외에도 잘못된 접근 탐지, 상태 격리, 파일 이동의 예측 가능성, 디버깅 시간을 비교해야 한다. 이 실험은 아직 수행하지 않았다.
