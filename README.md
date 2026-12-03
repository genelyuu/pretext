# Pretext: 브라우저 엔진 규칙의 이식에 기반한 DOM 비의존 텍스트 측정과 줄 분할

*Pretext contributors* · `@chenglou/pretext` · MIT License

> 설계 근거와 실측 자료의 1차 출처는 [RESEARCH.md](RESEARCH.md)이다. 수식은 GitHub의 LaTeX 렌더링을 전제로 한다.

---

## 초록

웹 애플리케이션이 텍스트 상자의 높이를 얻는 표준 수단인 DOM 측정은 스타일 재계산과 레이아웃(리플로)을 강제하며, 수천 개의 텍스트를 다루는 가상화 목록에서 지배적 비용이 된다. 본 문서는 이 측정을 DOM 밖에서 수행하는 라이브러리 Pretext의 설계를 기술한다. Pretext는 텍스트 배치를 텍스트당 1회 수행하는 **준비 사상** $`\mathcal{P}`$와 너비마다 반복하는 **배치 사상** $`\Lambda`$로 분해한다. $`\mathcal{P}`$는 세 브라우저 엔진(Blink, WebKit, Gecko)의 줄바꿈 기회 탐색을 각 엔진이 배포하는 데이터 테이블과 함께 이식하여 텍스트를 세그먼트로 나누고, Canvas `measureText`로 얻은 세그먼트 너비에 엔진별 보정을 가한다. $`\Lambda`$는 그 결과 위에서 첫 맞춤(first-fit) 탐욕 분할을 순수 산술로 수행한다. 목표는 근사가 아니라 브라우저가 실제로 그리는 줄과의 일치이며, 이는 고정된 브라우저 빌드에서 기록한 사례 집합과의 대조로 검증된다. 본 문서는 문제를 정식화하고(§3), 아키텍처를 정의하며(§4), 측정 모델과 그 보정 항을 수식으로 기술하고(§5), 분할 알고리즘과 복잡도를 분석한 뒤(§6–7), 검증 방법론과 타당성 위협을 논한다(§8–9).

**핵심어**: 텍스트 레이아웃, 줄 분할, UAX #14, Canvas 텍스트 측정, 가상화, 브라우저 엔진

**목차**: [1 서론](#1-서론) · [2 배경](#2-배경) · [3 문제 정식화](#3-문제-정식화) · [4 아키텍처](#4-아키텍처) · [5 측정 모델](#5-측정-모델) · [6 줄 분할 알고리즘](#6-줄-분할-알고리즘) · [7 복잡도](#7-복잡도와-성능-공학) · [8 검증](#8-검증-방법론) · [9 한계](#9-적용-범위와-한계-caveats) · [10 결론](#10-결론) · [부록 A: API](#부록-a-api) · [부록 B: 라이선스](#부록-b-라이선스) · [참고 문헌](#참고-문헌)

```sh
npm install @chenglou/pretext
```

---

## 1. 서론

### 1.1 동기

브라우저에서 텍스트 상자의 높이는 그 상자를 문서에 배치한 뒤 `getBoundingClientRect()`나 `offsetHeight`로 읽는 것이 일반적이다. 이 읽기는 대기 중인 스타일 변경을 동기적으로 반영하게 하므로, 읽기와 쓰기가 교차하면 매번 레이아웃이 다시 계산된다. 그 결과 애플리케이션은 컴포넌트 경계를 넘어 읽기와 쓰기를 분리하는 배칭을 강요받는다. 가상화 목록처럼 화면에 보이지 않는 행의 높이까지 필요한 경우에는 높이를 추정하고 나중에 보정해야 하며, 이것이 스크롤 위치 흔들림과 레이아웃 시프트의 원인이 된다.

### 1.2 접근

Pretext는 줄 위치까지의 모든 계산을 애플리케이션 코드 안에서 재현하고, 글리프 래스터화만 브라우저에 맡긴다. 폰트에 관한 사실은 브라우저 자신의 폰트 엔진에 Canvas로 묻고, 줄바꿈 규칙은 각 엔진의 소스에서 이식한다. 즉 브라우저를 측정 오라클로 쓰되, DOM 레이아웃은 거치지 않는다.

### 1.3 기여

- **C1. 두 단계 분해.** 텍스트 배치를 너비와 무관한 준비 $`\mathcal{P}`$와 너비에 의존하는 배치 $`\Lambda`$로 나누고, $`\Lambda`$가 Canvas 호출, DOM 접근, 문자열 연산을 하지 않음을 불변식으로 보장한다(§4).
- **C2. 엔진 규칙의 이식.** 줄바꿈 기회를 휴리스틱이 아니라 Blink·WebKit·Gecko의 스캔과 그 데이터 테이블의 이식으로 결정하고, 엔진 간 차이를 단일 프로파일 객체 $`\pi`$에 모은다(§4.3).
- **C3. 보정된 가법 측정 모델.** 줄 너비를 독립 측정한 세그먼트 너비의 합으로 근사하고, 합이 엔진의 답과 어긋나는 지점만 명시적 보정 항으로 다룬다(§5).
- **C4. 오라클 대조 검증.** 정확도를 단위 테스트가 아니라, 고정된 실제 브라우저 빌드의 기록과의 대조로 정의하고 측정한다(§8).

---

## 2. 배경

### 2.1 줄바꿈 기회와 인라인 레이아웃

줄바꿈 기회(break opportunity)는 텍스트에서 줄이 바뀔 수 있는 위치이며, 그 기본 규칙은 Unicode 표준 부속서 UAX #14 [1]가 정의한다. CSS Text [4]는 `white-space`, `word-break`, `overflow-wrap`, `line-break` 등으로 이를 조정한다. 그러나 실제 엔진은 UAX #14를 그대로 따르지 않는다. Blink와 WebKit은 ICU [8]의 규칙 기반 반복자 위에 자체 쌍 테이블을 얹고, Gecko는 ICU4X [12]의 줄 반복자와 자체 `nsLineBreaker`를 쓴다. 따라서 "표준대로" 구현한 줄바꿈은 어느 브라우저와도 정확히 일치하지 않으며, 일치를 원하면 엔진별 규칙을 따로 재현해야 한다.

### 2.2 분할 전략: 탐욕과 최적

Knuth–Plass [15]는 문단 전체의 불량도(badness)를 최소화하는 최적 분할을 제시했다. 반면 브라우저의 기본 분할(`text-wrap: wrap`)은 각 줄에 들어가는 만큼 담는 첫 맞춤 탐욕 분할이다. Pretext의 목표는 "좋은" 줄이 아니라 브라우저의 줄이므로 탐욕 분할을 재현한다. `text-wrap: balance`, `pretty`처럼 엔진마다 달리 구현된 비탐욕 전략은 범위 밖이다.

### 2.3 Canvas 텍스트 측정

HTML Canvas의 `measureText()` [6]는 주어진 폰트 문자열로 텍스트를 셰이핑해 진행 폭(advance)을 돌려주며, 레이아웃을 유발하지 않는다. 다만 Canvas의 셰이핑은 페이지 렌더링과 몇 가지 점에서 다르다. 대표적으로 Blink의 Canvas는 CJK 문자 앞뒤에서 문자열을 끊어 따로 셰이핑하고, 소프트 하이픈을 다른 문자로 바꾼다(RESEARCH.md, *Measurement Model*). §5의 보정 항은 대부분 이 차이에서 나온다.

### 2.4 선행 작업

Pretext는 S. Markbåge의 *text-layout* [13]에서 출발한다. 그 설계 요소인 Canvas `measureText`를 이용한 셰이핑, pdf.js [14]에서 가져온 bidi, 스트리밍 줄 분할이 Pretext 아키텍처의 바탕이 되었다.

---

## 3. 문제 정식화

**정의 1 (입력).** 입력은 다음 다섯 요소로 이루어진다.

```math
x = (t,\; f,\; o,\; \lambda_{\text{lang}},\; W)
```

- $`t \in \Sigma^{*}`$: 유니코드 텍스트
- $`f`$: Canvas 폰트 문자열
- $`o = (\textit{whiteSpace}, \textit{wordBreak}, \textit{letterSpacing})`$: CSS 옵션
- $`\lambda_{\text{lang}}`$: 페이지 언어
- $`W \in \mathbb{R}_{\ge 0}`$: 콘텐츠 너비

이 가운데 $`(t, f, o, \lambda_{\text{lang}})`$는 너비와 무관한 부분이고, $`W`$만 크기 변경마다 바뀐다.

**정의 2 (그래핌과 세그먼트).** $`\gamma_\pi(t) = (g_1, \dots, g_m)`$은 엔진 $`\pi`$의 규칙에 따른 $`t`$의 그래핌 클러스터 분해이다. 세그먼트화는 텍스트를 이어 붙이면 원문 $`t`$로 돌아오는 연속 부분 문자열의 열로 나눈다.

```math
\sigma_\pi(t) = (s_1, \dots, s_n), \qquad s_1 s_2 \cdots s_n = t
```

각 세그먼트 $`s_i`$에는 종류 $`\kappa_i \in K`$가 붙는다.

```math
K = \{\texttt{text},\ \texttt{space},\ \texttt{preserved-space},\ \texttt{tab},\ \texttt{zero-width-break},\ \texttt{soft-hyphen},\ \texttt{zero-width-glue},\ \texttt{hard-break},\ \texttt{control}\}
```

**정의 3 (줄바꿈 기회).** $`B_\pi(t) \subseteq \{0, 1, \dots, n\}`$은 엔진 $`\pi`$의 스캔이 허용하는 세그먼트 경계의 집합이다. Pretext의 세그먼트는 기회와 기회 사이의 최대 단위로 정의되므로, 세그먼트 경계는 곧 줄바꿈 기회이다. 단, 공백 관련 종류는 경계에서의 동작이 종류별로 다르다(§6.2). 동남아시아 문자처럼 띄어쓰기가 없는 문자 체계에서는 단어 경계를 `Intl.Segmenter` [7]로 얻는다.

**정의 4 (측정 함수).** $`\mu_f : \Sigma^{*} \to \mathbb{R}_{\ge 0}`$는 폰트 $`f`$로 문자열을 측정한 Canvas 진행 폭이다. 세그먼트 너비 $`w_i`$는 $`\mu_f(s_i)`$에 엔진별 보정 $`\delta_\pi`$를 더한 값이다(§5).

```math
w_i = \mu_f(s_i) + \delta_\pi(s_i;\, t, f, o)
```

**정의 5 (줄 분할).** 줄 분할 $`L = (\ell_1, \dots, \ell_k)`$은 커서의 단조 증가열이다.

```math
c_0 \le c_1 \le \dots \le c_k, \qquad c_j = (\textit{segmentIndex}, \textit{graphemeIndex})
```

$`j`$번째 줄은 $`\ell_j = [c_{j-1}, c_j)`$이며, 커서는 사전식 순서를 따른다. 줄 너비 $`\omega(\ell_j)`$는 줄 끝에 매달린(hanging) 공백을 제외한 진행 폭의 합이다.

**정의 6 (오라클).** 브라우저 $`\beta`$가 입력 $`x`$를 그린 줄 분할을 $`L_\beta(x)`$라 한다.

**문제.** 어떤 브라우저 $`\beta`$든, 엔진이 $`\pi(\beta)`$인 모든 입력 $`x`$에 대해 다음 두 사상을 구성하는 것이 목표이다.

```math
\Lambda\big(\mathcal{P}(t, f, o, \lambda_{\text{lang}}),\; W\big) = L_\beta(x)
```

이때 두 제약이 붙는다. 첫째, $`\mathcal{P}`$는 DOM과 계산된 스타일을 읽지 않는다. 예외는 이모지 보정용 숨은 요소, `<html lang>`, 그리고 `OffscreenCanvas`가 없을 때 문서에 붙이지 않는 canvas 요소뿐이다. 둘째, $`\Lambda`$는 $`\mu`$를 호출하지 않는다. 문단 높이는 줄 수와 줄 높이 $`h_{\text{line}}`$의 곱이다.

```math
H(x) = |L| \cdot h_{\text{line}}
```

여기서 $`|L|`$은 줄 수이다. 리치 인라인에서는 이 식이 각 줄이 문단 줄 높이를 넘지 않을 때만 성립한다(§4.5).

**비목표.** 브라우저와 다른 "더 나은" 분할(예: [15]의 최적 분할), 글리프 단위의 위치, bidi 시각 순서, 줄 높이 계산은 문제에 포함되지 않는다.

---

## 4. 아키텍처

### 4.1 사상의 분해

준비 사상 $`\mathcal{P}`$는 분석 $`\mathcal{A}`$ 뒤에 측정 $`\mathcal{M}`$을 적용한 합성이며, 둘 다 엔진 프로파일 $`\pi`$를 매개변수로 받는다.

```math
\mathcal{P}_\pi = \mathcal{M}_{\pi, f, o} \circ \mathcal{A}_{\pi, \lambda_{\text{lang}}, o}
```

```math
\mathcal{A} : t \mapsto \big(\sigma(t),\ \kappa,\ \text{flags}\big), \qquad
\mathcal{M} : \big(\sigma, \kappa\big) \mapsto \mathcal{H}
```

준비 핸들 $`\mathcal{H}`$는 세그먼트 인덱스로 정렬된 병렬 배열의 튜플이다.

```math
\mathcal{H} = \big(\mathbf{w},\ \boldsymbol{\phi},\ \mathbf{a},\ \mathbf{e},\ \boldsymbol{\tau},\ \boldsymbol{\tau}^{\text{ovf}},\ \eta,\ \rho,\ \dots\big)
```

| 기호 | 코드 필드 | 의미 |
|---|---|---|
| $`\mathbf{w} \in \mathbb{R}^n`$ | `widths` | 세그먼트 너비 $`w_i`$ |
| $`\boldsymbol{\phi} \in \{0..255\}^n`$ | `segmentFlags` | 하위 4비트는 종류 $`\kappa_i`$, 나머지 비트는 순회기가 읽는 성질 |
| $`\mathbf{a}_i \in \mathbb{R}^{m_i}`$ | `breakableFitAdvances` | 넘치는 세그먼트를 그래핌 단위로 나눌 때의 진행 폭 |
| $`\mathbf{e}`$ | `lineStartExtras` | 세그먼트가 줄 머리에 올 때 더해지는 폭(예: Blink의 여는 괄호 압축 해제) |
| $`\boldsymbol{\tau}`$ | `lineEndTrims` | 세그먼트가 줄 끝에서 넘칠 때 줄어드는 폭(닫는 괄호의 압축) |
| $`\boldsymbol{\tau}^{\text{ovf}}`$ | `overflowLineEndTrims` | 분할 기회 없이 넘친 줄에서 그래핌 단위 재시도 시의 압축 |
| $`\eta`$ | `discretionaryHyphenWidth` | 소프트 하이픈에서 끊길 때 추가되는 하이픈 폭 |
| $`\rho`$ | `letterSpacing` | 같은 줄의 그래핌 사이 추가 간격 |

배치 사상은 핸들과 너비에서 줄 분할을 만든다. 여러 공개 API는 이 하나의 결정 절차를 공유하며, 각자 필요한 사영(projection)만 꺼낸다.

```math
\Lambda : (\mathcal{H}, W) \mapsto L
```

| 사영 | API |
|---|---|
| $`\lvert L \rvert`$ | `layout` |
| $`(\lvert L \rvert,\ \max_j \omega(\ell_j))`$ | `measureLineStats` |
| $`(\omega(\ell_j), c_{j-1}, c_j)_j`$ | `walkLineRanges`, `layoutNextLineRange` |
| 텍스트를 포함한 $`\ell_j`$ | `layoutWithLines`, `layoutNextLine`, `materializeLineRange` |

<p align="center"><img src="docs/ko/architecture.svg" alt="Pretext 아키텍처: 분석과 측정으로 준비 핸들을 만들고, 줄 순회가 그 위에서 너비마다 반복된다" width="100%"></p>

<p align="center"><sub><b>그림 1.</b> 모듈 구성과 데이터 흐름. ①–②가 준비 사상, ③이 배치 사상이며, 파란 선은 크기 변경마다 실행되는 핫 패스이다.</sub></p>

<p align="center"><img src="docs/ko/sequence-prepare-layout.svg" alt="prepare()와 layout()의 시퀀스 다이어그램" width="100%"></p>

<p align="center"><sub><b>그림 2.</b> 사상의 호출 순서. <code>prepare()</code>는 프로파일과 언어를 읽고, <code>analyzeText()</code>(<i>𝒜</i>)와 <code>measureAnalysis()</code>(<i>ℳ</i>)를 거쳐 핸들을 반환한다. Canvas는 캐시 미스 시에만 호출된다. <code>layout()</code>은 <code>countPreparedLines()</code>(<i>Λ</i>)의 산술만 수행한다.</sub></p>

### 4.2 불변식

- **(I1) 배치의 순수성.** $`\Lambda`$는 $`\mu`$(Canvas)를 호출하지 않고, 문자열을 만들지 않으며, 줄마다 객체를 할당하지 않는다. 줄 텍스트는 그것을 요구하는 API에서만 `line-text.ts`가 구체화한다.
- **(I2) API 합의.** 같은 $`(\mathcal{H}, W)`$에 대해 모든 줄 API는 줄 경계, 줄 너비, 줄 텍스트에 합의한다. 하네스는 이를 모든 사례에서 검사한다(§8.2).
- **(I3) 핸들 불변.** $`\mathcal{H}`$는 생성 후 변경되지 않는다. `setLocale()`이나 `clearCache()`는 이후의 준비에만 영향을 주며, 기존 핸들은 이전 너비와 규칙을 유지한다.
- **(I4) 숨은 입력 금지.** $`\mathcal{H}`$ 밑에서 페이지 상태가 몰래 바뀌어 결과가 달라지는 일이 없어야 한다. 매번 읽는 페이지 상태는 $`\lambda_{\text{lang}}`$ 하나뿐이다.

### 4.3 엔진 프로파일

엔진 프로파일 $`\pi`$는 엔진 간 차이를 모은 상수 레코드이다. 엔진은 사용자 에이전트의 엔진 토큰으로 판별한다(`getLayoutEngine`).

```math
\pi = \text{profile}\big(\text{engine}(\textit{userAgent})\big), \qquad \text{engine} : \textit{userAgent} \to \{\text{blink}, \text{webkit}, \text{gecko}\}
```

판별은 브랜드가 아니라 엔진 기준이다. iOS의 Chrome·Firefox·Edge는 WebKit으로, Edge는 Blink로 분류된다. 인식하지 못한 엔진은 Blink 프로파일을 받는다. 프로파일은 한 번 만들어 캐시하며, 핫 패스에서는 읽기만 한다.

| 필드 | Blink | WebKit | Gecko | 의미 |
|---|:-:|:-:|:-:|---|
| `lineBreakScan` | blink | webkit | gecko | 이식된 스캔 $`B_\pi`$ |
| `graphemeTable` | chromium | apple | gecko | 그래핌 규칙 $`\gamma_\pi`$ |
| `lineFitEpsilon` | 0.005 | 1/64 | 0.005 | 줄 맞춤 여유 $`\varepsilon_\pi`$ ¹ |
| `cutWordFit` | reshaped | prefixes | prefixes | 넘친 단어의 분할(§5.6) ² |
| `measureTextWithFollowingSpace` | | ✓ | | 공백 포함 측정(§5.3) |
| `kernsAcrossCanvasWords` | ✓ | | | Canvas 단어 간 커닝 |
| `letterSpaceDiscretionaryHyphen` | | ✓ | ✓ | 하이픈에 자간 적용 |
| `hangsSpacesPerTextFrame` | | | ✓ | 프레임별 공백 매달림 |

¹ WebKit의 값은 WebKit 자신의 레이아웃 단위이고, Blink·Gecko의 0.005는 엔진 단위에서 유도하지 않은 열린 갭이다.
² `reshaped` = `reshaped-lines`, `prefixes` = `segment-prefixes`. 그래핌 테이블의 실제 이름은 `chromium/char`, `apple/char`, `gecko/char`이다.

### 4.4 모듈 대응

| 사상 | 모듈 | 이식 출처 |
|---|---|---|
| 공개 진입점 | `src/layout.ts`, `src/rich-inline.ts` | – |
| $`\mathcal{A}`$: 공백·세그먼트·종류 | `src/analysis.ts` | CSS Text [4] |
| $`B_\pi`$: Blink·WebKit 스캔 | `src/line-breaks.ts` | ICU 78.2(Chromium 152), WebKit `safari-7625.1.29.11` = Safari 27 |
| $`B_\pi`$: Gecko 스캔 | `src/gecko-line-breaks.ts` | Firefox 156, `icu_segmenter` 2.1.2 |
| $`\gamma_\pi`$ | `src/graphemes.ts` | ICU `char.brk`, Unicode 17 |
| $`\mathcal{M}`$ | `src/prepare.ts` (`measureAnalysis`) | – |
| $`\mu`$, 캐시, $`\pi`$ | `src/measurement.ts` | – |
| CJK 문장부호 압축 | `src/han-kerning.ts` | Blink `HanKerning`, Chrome 153 |
| $`\Lambda`$ | `src/line-break.ts` | – |
| 줄 텍스트 구체화 | `src/line-text.ts` | – |
| 엔진 데이터 | `src/generated/` | 엔진 빌드에 고정, 수동 갱신 |

### 4.5 리치 인라인의 정의

리치 인라인 문단은 아이템 열 $`I = (I_1, \dots, I_r)`$이다. 각 아이템은 텍스트 아이템이거나 박스이다.

```math
I_j = (t_j,\ f_j,\ \rho_j,\ \textit{atomic}_j,\ x_j) \quad \text{또는} \quad I_j = \langle b_j \rangle
```

텍스트 아이템의 $`x_j`$는 패딩과 테두리 같은 추가 폭이고, 박스의 $`b_j`$는 줄 안 객체의 마진 박스 너비이다. Pretext는 아이템들의 텍스트를 이어 붙인 하나의 문단 $`t = t_1 t_2 \cdots t_r`$에 엔진 규칙을 적용하고, 각 세그먼트에 그것을 소유한 아이템을 기록한다. 이는 엔진 자신의 인라인 모델, 즉 한 문단의 텍스트를 여러 인라인 상자에 걸쳐 분할하는 방식을 따른 것이다. 세 가지 규칙이 추가된다.

- **원자적 아이템.** $`\textit{atomic}_j`$인 아이템(CSS `inline-block`)은 내부에서 끊기지 않는다.
- **박스.** 박스는 양쪽에 줄바꿈 기회를 갖는 폭 $`b_j`$의 단위이다.
- **추가 폭.** 여러 줄에 걸친 아이템은 각 줄 조각마다 $`x_j`$를 부담한다(`box-decoration-break: clone`).

---

## 5. 측정 모델

### 5.1 가법성 전제

**전제 A (가법성).** 한 줄의 너비는 그 줄에 놓인 세그먼트 너비의 합에, 줄 양 끝과 하이픈에 관한 보정 항을 더한 것이다.

```math
\omega(\ell) = \sum_{i \in \ell} w_i \;+\; e_{\text{first}(\ell)} \;-\; \tau_{\text{last}(\ell)} \;+\; \eta\cdot[\ell \text{ ends at a soft hyphen}] \;-\; \text{hang}(\ell)
```

- $`e_{\text{first}(\ell)}`$: 첫 세그먼트의 줄 머리 추가 폭
- $`\tau_{\text{last}(\ell)}`$: 마지막 세그먼트의 줄 끝 압축
- $`\text{hang}(\ell)`$: 줄 끝에 매달린 공백의 폭

이 전제는 세그먼트 경계를 넘는 셰이핑을 무시하므로 일반적으로는 거짓이다. 그래서 Pretext는 합이 엔진의 답과 어긋나는 경우를 하나씩 식별하여 보정 항으로 만든다(§5.2–5.6). 보정할 수 없는 경우는 *명명된 갭*으로 문서화한다([ENGINE_FOLLOWUPS.md](ENGINE_FOLLOWUPS.md)). 줄 단위 재측정, 균일 배율, 쌍 커닝 테이블, 숨은 DOM/SVG 텍스트는 대안으로 시도되었으나 기각되었다(RESEARCH.md, *Dead Ends*).

**원칙 (무허용오차).** Canvas와 페이지의 차이를 허용 오차로 흡수하지 않는다. 줄 맞춤 산술은 각 엔진의 단위에서 정확히 수행한다. WebKit의 레이아웃 단위는 $`1/64`$ px이고, Gecko의 앱 단위는 $`1/60`$ px이다. Gecko 쪽 길이는 다음과 같이 반올림한다.

```math
\mathrm{au}(v) = \frac{\mathrm{round}_{\pm}(60\,v)}{60}
```

$`\mathrm{round}_{\pm}`$는 0에서 먼 쪽으로 반올림한다. Gecko는 자간과 탭 위치를 이 단위로 계산한다.

### 5.2 이모지 보정

macOS의 Canvas는 이모지를 페이지보다 넓게 측정한다. 폰트 $`f`$마다 한 번, 기준 이모지 U+1F600의 Canvas 폭 $`\mu_f(\text{😀})`$와 페이지의 숨은 요소에서 읽은 폭 $`d_f`$를 비교하여 보정량 $`c_f`$를 정한다. $`\textit{size}(f)`$는 폰트 크기이다.

```math
c_f =
\begin{cases}
\mu_f(\text{😀}) - d_f & \text{if } \mu_f(\text{😀}) > \textit{size}(f) + 0.5 \ \text{and}\ \mu_f(\text{😀}) - d_f > 0.5 \\
0 & \text{otherwise}
\end{cases}
```

세그먼트 너비는 그 세그먼트에서 이모지 폰트가 그리는 글리프 수 $`E(s)`$만큼 보정량을 뺀 값이다.

```math
w(s) = \mu_f(s) - E(s)\, c_f
```

보정량은 폰트당 하나의 값이며 항목마다 달라지지 않는다. 이는 상수 보정이 데이터에 맞춰 조정된 땜질 규칙으로 변질되는 것을 막기 위한 제약이다.

### 5.3 공백과의 커닝(WebKit)

Safari는 바로 뒤에 U+0020이 오는 항목을 공백과 함께 측정하고, 셰이핑하지 않은 공백의 폭을 뺀다. WebKit 프로파일은 같은 방식으로 측정한다. 아래에서 $`\mathtt{SP}`$는 U+0020이다.

```math
w(s) = \mu_f(s \cdot \mathtt{SP}) - \mu_f(\mathtt{SP})
```

따라서 공백이 줄을 이어 가든 줄 끝에 매달리든, 항목은 공백과의 커닝을 유지한다.

### 5.4 자간

자간 $`\rho \neq 0`$이면 세 엔진 모두 선택적 합자(`liga`, `clig` 등)를 끈다. 따라서 그래핌 $`q`$개로 이루어진 세그먼트의 폭은 다음과 같다.

```math
w(s) = \mu_f^{\text{no-liga}}(s) + q\,\rho
```

줄 끝 그래핌 뒤의 자간은 세그먼트 너비에 포함되지 않는다. 소프트 하이픈 글리프에 자간을 적용할지는 `letterSpaceDiscretionaryHyphen`이 정한다.

### 5.5 소프트 하이픈

선택된 소프트 하이픈은 폰트가 매핑하면 U+2010으로, 아니면 `-`로 그려진다. 어느 폰트에 그 글리프를 묻는지는 엔진마다 다르다. Chrome과 Safari는 1차 폰트에만 묻고, Firefox는 U+2010을 가진 첫 폰트에 묻는다. 하이픈 주위의 텍스트를 붙여서 잰 폭이 떼어서 잰 폭보다 좁으면, 그 차이 $`\nu_i`$를 보존한다.

```math
\nu_i = \max\!\big(0,\ \mu(\text{apart}) - \mu(\text{together})\big)
```

차이가 $`\varepsilon_\pi`$를 넘을 때만 기록하며, 줄이 그 하이픈에서 끊기지 않으면 맞춤 판정에 $`\nu_i`$를 반영한다.

### 5.6 넘치는 세그먼트의 분할

`overflow-wrap: break-word`에서는 어떤 기회에서도 줄에 들어가지 않는 세그먼트를 그래핌 사이에서 나눈다. 그래핌 $`q`$개의 세그먼트 $`s`$는 각 그래핌의 진행 폭 $`\mathbf{a} = (a_1, \dots, a_q)`$을 갖는다. 진행 폭은 다음 순서로 정한다(`getSegmentFit`).

1. **단독 합.** 각 그래핌을 단독으로 잰다: $`a_g = \mu(g_g)`$. 그 합이 세그먼트 폭과 같으면, 즉 $`\sum_g a_g = w(s)`$이면 이 값을 쓴다.
2. **쌍 문맥.** 아니면 앞 그래핌을 붙여서 잰다: $`a_g = \mu(g_{g-1} g_g) - \mu(g_{g-1})`$.
3. **접두부 차분.** 쌍 문맥으로도 합이 맞지 않고 $`q \le Q_{\max} = 96`$이면, 접두부의 차분을 쓴다: $`a_g = \mu(g_1 \cdots g_g) - \mu(g_1 \cdots g_{g-1})`$.

Blink(`reshaped-lines`)는 잘린 줄의 머리를 다시 셰이핑하므로, 줄 머리 그래핌에는 단독 폭과 문맥 폭의 차이를 더한다.

```math
e_g = \mu(g_g) - a_g
```

상한 $`Q_{\max}`$는 접두부 측정이 $`O(q^2)`$ 문자의 셰이핑으로 커지는 것을 막는다(§7).

### 5.7 CJK 문장부호 압축(Blink)

Blink는 `text-spacing-trim: normal`에서 연속한 전각 여는·닫는 괄호와 마침표를 반각으로 압축한다(halt). 그러나 Canvas는 이 규칙을 한 Canvas 단어 안에서만 적용한다. 그래서 준비 단계가 세그먼트 경계와 Canvas 단어 경계를 넘는 압축을 다음 세 항으로 보충한다.

- $`e_i`$: 앞 텍스트 뒤에서 압축되었던 여는 괄호가 줄 머리에 오면 되돌려 받는 폭
- $`\tau_i`$: 닫는 괄호가 줄 끝에서만 넘칠 때 압축되어 줄어드는 폭
- $`\tau_i^{\text{ovf}}`$: 분할 기회 없이 넘친 줄을 그래핌 단위로 재시도할 때의 압축

---

## 6. 줄 분할 알고리즘

### 6.1 맞춤 술어

줄의 현재 폭을 $`\Omega`$라 하자. 세그먼트 $`i`$를 그 줄에 추가할 수 있는지는 다음 술어로 판정한다.

```math
\mathrm{fits}(\Omega, i) \iff \Omega + w_i - \tau_i \le W^{\ast}, \qquad W^{\ast} = \max(0, W) + \varepsilon_\pi
```

$`\tau_i`$를 빼는 것은 줄 끝 압축 덕분에만 들어가는 세그먼트를 허용하기 위함이다. 그런 세그먼트는 들어간 뒤 줄을 끝낸다. 전체 폭 $`w_i`$를 더하면 남는 공간이 없기 때문이다.

### 6.2 탐욕 분할

아래는 `countPreparedLines`의 단순 경로를 기호로 옮긴 것이다. 다른 경로(`walkPreparedLinesRaw`)는 하드 브레이크, 탭, 소프트 하이픈, 리치 인라인의 추가 사실을 같은 틀에서 처리한다.

```text
Algorithm 1  GreedyCount(H, W)
  W* ← max(0, W) + ε_π ;  k ← 0 ;  Ω ← 0 ;  open ← false
  for i ← 1 .. n:
      if open:
          if Ω + w_i − τ_i ≤ W*:  Ω ← Ω + w_i ; continue   ▷ 현재 줄에 담는다
          k ← k + 1 ;  Ω ← 0 ;  open ← false   ▷ 줄을 닫는다
          if κ_i = space: continue   ▷ 줄 끝 공백은 매달린다
      else if κ_i = space: continue   ▷ 줄 머리 공백은 접힌다
      s ← w_i + e_i   ▷ 줄 머리 추가 폭
      if s − τ_i ≤ W*  or  a_i = ⊥:  Ω ← Ω + s ; open ← true ; continue
      g ← 1   ▷ 넘치는 세그먼트: 그래핌 단위
      while g ≤ |a_i|:
          Ω ← Ω + e_{i,g} + a_{i,g} ;  g ← g + 1
          while g ≤ |a_i| and Ω + a_{i,g} ≤ W*:  Ω ← Ω + a_{i,g} ; g ← g + 1
          if g ≤ |a_i|:  k ← k + 1 ; Ω ← 0  else  open ← true
  return k + [open]
```

**명제 1 (첫 맞춤 동치).** 공백을 제외한 각 세그먼트가 하나의 기회 단위이고 $`w_i`$와 $`\varepsilon_\pi`$가 엔진의 값과 같다고 하자. 이때 Algorithm 1은 각 줄에 들어가는 최대의 세그먼트 접두부를 담는 첫 맞춤 분할을 만든다. 이것은 브라우저의 기본 분할(`text-wrap: wrap`)과 같은 결정 절차이다.

*근거.* 각 반복은 현재 줄에 다음 세그먼트를 더할지만 결정하며, 이미 내린 결정을 되돌리지 않는다. 넘침은 그 세그먼트에서만 판정된다. 단 하나의 기회 단위도 들어가지 않는 줄에서만 그래핌 단위의 내부 분할로 넘어가며, 이는 `overflow-wrap: break-word`의 정의와 같다. $`\square`$

### 6.3 매달림

브라우저는 줄 끝 공백이 너비에 포함되지 않은 채 줄 밖으로 넘어가게 둔다(CSS Text [4]의 매달림). Algorithm 1에서 줄이 닫힌 직후의 `space`를 건너뛰는 단계가 이를 구현한다. 줄 너비 $`\omega(\ell)`$에서 빠지는 공백 폭은 모드에 따라 다르다.

```math
\text{hang}(\ell) =
\begin{cases}
\text{줄 끝 공백 전체} & \ell \text{에서 줄이 감싸질 때 (wrap)} \\
\max\!\big(0,\ \Omega_{\text{with spaces}} - W\big) & \texttt{pre-wrap}\text{의 줄바꿈 직전 또는 텍스트 끝}
\end{cases}
```

### 6.4 커서와 범위 API

커서 $`c = (\textit{segmentIndex}, \textit{graphemeIndex})`$는 원시 문자열 오프셋이 아니라 세그먼트와 그래핌의 좌표이다. 줄 단위 순회는 커서에서 시작하는 다음 줄을 돌려주는 함수이다.

```math
\Lambda_{\text{next}}(\mathcal{H}, W, c_{j-1}) = (\omega(\ell_j),\ c_{j-1},\ c_j)
```

줄마다 다른 너비 $`W_j`$를 줄 수 있으므로, 이미지 둘레를 흐르는 텍스트 같은 가변 폭 배치가 가능하다. 줄의 문자열은 별도의 구체화 단계 $`\text{mat}(\mathcal{H}, \ell)`$에서만 만든다. 범위 API를 따로 둔 이유는 실측에 있다. 줄을 얻는 비용의 대부분이 줄 문자열의 할당과 GC였다(RESEARCH.md, *What Pretext Is For*).

---

## 7. 복잡도와 성능 공학

### 7.1 점근 비용

$`N`$은 텍스트 길이, $`n`$은 세그먼트 수, $`Q_i`$는 넘치는 세그먼트 $`i`$의 그래핌 수이다.

| 연산 | 시간 | Canvas 호출 |
|---|---|---|
| $`\mathcal{A}`$ (분석) | $`O(N)`$ | 0 |
| $`\mathcal{M}`$ (측정) | $`O(N)`$ + 캐시 미스 | 캐시에 없던 고유 $`(f, s)`$ 쌍의 수. 넘치는 세그먼트는 그래핌당 $`O(1)`$, 접두부 방식은 $`q \le 96`$으로 제한 |
| $`\Lambda`$ (배치) | $`O\big(n + \sum_{i\,\text{overflow}} Q_i\big)`$ | 0 |
| `layout` 추가 공간 | $`O(1)`$ | 0 |

$`N`$개 텍스트를 $`K`$번 크기 변경하는 화면의 총비용을 비교하면 다음과 같다.

```math
C_{\text{Pretext}} \approx N\,C_{\mathcal{P}} + N K\, C_{\Lambda}
\qquad\text{대}\qquad
C_{\text{DOM}} \approx N K\, C_{\text{reflow}}
```

$`C_\Lambda`$는 캐시된 배열 위의 산술이므로 $`C_{\text{reflow}}`$보다 훨씬 작다. 준비 비용 $`C_{\mathcal{P}}`$도 가상화 목록에서는 텍스트 상자 수 $`N`$에 곱해지므로, 처리량 면에서 $`\Lambda`$와 동등하게 최적화 대상이다.

### 7.2 선형성 요구

브라우저는 줄을 선형 시간에 나누므로, 정확도를 이유로 그보다 나쁜 복잡도를 받아들이지 않는다. 검증 기준은 다음과 같다.

```math
\text{work}(2N) \in O\big(\text{work}(N)\big)
```

즉 입력을 두 배로 늘렸을 때 반복 작업이 네 배가 되어서는 안 된다. 과거에 실제로 발견된 이차 함정이 있다. 자라나는 구두점이나 아랍 문자열의 재분류, 자라나는 Canvas 접두부의 매번 측정, 줄마다 처음부터 다시 하는 검색 등이다. 각각 고정되었고, 하네스의 불변식(`harness/invariants.ts`)이 4,096 단위까지 Canvas 호출 수와 줄 수의 증가를 감시한다(RESEARCH.md, *Keeping Work Bounded*).

### 7.3 구현 제약

목표는 엔진과 버전이 바뀌어도 유지되는 성질이며, 특정 JIT의 휴리스틱에 맞춘 코드는 피한다.

- **클래스 대신 일반 객체와 함수.** Firefox 156에서는 클래스 필드가 번들 평가 시간을 두 배로 늘린다.
- **순회기 상태는 지역 변수로.** V8은 클로저에 캡처된 숫자를 박싱한다.
- **정수 루프 경계.** JavaScriptCore는 무한대 경계를 double로 타입한다.
- **형태가 고정된 레코드.** 프로파일 조회 함수는 V8의 인라인 한도(바이트코드 460바이트) 안에 유지한다. 한도를 넘어 인라인이 풀렸을 때 줄 API가 11–18% 느려졌다.
- **세그먼트 종류 플래그를 하나의 바이트로.** 이 바이트를 하나의 "끊을 수 있음" 플래그로 합치지 않는다. 종류별 동작이 다르기 때문이다.

---

## 8. 검증 방법론

### 8.1 사례와 오라클

**정의 7 (사례).** 사례 $`c = (t, f, o, \lambda_{\text{lang}}, W)`$는 한 너비에서의 한 문단이다. 고정된 브라우저 빌드 $`\beta`$(`harness/pins.json`: Chrome, Firefox, 시스템 WebKit 위의 webkit-host)가 새 문서에서 사례를 그린 줄 $`L_\beta(c)`$를 한 번 기록하여 git에 보관한다.

**정의 8 (통과).** $`\text{vis}(\ell)`$을 줄 $`\ell`$의 가시 문자 집합이라 할 때, 사례 $`c`$는 다음 술어를 만족하면 통과한다.

```math
\mathrm{pass}(c) \iff |\hat{L}| = |L_\beta| \;\wedge\; \forall j:\ \big\{\mathrm{first}(\text{vis}(\ell^\beta_j)),\ \mathrm{last}(\text{vis}(\ell^\beta_j))\big\} \subseteq \hat{\ell}_j
```

여기서 $`\hat{L}`$은 같은 브라우저 안에서 실행한 Pretext의 예측이다. 실패는 세 가지로 분류한다.

- `count`: 줄 수가 다르다.
- `breaks`: 줄 수는 같지만 어떤 문자가 다른 줄에 있다.
- `error`: 예측이 예외를 던졌다.

줄 수만 비교하지 않는 이유는, 줄 수가 맞아도 분할 위치가 틀릴 수 있기 때문이다. 줄 너비는 통과 판정에 쓰지 않는다. 대신 두 가지를 보고한다. 하나는 shrink-wrap 검사로, 예측한 최대 줄 폭을 올림한 값이 브라우저의 최대 줄 폭 이상인지 본다. 다른 하나는 줄 너비 오차가 0.05, 0.5, 1 px를 넘는 줄의 비율이다.

### 8.2 무조건 불변식

기록 여부와 관계없이, 모든 사례에서 다음 두 조건이 병합을 막는다.

1. 불변식 (I2): 모든 줄 API가 줄 경계, 줄 너비, 줄 텍스트에 합의해야 한다.
2. 준비 이후 `measureText` 호출이 0회여야 한다.

```math
\#\mu\text{-calls}\big(\Lambda(\mathcal{H}, W)\big) = 0
```

### 8.3 차단 기준

사례가 병합을 막는 차단 집합 $`\mathcal{C}_{\text{block}}`$은 다음 조건을 모두 만족하는 사례이다.

```math
\mathcal{C}_{\text{block}} = \{\, c : W \ge 24\,\text{px} \;\wedge\; c \text{ 가 줄 변화 경계에서 떨어져 있음} \;\wedge\; c \in \text{README가 주장하는 범위} \,\}
```

나머지 사례는 집계만 한다. 알려진 실패는 서면 사유와 함께 accepted, counted, varying 목록에 둔다.

`gate`는 `check`에 세 가지를 더한다.

- **역순 예측.** 문단의 결과가 먼저 준비된 텍스트에 의존하지 않는지 본다.
- **재기록.** 커밋 해시로 추첨한 1,000개 사례를 다시 기록하여, 기록이 여전히 현재 브라우저를 서술하는지 본다.
- **귀속.** 새 실패를 단독 프로세스에서 다시 기록·예측하여 원인을 가린다.

<p align="center"><img src="docs/ko/sequence-harness.svg" alt="하네스의 기록, 예측과 채점, 병합 전 게이트 시퀀스" width="100%"></p>

<p align="center"><sub><b>그림 3.</b> 기록(record), 예측과 채점(check), 병합 전 검사(gate)의 순서.</sub></p>

### 8.4 두 빌드의 동등성과 성능

- `bun harness equal <ref>`는 두 빌드가 모든 사례에서 같은 줄, 같은 너비, 같은 줄 텍스트를 내는지 정확 비교한다. 너비가 조금이라도 다르면 차이로 본다. 사례 집합별 `measureText` 호출 수와 제출 단위 수도 함께 비교한다.
- `bun harness bench <base>`는 같은 문서 안에서 두 빌드의 시간을 잰다.

### 8.5 타당성 위협

- **페이지 이력.** 결과가 문단 자체가 아니라 페이지가 먼저 측정한 것에 의존할 수 있다. 브라우저 캐시 때문이다. WebKit의 프로세스별 캐시가 대표적이다.
- **오라클 노후화.** 브라우저가 갱신되면 기록이 더는 그 브라우저를 서술하지 않는다. `repin`과 `gate`의 재기록이 이를 감지한다.
- **헤드리스 편향.** 헤드리스 DPR 1은 macOS 이모지와 `system-ui` 결함을 가린다. 결론은 고정된 헤드 브라우저에서 내린다.
- **환경 누출.** 이름 없는 폰트나 `lang`이 없는 페이지에서는 OS와 브라우저의 언어 설정이 결과에 섞인다.
- **우연한 통과.** 통과가 규칙의 정확성 때문이 아니라 우연일 수 있다. 결과가 기준선이 되려면, 그것을 만든 도구나 에이전트가 아닌 다른 주체의 검토를 거쳐야 한다.

작업 순서는 `repin` → `record` → `check` → `gate` → `bench`이다.

```sh
# 단위·오프라인 하네스·문서 인용 검사 (브라우저 불필요)
bun test --parallel
# tsc(저장소/패키지 설정), oxlint, knip, 생성 테이블 대조
bun run check
# 고정 브라우저에서 예측 → 기록과 대조
bun harness check
# check + 역순 예측 + 1,000 사례 재기록 + 불변식
bun harness gate
# 한 문단의 줄별 비교
bun harness explain --text="…" --width=320 --font="16px Arial"
```

---

## 9. 적용 범위와 한계: Caveats

### 9.1 지원 범위

| 축 | 지원 |
|---|---|
| `white-space` | `normal`, `pre-wrap` |
| `word-break` | `normal`, `keep-all` |
| `overflow-wrap` | `break-word`. CSS 기본값이 아니므로 그리는 요소에 지정해야 한다 |
| `line-break` | `auto` |
| `letter-spacing` | 유한한 px 숫자 |
| `tab-size` | 8 |
| 엔진 | Blink, WebKit(Safari 27 규칙), Gecko. 미인식 엔진은 Blink |

### 9.2 전제와 명명된 갭

- **폰트 문자열.** 폰트는 Canvas `font` 문자열로만 지정한다. Canvas가 해석하지 못하는 문자열은 `RangeError`를 던진다. `font-feature-settings`, `font-variation-settings`, `font-variant-numeric`, `font-optical-sizing`은 지원하지 않는다.
- **크기와 너비.** 폰트 크기는 px로 준다. 정수 px를 권장하는데, Firefox가 Canvas 폰트 크기를 반올림하기 때문이다. $`W`$에는 페이지에서 읽은 값이 아니라 설정한 콘텐츠 너비를 준다. 계산한 너비는 정수나 $`1/4`$ px로 반올림한다.
- **기본 커닝과 단어 간격을 가정한다.** `text-wrap: balance`·`pretty`, `hyphens: auto`, `hanging-punctuation`, `text-rendering: optimizeLegibility`는 다르게 줄바꿈될 수 있다.
- **macOS의 `system-ui`, `-apple-system`은 안전하지 않다.** 이름 있는 폰트를 영문 패밀리 이름으로 쓴다.
- **언어.** $`\lambda_{\text{lang}}`$은 폰트 선택과 줄바꿈 규칙을 바꾼다. `<html lang>`을 지정하고, 문자 체계마다 이름 있는 폰트를 나열한다. 요소 자체의 `lang`은 읽지 않는다. `<html lang>`이 바뀌면 다시 준비한다(I3).
- **웹 폰트.** 웹 폰트는 로드된 뒤에 준비한다: `await document.fonts.load(font, text)`. `FontFace`는 로드 전에 `document.fonts`에 추가하거나, 추가한 뒤 `clearCache()`를 호출한다.
- **이모지와 배율.** $`c_f`$는 `devicePixelRatio`에 의존한다. 배율이 바뀌면 `clearCache()`를 호출하고 다시 준비한다.
- **bidi.** 레벨과 시각 순서는 제공하지 않는다. 혼합 방향 문단은 방향을 지정한 하나의 DOM 요소로 그린다.
- **줄 맞춤 여유.** Blink·Gecko의 $`\varepsilon_\pi = 0.005`$는 엔진 단위에서 유도한 값이 아닌 열린 갭이다.
- **런타임.** Canvas 2D 텍스트 측정과 유니코드 속성 이스케이프(`\p{…}`)가 필요하다. 동남아시아 문자에는 `Intl.Segmenter`도 필요하다.
- **브라우저 밖 실행.** 전역 `OffscreenCanvas`를 직접 공급하면 그 측정 함수 $`\mu`$ 위에서 Chrome의 규칙으로 줄을 나눈다. 그 결과는 직접 그리는 환경(터미널, PDF)에서는 정확하고, 브라우저의 배치에 대해서는 추정치이다.
- **렌더링 측 조건.** `pre-wrap`의 단독 `\r`은 그리는 텍스트에서도 `\n`으로 정규화한다. 사용자의 최소 폰트 크기 설정과 iPhone Safari의 텍스트 자동 확대(`-webkit-text-size-adjust: 100%`로 억제)는 측정과 어긋날 수 있다.

브라우저와 OS의 결함은 [PLATFORM_BUGS.md](PLATFORM_BUGS.md)에, 열린 갭은 [ENGINE_FOLLOWUPS.md](ENGINE_FOLLOWUPS.md)에 기록되어 있다.

---

## 10. 결론

Pretext는 텍스트 배치를 너비와 무관한 준비 $`\mathcal{P}`$와 순수 산술인 배치 $`\Lambda`$로 분해한다. $`\mathcal{P}`$에는 브라우저 엔진의 규칙과 데이터를 이식하고, 너비는 Canvas의 측정에 엔진별 보정 항을 더해 얻는다. 이 조합으로 DOM 측정 없이 브라우저의 줄을 재현한다. 설계의 일관된 원칙은 세 가지이다. 증상이 아니라 엔진의 구조를 모델링하고, 허용 오차 대신 명명된 갭을 쓰며, 정확도를 실제 브라우저와의 대조로 정의한다. 열린 과제는 [TODO.md](TODO.md)와 [ENGINE_FOLLOWUPS.md](ENGINE_FOLLOWUPS.md)에 있다. 공개 API의 최종 검토, 핸들 없는 멱등 배치, `getTextClusters()` 같은 Canvas API의 활용 등이 그것이다.

---

## 부록 A: API

### A.1 사용 예

```ts
import { prepare, layout } from '@chenglou/pretext'

// 𝒫: 텍스트당 1회
const prepared = prepare('AGI 봄이 왔다. The journey begins 🚀', '16px Inter')
// Λ: 너비마다 반복하는 순수 산술
const { height, lineCount } = layout(prepared, 320, 20)
```

같은 $`(t, f, o)`$에 대해 `prepare()`를 반복하지 않는다. 크기가 바뀌면 `layout()`만 다시 호출한다. 그리는 요소에는 `layout()`에 준 것과 같은 `font`, `line-height`, 콘텐츠 `width`를 주고, `overflow-wrap: break-word`를 지정한다.

```ts
// pre-wrap: textarea 대응
// 긴 텍스트는 문단별로 준비하고, 편집된 문단만 다시 준비한다
const paragraphs = value
  .split(/(?<=\n)/)
  .map(p => prepare(p, '16px Inter', { whiteSpace: 'pre-wrap' }))
const lineCount = paragraphs.reduce((n, p) => n + layout(p, width, 20).lineCount, 0)
```

```ts
import { prepareWithSegments, walkLineRanges, layoutNextLineRange, materializeLineRange,
         type LayoutCursor } from '@chenglou/pretext'

const p = prepareWithSegments(article, '18px "Helvetica Neue"')

// 다중 줄 shrink-wrap: max_j ω(ℓ_j)
let maxW = 0
walkLineRanges(p, 320, line => { if (line.width > maxW) maxW = line.width })
// 요소 너비 = min(⌈maxW⌉, 320)

// 가변 폭 W_j: 플로팅 이미지 둘레
let cursor: LayoutCursor = { segmentIndex: 0, graphemeIndex: 0 }
for (let y = 0; ; y += 26) {
  const range = layoutNextLineRange(p, y < image.bottom ? col - image.width : col, cursor)
  if (range === null) break
  ctx.fillText(materializeLineRange(p, range).text, 0, y)
  cursor = range.end
}
```

```ts
import {
  prepareRichInline, walkRichInlineLineRanges, materializeRichInlineLineRange,
} from '@chenglou/pretext/rich-inline'

const rich = prepareRichInline([
  { text: 'Ship ', font: '500 17px Inter' },
  // 원자적 아이템, x_j = 22
  { text: '@maya', font: '700 12px Inter', break: 'never', extraWidth: 22 },
  { text: "'s rich-note ", font: '500 17px Inter' },
  // 박스, b_j = 20
  { width: 20 },
])
walkRichInlineLineRanges(rich, 320, range => {
  const line = materializeRichInlineLineRange(rich, range)
})
```

### A.2 함수

| 함수 | 핸들 | 반환 | 사상 |
|---|---|---|---|
| `prepare(text, font, opts?)` | – | `PreparedText` | $`\mathcal{P}`$ |
| `prepareWithSegments(text, font, opts?)` | – | `PreparedTextWithSegments` | $`\mathcal{P}`$ + `segments`, `kinds`, `widths` 노출 |
| `layout(p, W, h_line)` | P | `{ height, lineCount }` | $`(\lvert L \rvert h_{\text{line}}, \lvert L \rvert)`$ |
| `measureLineStats(p, W)` | P | `{ lineCount, maxLineWidth }` | $`(\lvert L \rvert, \max_j \omega(\ell_j))`$ |
| `measureNaturalWidth(p)` | P | `number` | $`W = \infty`$에서의 최대 줄 폭(max-content) |
| `walkLineRanges(p, W, onLine)` | P | 줄 수 | $`(\omega(\ell_j), c_{j-1}, c_j)_j`$ |
| `layoutNextLineRange(p, W, c?)` | P | `LayoutLineRange \| null` | $`\Lambda_{\text{next}}`$ |
| `layoutWithLines(p, W, h_line)` | S | `{ height, lineCount, lines }` | 텍스트를 포함한 $`L`$ |
| `layoutNextLine(p, W, c?)` | S | `LayoutLine \| null` | 텍스트를 포함한 $`\Lambda_{\text{next}}`$ |
| `materializeLineRange(p, range)` | S | `LayoutLine` | $`\text{mat}(\mathcal{H}, \ell)`$ |
| `prepareRichInline(items, opts?)` | – | `PreparedRichInline` | 리치 인라인 $`\mathcal{P}`$ |
| `layoutNextRichInlineLineRange`, `walkRichInlineLineRanges`, `measureRichInlineStats`, `materializeRichInlineLineRange` | R | – | 위 줄 API의 리치 인라인 대응 |
| `clearCache()` | – | `void` | 공유 너비 캐시 해제 |
| `setLocale(locale?)` | – | `void` | 이후 준비에 쓸 $`\lambda_{\text{lang}}`$. 기본값은 `<html lang>`이며, 워커에서는 명시해야 한다 |

P는 `prepare()`나 `prepareWithSegments()`의 핸들, S는 `prepareWithSegments()`의 핸들, R은 `prepareRichInline()`의 핸들이다.

### A.3 타입

```ts
// c = (i, g): 세그먼트·그래핌 좌표
type LayoutCursor = { segmentIndex: number; graphemeIndex: number }
// ω(ℓ)와 [start, end)
type LayoutLineRange = { width: number; start: LayoutCursor; end: LayoutCursor }
type LayoutLine = LayoutLineRange & { text: string }

type PreparedTextWithSegments = PreparedText & {
  readonly segments: readonly string[]       // σ(t)
  readonly kinds: readonly SegmentKind[]     // κ
  readonly widths: ArrayLike<number>         // w
}
type SegmentKind =
  | 'text' | 'space' | 'preserved-space' | 'tab' | 'zero-width-break'
  | 'soft-hyphen' | 'zero-width-glue' | 'hard-break' | 'control'

type RichInlineItem = {
  text: string
  font: string
  letterSpacing?: number
  break?: 'normal' | 'never'
  extraWidth?: number
}
// b ≥ 0, 정수 또는 1/4 px
type RichInlineBox = { width: number }
type RichInlineFragment = {
  itemIndex: number
  text: string
  gapBefore: number
  gapItemIndex: number
  occupiedWidth: number
  sourceStart: number
  sourceEnd: number
}
```

### A.4 의미론적 세부

- **빈 텍스트.** $`t = \varepsilon`$이면 $`\lvert L \rvert = 0`$이고 $`H = 0`$이다. `pre-wrap` 텍스트 끝의 `\n`은 줄을 추가하지 않는다. 같은 텍스트에서 `<textarea>`는 한 줄을 더 표시한다.
- **`measureNaturalWidth()`.** CSS max-content처럼 줄바꿈 직전의 공백도 센다.
- **리치 인라인 커서.** 문단 중 그 아이템 부분의 세그먼트를 세는 커서이며, `prepareWithSegments(item.text)`의 커서와 호환되지 않는다. 원문 위치는 `sourceStart`와 `sourceEnd`(UTF-16 오프셋)로 얻는다.
- **`gapBefore`.** 접힌 공백의 폭이며, 아이템 `gapItemIndex`의 폰트와 자간으로 잰 값이다. 같은 폭으로 그리려면 그 아이템의 요소 안에 공백을 그린다. `pre-wrap`에서는 간격이 없고, 공백이 `text`에 남는다.
- **원자적 아이템의 렌더링.** `display: inline-block; white-space: nowrap`으로 그린다.
- **리치 인라인의 줄 렌더링.** 각 줄은 `white-space: pre`로 그린다. `pre-wrap`으로 따로 그린 줄은 다시 줄바꿈될 수 있다.
- **세그먼트 너비의 용도.** 세그먼트 너비는 줄 분할용이다. 개별 문자의 위치, 특히 아랍 문자와 bidi 텍스트의 위치를 정하기에는 부족하다. 탭의 너비는 0이고, 마지막 글자 뒤의 자간은 포함되지 않으며, 하이픈의 폭 $`\eta`$는 줄에만 더해진다. 따라서 세그먼트 너비의 합은 줄 너비와 다를 수 있다.

---

## 부록 B. 라이선스

> 아래는 [LICENSE](LICENSE)의 요지를 정리한 것으로 법률 자문이 아니다. 법적 효력은 영문 원문에만 있다.

### B.1 본체: MIT License

`Copyright (c) 2026 Pretext contributors`. MIT는 조건이 최소화된 허용형(permissive) 라이선스이다.

| 구분 | 내용 |
|---|---|
| 허락&nbsp;범위 | 소프트웨어와 관련 문서를 **무상으로, 제한 없이** 다룰 권리. 사용·복제·수정·병합·게시·배포·재라이선스(sublicense)·판매를 포함하며, 소프트웨어를 받은 제3자에게도 같은 행위를 허락할 수 있다. |
| 유일한&nbsp;조건 | 소프트웨어의 모든 사본 또는 **상당 부분**에 저작권 표시와 허락 표시를 포함할 것. |
| 보증&nbsp;부인 | "있는 그대로(AS IS)" 제공된다. 상품성, 특정 목적 적합성, 비침해를 포함한 명시적·묵시적 보증이 없다. |
| 책임&nbsp;제한 | 저작자와 저작권자는 계약·불법행위 등 어떤 근거로도, 소프트웨어나 그 사용으로 생긴 청구·손해·기타 책임을 지지 않는다. |

MIT가 **요구하지 않는 것**은 다음과 같다. 파생물의 소스 공개나 같은 라이선스의 적용(카피레프트가 아니다), 수정 사실의 고지, 상업적 이용의 제한. MIT가 **명시하지 않는 것**은 특허권의 명시적 허락(Apache-2.0과 대비된다)과 상표권의 허락이다.

### B.2 제3자 고지

엔진의 규칙과 데이터를 이식한 부분에는 원 출처의 라이선스가 함께 적용된다. 각 라이선스의 전문은 LICENSE 하단에 있다.

| 출처 | 이식·생성된 부분 | 라이선스 | 추가 조건 |
|---|---|---|---|
| Chromium | 한자 커닝 문자 유형과 테스트, 줄바꿈 쌍 테이블, 스크립트 분류 | BSD 3-Clause | 소스와 바이너리 모두에서 고지 유지. Google LLC와 기여자의 이름을 보증·홍보에 쓰지 않음 |
| Chromium · WebKit | 한자 커닝 문자 범위 둘, 필기체 스크립트 목록, 제네릭 폰트 패밀리의 언어·스크립트 목록 | BSD 3-Clause | 위와 같음(Google Inc.) |
| WebKit | 줄바꿈 쌍 테이블, 인라인 텍스트 항목 사이의 줄바꿈 기회 탐색 | BSD 2-Clause | 소스와 바이너리 모두에서 고지 유지 |
| ICU (Chromium·Apple 사본) | 규칙 기반 break iterator, 줄·그래핌 규칙, 스크립트·괄호 속성 | Unicode License V3, ICU License | 사본이나 관련 문서에 고지 표시. 저작권자의 이름을 광고·홍보에 쓰지 않음 |
| ICU4X | 줄바꿈 반복자, 줄바꿈 데이터, 동아시아 너비 데이터 | Unicode License V3 | 위와 같음 |

### B.3 실무적 귀결

- **번들 배포.** 애플리케이션에 번들하여 배포할 때는 LICENSE 전문(본체와 제3자 고지)을 배포물이나 관련 문서에 포함한다. 오픈소스 고지 화면이나 `THIRD-PARTY-NOTICES` 파일이 그 예이다. 최소화(minify) 과정에서 주석이 제거되므로 별도의 고지가 필요하다.
- **수정과 포크.** 자유이며 소스 공개 의무가 없다. 원 저작권 표시와 허락 표시는 유지해야 한다.
- **정확도의 근거.** 모든 출처가 보증을 부인하므로, 측정 결과의 정확성은 계약으로 보장되지 않는다. 정확도의 근거는 §8의 검증 체계이다.

---

## 참고 문헌

[1] Unicode Consortium. *UAX #14: Unicode Line Breaking Algorithm.* https://www.unicode.org/reports/tr14/

[2] Unicode Consortium. *UAX #29: Unicode Text Segmentation.* https://www.unicode.org/reports/tr29/

[3] Unicode Consortium. *UAX #9: Unicode Bidirectional Algorithm.* https://www.unicode.org/reports/tr9/

[4] W3C. *CSS Text Module Level 3.* https://www.w3.org/TR/css-text-3/

[5] W3C. *CSS Text Module Level 4* (`text-spacing-trim`, `text-wrap`). https://www.w3.org/TR/css-text-4/

[6] WHATWG. *HTML Living Standard, §4.12.5 The canvas element: `measureText()`.* https://html.spec.whatwg.org/multipage/canvas.html

[7] Ecma International. *ECMA-402: ECMAScript Internationalization API, `Intl.Segmenter`.* https://tc39.es/ecma402/

[8] Unicode ICU 78.2 (Chromium 152에 포함된 사본): `rbbi`, `brkiter`, `line_normal.brk`, `char.brk`. https://icu.unicode.org/

[9] Chromium Blink, `third_party/blink/renderer/platform/text/`: `text_break_iterator*.cc`, `han_kerning.cc`, `shaping_line_breaker.cc`, `line_breaker.cc`, Canvas의 `plain_text_node.cc`.

[10] WebKit, `safari-7625.1.29.11` 브랜치: `WebCore/rendering/BreakablePositions.*`, `WebCore/layout/formattingContexts/inline/{InlineItemsBuilder,InlineFormattingUtils}.cpp`, `WTF/wtf/text/TextBreakIterator*.h`.

[11] Mozilla Gecko, Firefox 156: `nsTextFrame.cpp`, `nsTextFrameUtils.cpp`, `nsLineBreaker`, `gfxFont.cpp`.

[12] ICU4X, `icu_segmenter` 2.1.2, `src/line.rs`. https://github.com/unicode-org/icu4x

[13] S. Markbåge. *text-layout.* https://github.com/chenglou/text-layout

[14] Mozilla. *pdf.js.* https://github.com/mozilla/pdf.js

[15] D. E. Knuth, M. F. Plass. "Breaking Paragraphs into Lines." *Software: Practice and Experience* 11(11): 1119–1184, 1981.

### 저장소 내 문서

| 문서 | 내용 |
|---|---|
| [RESEARCH.md](RESEARCH.md) | 용어, 의도(Part 1), 증거와 기각된 시도(Part 2), 결정 기록(Part 3) |
| [harness/README.md](harness/README.md) | 사례의 통과·확장 규칙, 브라우저 고정, 벤치 |
| [DEVELOPMENT.md](DEVELOPMENT.md) | 데모 서버, 엔진 데이터 갱신, 릴리스 |
| [PLATFORM_BUGS.md](PLATFORM_BUGS.md) · [ENGINE_FOLLOWUPS.md](ENGINE_FOLLOWUPS.md) | 브라우저·OS 결함 · 열린 갭 |
| [pages/demos/markdown-chat.md](pages/demos/markdown-chat.md) | 긴 목록과 채팅의 구현 패턴 |

데모는 [chenglou.me/pretext](https://chenglou.me/pretext/)에서 볼 수 있다. 로컬에서는 `bun install && bun start`를 실행한 뒤 `/demos`를 연다(Windows는 `bun run start:windows`).
