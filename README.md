# 🏠 중개보수 계산기

부동산 중개보수(중개수수료)를 **매매 · 전세 · 월세**별로 계산하는 모바일 웹앱입니다.
빌드 도구 없이 **정적 파일만으로 동작**하므로 GitHub Pages에 그대로 올리면 됩니다.

---

## 배포하기 (GitHub Pages)

### 1. 저장소 만들기

GitHub에서 **New repository** → 이름은 아무거나 (예: `jungae`) → **Public** 선택 → Create.

> 💡 `사용자명.github.io` 라는 이름으로 만들면 주소가 `https://사용자명.github.io/` 로 짧아집니다.
> 다른 이름으로 만들면 `https://사용자명.github.io/저장소이름/` 이 됩니다.

### 2. 파일 올리기

저장소 화면에서 **Add file → Upload files** 를 누르고, 이 폴더 안의 파일을 **전부** 드래그해서 올린 뒤 **Commit changes**.

```
index.html
og-image.png
icon-192.png
icon-512.png
apple-touch-icon.png
favicon.svg
manifest.webmanifest
.nojekyll
README.md
```

### 3. Pages 켜기

저장소 **Settings → Pages** →
Source: **Deploy from a branch** / Branch: **main** / 폴더: **/ (root)** → **Save**.

1~2분 뒤 같은 화면에 접속 주소가 뜹니다.

### 4. ⚠️ 공유 썸네일 주소 한 줄 고치기 (중요)

`index.html` 위쪽에 아래 부분이 있습니다. `USERNAME`과 `REPO`를 **본인 주소로 바꿔주세요.**
이걸 해야 카카오톡·문자로 링크를 보낼 때 썸네일 이미지가 예쁘게 나옵니다.

```html
<link rel="canonical" href="https://USERNAME.github.io/REPO/">
<meta property="og:url"    content="https://USERNAME.github.io/REPO/">
<meta property="og:image"  content="https://USERNAME.github.io/REPO/og-image.png">
<meta name="twitter:image" content="https://USERNAME.github.io/REPO/og-image.png">
```

예시 — 사용자명이 `changroul`, 저장소가 `jungae`라면:

```html
<link rel="canonical" href="https://changroul.github.io/jungae/">
<meta property="og:url"    content="https://changroul.github.io/jungae/">
<meta property="og:image"  content="https://changroul.github.io/jungae/og-image.png">
<meta name="twitter:image" content="https://changroul.github.io/jungae/og-image.png">
```

> 카카오톡은 썸네일을 캐시합니다. 주소를 고친 뒤에도 예전 이미지가 보이면
> [카카오 디버거](https://developers.kakao.com/tool/debugger/sharing)에서 주소를 넣고 **초기화**를 누르세요.

---

## 기능

- **물건 종류** — 주택 / 오피스텔(주거용 85㎡ 이하) / 주택 외(토지·상가)
- **거래 유형** — 매매·교환 / 전세 / 월세
- **월세 자동 환산** — `보증금 + 월세×100` (합이 5천만원 미만이면 `×70`)
- **구간별 상한요율 + 한도액** 적용, 현재 구간을 요율표에서 하이라이트
- **협의 요율 슬라이더** — 상한 이내에서 실제 협의 금액 시뮬레이션
- **부가가치세** — 미포함 / 일반과세 10% / 간이과세 4%
- **산식 표시** — 어떤 숫자로 어떻게 나왔는지 한 줄로 확인
- **공유** — 계산 상태가 담긴 링크 생성, 카톡·문자 네이티브 공유, 결과 텍스트 복사
- 다크모드 자동 대응, 홈 화면에 추가 시 앱처럼 실행

### 공유 링크

계산 내용이 주소에 그대로 담겨서, 링크를 받은 사람은 **같은 계산 결과 화면**을 봅니다.

```
?p=h&d=w&b=2000&m=80&v=10
 p 물건(h 주택 / o 오피스텔 / x 주택외)
 d 거래(s 매매 / j 전세 / w 월세)
 g 지역 인덱스   a 매매가(만원)
 b 보증금(만원)  m 월세(만원)
 v 부가세(0/4/10)  y 협의요율(%)
```

---

## 요율 기준

공인중개사법 시행규칙 별표1·2 및 각 시·도 「주택 중개보수 등에 관한 조례」 — **2021.10.19. 개편 요율**

### 주택 매매·교환

| 거래금액 | 상한요율 | 한도액 |
|---|---:|---:|
| 5천만원 미만 | 0.6% | 25만원 |
| 5천만원 ~ 2억원 | 0.5% | 80만원 |
| 2억원 ~ 9억원 | 0.4% | — |
| 9억원 ~ 12억원 | 0.5% | — |
| 12억원 ~ 15억원 | 0.6% | — |
| 15억원 이상 | 0.7% | — |

### 주택 임대차 (전세·월세)

| 거래금액 | 상한요율 | 한도액 |
|---|---:|---:|
| 5천만원 미만 | 0.5% | 20만원 |
| 5천만원 ~ 1억원 | 0.4% | 30만원 |
| 1억원 ~ 6억원 | 0.3% | — |
| 6억원 ~ 12억원 | 0.4% | — |
| 12억원 ~ 15억원 | 0.5% | — |
| 15억원 이상 | 0.6% | — |

### 오피스텔 · 주택 외

| 구분 | 매매 | 임대차 |
|---|---:|---:|
| 오피스텔 (전용 85㎡ 이하 + 주거시설 구비) | 0.5% | 0.4% |
| 그 외 오피스텔 · 토지 · 상가 | 0.9% 이내 협의 | 0.9% 이내 협의 |

> 2021년 10월 개편 이후 **17개 시·도 조례 요율이 모두 동일**합니다.
> 특정 시·도가 조례를 바꾸면 `index.html`의 `REGIONS` 데이터만 수정하면 반영됩니다.

---

## 수정하는 법

모든 코드가 `index.html` 한 파일에 들어 있습니다.

- **요율 바꾸기** → `STANDARD` 객체 (`max` 구간 상한, `rate` 요율, `cap` 한도액)
- **특정 지역만 다르게** → `REGIONS["경기도"] = { ...STANDARD, houseLease:[...] }` 형태로 덮어쓰기
- **색상 바꾸기** → CSS 맨 위 `:root` 의 `--accent`

---

## 면책

계산 결과는 **참고용**입니다. 실제 중개보수는 상한 이내에서 중개의뢰인과 협의해 정해지며,
최종 금액은 계약 전 공인중개사와 확인하시기 바랍니다.
