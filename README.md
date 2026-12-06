<div align="center">

<img src="public/mosquito.png" alt="모기 예보 아이콘" width="96">

# 모기 예보 (skala-vue)

**기온·습도·바람으로 모기활동지수를 계산해 4단계로 알려 주는 Vue 3 웹 서비스**

SKALA Vue 실습 저장소 · 단원별 실습 9단원과 종합과제 「모기 예보」

<img alt="Vue 3.5" src="https://img.shields.io/badge/Vue-3.5-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white">
<img alt="Vue Router 5" src="https://img.shields.io/badge/Vue%20Router-5.0-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white">
<img alt="Pinia 3" src="https://img.shields.io/badge/Pinia-3.0-FFD859?style=flat-square">
<img alt="Element Plus 2" src="https://img.shields.io/badge/Element%20Plus-2.14-409EFF?style=flat-square">
<img alt="Vite 8" src="https://img.shields.io/badge/Vite-8.0-646CFF?style=flat-square&logo=vite&logoColor=white">
<img alt="Vercel" src="https://img.shields.io/badge/배포-Vercel-111113?style=flat-square&logo=vercel&logoColor=white">

[소개](#소개) · [동작 방식](#동작-방식) · [주요 기능](#주요-기능) · [지수 산출 규칙](#지수-산출-규칙) · [시스템 구성](#시스템-구성) · [저장소 구조](#저장소-구조) · [시작하기](#시작하기) · [단원별 실습](#단원별-실습) · [개발 과정](#개발-과정) · [개발 타임라인](#개발-타임라인)

</div>

## 소개

날씨 앱은 기온과 아이콘을 보여 주는 데서 끝난다. 모기 예보는 같은 관측값으로 「오늘 이 지역에 모기가 얼마나 활동하는가」와 「그래서 무엇을 해야 하는가」까지 답한다. 기온·습도·바람 세 값으로 100점 만점의 **모기활동지수**를 내고, 서울시 모기예보제와 같은 4단계(쾌적·관심·주의·불쾌)로 나눠 행동 안내를 붙인다.

- 배포 주소: <https://skala-vue-mauve-seven.vercel.app/>
- 점수 산출 근거(서울시 모기예보제의 단계 구분과 산출식 형태, 곤충학 자료)는 첫 화면인 소개 화면에서 밝힌다.

> [!NOTE]
> SKALA Vue 과정의 실습 저장소다. 지수는 이 앱이 직접 정한 규칙으로 계산한 값이며 공식 모기예보 값이 아니다. 서울시 모기예보 데이터는 하루 세 값(수변부·주거지·공원)뿐이고 지역 구분이 없어서, 전국 도시를 같은 기준으로 비교하려고 산출식의 형태와 단계 기준만 가져왔다. 일 강수량은 아직 반영하지 않는다.

## 동작 방식

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/flow-dark.png">
  <img src="docs/images/flow.png" alt="흐름도. 도시 목록마다 OpenWeatherMap의 날씨·대기질·예보를 동시에 부르고, 실패하면 화면에 데이터가 없을 때만 대체 데이터를 쓴다. 응답을 정리해 기온·습도·바람으로 100점 지수를 내고 4단계로 판정해 화면에 보인다. 상세 화면은 일출·일몰을 더 받아 오늘 조심할 시간을 보인다" width="100%">
</picture>

- **동시 호출**: 도시마다 `/weather`, `/air_pollution`, `/forecast` 세 개를 한꺼번에 부른다. 호출과 응답 가공은 `src/api/weatherApi.js` 한 파일에 모았고, 화면은 OpenWeatherMap의 응답 구조를 모른다.
- **응답 정리**: 한글 설명 문구는 표기가 제각각이라 날씨 코드로 맑음·구름·흐림·비·눈 다섯 가지로 나눈다. 원문은 상세 화면에 함께 보인다. 3시간 간격 예보는 도시 시간대를 더해 현지 날짜로 묶은 뒤, 기온은 그날 최고값, 나머지는 정오에 가장 가까운 값으로 하루 한 줄로 줄인다.
- **대체 데이터**: 키가 없거나 호출이 실패하면 안내 문구를 만들고, 화면에 아무 데이터도 없을 때만 `src/data/weatherMock.js`의 다섯 도시를 채운다. 이미 데이터가 있으면 유지하고 상단 띠로만 알린다.
- **오늘 조심할 시간**: 상세 화면에서만 sunrise-sunset.org(키 없음)를 불러, 일몰 직후 2시간과 일출 직전 1시간을 24시간 막대에 표시한다(`activeHours.js`). 실패하면 그 카드만 빠진다.

## 주요 기능

| 경로 | 화면 | 하는 일 |
| --- | --- | --- |
| `/` | 서비스 소개 | 첫 화면. 모기 매개 감염병, 예방 수칙, 점수 산출 방식과 근거 |
| `/dashboard` | 대시보드 | 도시별 지수 카드 비교, 검색·도시 추가, 정렬·즐겨찾기, 주간 예보, 대기질 |
| `/mosquito` | 도시 랭킹 | 전체 도시를 점수순으로 세우고 항목별 근거를 나란히 비교 |
| `/weather/:cityId` | 지역 상세 | 한 도시의 점수 근거와 관측값, 오늘 조심할 시간대 |
| 그 외 | 페이지 없음 | 정의되지 않은 경로. 이전 주소 `/about`은 `/`로 보낸다 |

- 카드를 누르면 그 자리에서 펼쳐져 기온·습도·바람이 각각 몇 점을 냈는지 보인다. 상세보기 버튼은 상세 화면으로 간다.
- 주간 예보는 예보 응답에 든 습도·풍속으로 추가 호출 없이 5일치 지수를 매기고, 가장 심한 날을 한 줄로 알린다.
- 섭씨/화씨 전환, 5분 주기 자동 갱신이 있다. 추가한 도시, 온도 단위, 즐겨찾기는 `localStorage`에 남는다.

| 값 | 저장 키 | 저장 주체 |
| --- | --- | --- |
| 사용자가 추가한 도시 | `skala-vue:added-cities` | `weatherStore` |
| 섭씨/화씨 설정 | `skala-vue:temp-unit` | `configStore` |
| 즐겨찾기 | `skala-vue:favorite-cities` | `WeatherHomeView` |

## 지수 산출 규칙

산출식은 `src/components/exercise/mosquitoScore.js`에 있다.

| 항목 | 배점 | 기준 |
| --- | --- | --- |
| 기온 | 50 | 28도가 꼭짓점. 추운 쪽은 13도, 더운 쪽은 7도 폭으로 멀어질수록 제곱으로 줄어든다 |
| 습도 | 30 | 35%에서 0점, 60%까지 18점, 100%까지 12점을 더한다(60%를 경계로 기울기가 다르다) |
| 바람 | 20 | 관측 풍속에 0.6을 곱한 값 기준(관측은 지상 10m, 모기는 사람 키 높이). 0.3m/s 이하 만점, 2.2m/s에서 0점 |

추운 날 습도와 바람만으로 점수가 오르지 않도록 총점에 상한 `5 + 기온 점수 × 1.9`를 둔다.

| 단계 | 점수 | 안내 |
| --- | --- | --- |
| 1 쾌적 | 0 – 25 | 특별히 대비하지 않아도 괜찮습니다 |
| 2 관심 | 26 – 50 | 창문 방충망에 틈이 없는지 확인하세요 |
| 3 주의 | 51 – 75 | 외출할 때 기피제를 챙기세요 |
| 4 불쾌 | 76 – 100 | 야외 활동을 줄이고 긴 옷을 입으세요 |

> [!NOTE]
> 바람은 서울시 지수에 없는 항목으로, 곤충학 자료를 근거로 더했다. 서울시 모기예보제는 5월 1일부터 10월 31일까지만 측정하므로 겨울에는 지수의 의미가 크지 않다.

## 시스템 구성

| 영역 | 기술 |
| --- | --- |
| 화면 | Vue 3.5(Composition API, `<script setup>`), Vue Router 5, Pinia 3, Element Plus 2.14 |
| 호출 | Axios 1.19. OpenWeatherMap(`/data/2.5/weather`, `/air_pollution`, `/forecast`, `/geo/1.0/direct`), sunrise-sunset.org |
| 빌드·도구 | Vite 8, ESLint 10, oxlint 1.60, Prettier 3.8, Node `^20.19.0 \|\| >=22.12.0` |
| 배포 | Vercel 정적 호스팅. `vercel.json`과 `public/_redirects`가 모든 경로를 `index.html`로 돌려 새로고침 404를 막는다 |

- 첫 화면(`/`)만 정적으로 불러오고 나머지 화면은 지연 로딩한다.
- 잘못된 도시 코드는 라우터의 `beforeEnter`와 화면의 `onBeforeRouteUpdate` 두 곳에서 막는다.
- 화면 사이에 공유하는 도시 데이터는 `weatherStore`가 맡는다. `ensureLoaded`는 이미 받은 데이터가 있으면 호출을 건너뛴다.
- 기본 도시는 서울·대전·광주·부산·제주 다섯 곳이라 갱신 한 번에 15회 호출한다. 나머지 도시는 검색으로 더한다.

## 저장소 구조

| 경로 | 무엇 |
| --- | --- |
| `src/api/` | `weatherApi.js`(OpenWeatherMap 호출·가공), `sunApi.js`(일출·일몰) |
| `src/components/exercise/` | 종합과제 화면 부품과 산출 규칙(`mosquitoScore.js`, `activeHours.js`, `weatherIcons.js`) |
| `src/components/practices/` | 단원별 실습 컴포넌트(`basic/`, `composition/`, `component/`, `library/`) |
| `src/data/` | 도시 목록(`cities.js`), 대체 데이터(`weatherMock.js`) |
| `src/stores/` | `weatherStore`, `configStore`, 실습용 `counter` |
| `src/router/` | 라우트 정의 |
| `src/views/` | 소개·대시보드·랭킹·상세·404 화면과 실습 화면(`PracticeView.vue`) |
| `src/App.vue.exercise`, `src/App.vue.practice` | 종합과제 화면과 실습 화면을 바꿔 끼우는 `App.vue` 보관본 |
| `public/` | 아이콘, 정적 호스팅용 `_redirects` |

## 시작하기

Node `^20.19.0` 또는 `>=22.12.0`이 필요하다(`package.json`의 `engines`).

```bash
git clone https://github.com/SangMyeong5426/skala-vue.git
cd skala-vue
npm ci
cp .env.example .env.local   # VITE_OPENWEATHER_API_KEY 값만 채운다
npm run dev
```

- 필요한 키는 OpenWeatherMap 키 하나(`VITE_OPENWEATHER_API_KEY`)다. sunrise-sunset.org는 키가 없다. `.env.local`은 `.gitignore`로 올라가지 않는다.
- 키가 없으면 화면 상단에 안내가 뜨고 대체 데이터 다섯 도시로 그린다.
- 개발 서버는 Vite 기본 주소 <http://localhost:5173>에서 연다.

> [!TIP]
> 지금 `src/App.vue`는 종합과제 화면이다. 단원별 실습 화면을 보려면 `cp src/App.vue.practice src/App.vue`, 되돌리려면 `cp src/App.vue.exercise src/App.vue`를 쓴다. 보관본은 확장자가 `.vue`가 아니라 빌드와 ESLint 검사에서 빠진다.

### 검증 명령

시험 코드는 없다. 아래 명령으로 빌드와 코드 규칙을 확인한다.

| 명령 | 무엇을 확인하나 |
| --- | --- |
| `npm run build` | Vite 프로덕션 빌드가 끝나는지(결과는 `dist/`) |
| `npm run lint` | oxlint와 ESLint 규칙(`--fix`로 고칠 수 있는 것은 고친다) |
| `npm run format` | Prettier로 `src/` 정리 |
| `npm run preview` | 빌드 결과를 로컬에서 띄워 본다 |

## 단원별 실습

`src/views/PracticeView.vue`가 실습 컴포넌트를 단원 순서로 한 화면에 모은다. 자료의 Code Challenge(p.144 Composition API, p.155 Lifecycle Hook, p.172 Props & Emits, p.177 Component Slot)도 여기에 있다.

| 단원 | 컴포넌트 |
| --- | --- |
| 1. 학습환경구성 | `SampleOne`, `SampleTwo` |
| 2. Vue Directive | `VueHtml`, `VueHtmlXss`, `VueText`, `VueBind`, `VueBindClass`, `VueBindStyle`, `VueBindShorthand`, `VueIf`, `VueShow`, `VueFor`, `VuePre`, `VueCloak`, `VueOnce`, `VueMemo` |
| 3. Vue Event Handling | `EventBasic`, `EventObject`, `EventModifier` |
| 4. Vue Form Handling | `ModelBasic`, `ModelForm`, `ModelModifier` |
| 5. Vue Style Handling | `StyleScoped` |
| 6. Composition API | `ComputedBasic`, `WatchersBasic`, `WatchersMulti`, `WatchersDeep`, `WatchersReactive`, `WatchersWatchEffect` |
| 7. Vue Components | `LifecycleParent`, `PropsEmitsParent`, `SlotDefaultParent`, `SlotNamedParent`, `SlotScopedParent` |
| 8. Vue Library (Store) | `StoreCounter` |
| 9. Axios | `AxiosWeather`, `AxiosJson` |

`AxiosWeather`는 자료 원본처럼 키를 소스에 적지 않고 `VITE_OPENWEATHER_API_KEY`에서 읽는다.

## 개발 과정

종합과제는 날씨 카드 화면 하나(Hands on 1 · 2)에서 시작해 단원마다 구조를 바꾸며 모기 예보가 됐다.

| 단계 | 바꾼 것 |
| --- | --- |
| 1. 기본 날씨 화면 | `v-for` 카드, 로딩·검색 결과 없음·즐겨찾기 없음을 다른 안내로 분기, 한글 조합 중에도 반응하도록 `:value` + `@input` 검색 |
| 2. Composition API | 필터 → 즐겨찾기 → 정렬 → 집계를 `computed` 4단계로. 저장 같은 부수 효과만 `watch` |
| 3. 컴포넌트 분리 | 슬롯 카드 껍데기(`BaseDashboardCard`), 카드 선택과 상세 이동을 두 이벤트로 분리, 점수 계산을 순수 함수 모듈로 |
| 4. Vue Router | 다섯 화면, 동적 경로, 지연 로딩, 첫 화면을 소개로, 돌아가기는 `router.back()` |
| 5. Pinia | 화면 사이 데이터 공유, `ensureLoaded`로 중복 호출 제거, 실패해도 있던 데이터 유지 |
| 6. 실제 API | 세 엔드포인트 동시 호출, 날씨 코드로 정리, 예보를 하루 단위로, 일출·일몰 제공자 추가 |
| 7. UI 라이브러리 | 선택·스위치·버튼·로딩·빈 목록은 Element Plus, 지수 카드·게이지·등급 배지는 직접. 색은 등급 4단계에만 |

만들면서 겪은 문제와 해결은 이렇다.

| 문제 | 원인과 해결 |
| --- | --- |
| 본문이 화면 왼쪽 절반에만 그려졌다 | 스캐폴드의 `main.css`가 1024px 이상에서 `#app`을 두 칸 그리드로 만든다. `exercise.css`에서 되돌렸다 |
| 검색 결과 목록이 아래 카드에 가려졌다 | 카드의 `backdrop-filter`가 새 쌓임 맥락을 만든다. 검색 카드에 `position: relative`와 `z-index`를 줬다 |
| 기온 18도를 경계로 점수가 47점 튀었다 | 고정 상한이 계단이었다. 상한을 기온 점수를 따라가는 값으로 바꿔 차이를 3점으로 줄였다 |
| 대부분의 도시가 습도 만점을 받았다 | 한 구간 직선이었다. 60%를 경계로 두 구간으로 나눴다 |
| 바람 설명과 점수가 어긋났다 | 설명을 풍속으로 골랐다. 산출된 점수로 고르게 바꿨다 |
| 예보 날짜가 하루씩 밀렸다 | 응답 시각이 UTC다. 도시 시간대를 더해 현지 날짜로 묶었다 |
| 갱신 한 번에 API를 51번 불렀다 | 기본 도시 17곳 × 3개. 권역이 겹치지 않는 다섯 곳으로 줄여 15회로 낮췄다 |
| 저장소를 못 쓰는 환경에서 화면이 멈췄다 | `localStorage` 예외. 저장과 복원을 `try` / `catch`로 감쌌다 |
| 배포 후 첫 화면 외 주소가 404였다 | 정적 호스팅이 경로를 모른다. `vercel.json`과 `_redirects`로 `index.html`에 돌렸다 |

참고한 자료: 서울시 모기예보제(단계 구분, 경계값, 산출식 형태), 모기 활동과 기온·습도·풍속, 박모성 활동 시간대에 관한 곤충학 자료, OpenWeatherMap API 문서, sunrise-sunset.org API 문서.

## 개발 타임라인

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/timeline-dark.png">
  <img src="docs/images/timeline.png" alt="개발 타임라인 gantt. 8/19부터 8/23까지 단원별 실습 10건, 종합과제·모기 예보 15건, 설정·배포 13건, 문서 27건의 커밋. 전체 커밋 36건" width="100%">
</picture>

- main 브랜치의 git 기록으로 그렸다(2026-08-23 22:28, 커밋 `83b386d` 기준). 커밋은 모두 36건이고 모두 박상명이 썼다.
- 레인은 커밋이 바꾼 파일로 나눴다. `src/components/practices/`와 `PracticeView.vue`는 단원별 실습, 그 밖의 `src/`는 종합과제·모기 예보, `README.md`는 문서, 나머지(`package.json`, `App.vue` 전환, `vercel.json` 등)는 설정·배포다. 한 커밋이 여러 레인에 걸리면 레인마다 센다.
- 막대는 그 레인의 첫 커밋부터 마지막 커밋까지이고, 눈금 하나가 커밋 한 건이다. 커밋이 없는 8/21~22는 축에서 뺐다.
