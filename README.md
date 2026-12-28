# 2027 Seller Fee & Net Profit Calculator — 배포 패키지 (글로벌 2호 도구)

> 라이브 주소(배포 후): https://seongjin7229.github.io/global-fee-calc-2027/
> 기준일: 2026-12-29 (KST) · 단일 HTML · 외부 라이브러리 0개 · 모바일 우선 영문 UI · 초기 비용 $0

한 판매가(USD)를 넣으면 **Etsy · Gumroad(직접 판매/Discover) · Fiverr · Upwork**에서 수수료를 뗀 뒤 실제로 남는 순이익을 나란히 비교하고, **목표 순이익을 달성하기 위해 필요한 판매가(역산)**를 플랫폼별로 알려 주는 무료 웹 도구입니다. 모든 수수료 기본값은 공식 도움말에서 확인한 수치만 넣었고, 확인되지 않거나 사용자마다 다른 항목(국가·계약·요금제·광고비 등)은 **Advanced에서 직접 수정 가능한 입력값 + 주석**으로 처리했습니다.

## 1. 파일 구성

| 파일 | 역할 |
|---|---|
| `index.html` | 계산기 본체(단일 파일). 실시간 계산·비교표·역산 계산기·수수료 편집기·출처 포함 |
| `og-image.png` | 1200×630 영문 소셜 미리보기 이미지 |
| `robots.txt` | 전체 허용 + AdSense 크롤러 허용 + sitemap 위치 |
| `sitemap.xml` | 단일 URL 사이트맵 |
| `test-result.txt` | 자동 검증 결과 (문법 + 단위 20건 + DOM 통합 + 정적 검사, **ALL PASS**) |

## 2. 탑재한 공식 수수료 기본값 (확인일 2026-12-29)

| 플랫폼 | 플랫폼 수수료 | 결제 처리 | 주문당 고정 | 근거 |
|---|---|---|---|---|
| **Etsy** (한국 셀러 · Payoneer) | 6.5% | 6.5% + $0.30 | $0.20 (리스팅 1건 기준) | Etsy Payment Processing Fees / Fees & Payments Policy |
| **Gumroad** (직접 판매) | 10% + $0.50 | 2.9% + $0.30 | — | Gumroad fees help |
| **Gumroad** (Discover 마켓 경유) | 30% (처리비 포함) | — | — | Gumroad fees help |
| **Fiverr** | 20% | — | — | Fiverr 판매자 수수료 |
| **Upwork** | 0~15% (계약별, 기본 입력 10%) | — | — | Upwork Freelancer Service Fee |

**포함하지 않은 것(화면에도 명시)**: 소득세·부가세/판매세, Etsy Offsite Ads·환전·수수료 VAT, 출금 수수료(Fiverr: PayPal $0·최소 $1, Payoneer 은행송금 USD wire $1 또는 현지통화 $3·최소 $20, Payoneer Account $3·최소 $10, 1회 최대 $5,000), Upwork Connects($0.15/개, 월 10개 무료), 배송·환불·팁·할인, Gumroad 월 $20,000 초과 시 5%+$0.50 구간.

## 3. 테스트 방법

```
python3 ai-online-biz/01-web-tools/_tests/global-fee-calc-2027_test_runner.py
```

- JS 문법(esprima): 0 errors
- 순수 함수 단위 테스트 20건: 기본 요율 5종, $100/$9.99/$0 계산, 0·음수·NaN 안전 처리, 비교표·최적 플랫폼·동점 판정, 역산(목표 $80 → Upwork $88.89 / Etsy $92.53 / Gumroad 직접 $92.77 / Fiverr $100 / Gumroad Discover $114.29), 손익분기 가격, 100% 이상 수수료 처리, 수수료 편집 반영, 표시 형식
- DOM 스텁 통합: 초기 렌더링, 가격 $9.99 입력, 프리셋 $25 클릭, 수수료 편집(동점 표시), 기본값 초기화
- 정적 검사: 외부 스크립트·스타일시트·폰트·이미지 0건, `byId` 참조 id 전부 존재, 편집 입력 25개, canonical 일치

## 4. 0원 배포 체크리스트 (GitHub Pages 기준)

- [ ] 공개 저장소 `seongjin7229/global-fee-calc-2027` 생성 (`main` 루트)
- [ ] Settings → Pages → Deploy from a branch → `main` / `(root)`
- [ ] `https://seongjin7229.github.io/global-fee-calc-2027/` 200 OK 확인
- [ ] (선택) Google Search Console / Bing Webmaster에 사이트맵 제출
- [ ] (선택) Cloudflare Pages에 같은 폴더를 그대로 업로드해 백업 배포 (build command 없음, output `/`)

> 현재 상태: 로컬 `main` 커밋까지 준비됨. Pickle의 GitHub 연결에 저장소 생성 권한이 없어(`403 Resource not accessible by integration`) 저장소가 만들어지면 바로 푸시·Pages 활성화를 진행합니다.

## 5. 수익화 연결(선택 · 승인 후)

이 도구는 **해외 프리랜서·디지털 셀러(영문 검색 유입)** 대상이므로 Google AdSense(영문 트래픽)와 Gumroad 전환을 붙일 수 있습니다. `index.html`에서 `</head>` 직전(AdSense 자동 광고 스크립트) 또는 `<section class="wrap info">` 위(디스플레이 광고 단위), `<footer>` 직전(예: Gumroad 템플릿 링크 버튼)에 코드를 추가하면 됩니다. 광고 코드를 넣은 뒤에도 위 테스트 스크립트를 다시 실행해 ALL PASS를 확인하세요.

**AdSense 주의**: 자동 생성·저가치 페이지는 승인 거절 사유이므로, 이 도구를 소개하는 짧은 영문 블로그 글(예: "How much do Etsy, Gumroad, Fiverr and Upwork take in 2027?")과 함께 연결하는 편이 안전합니다.

## 6. 요율이 바뀌면

`index.html`의 `DEFAULT_PLATFORMS` 배열만 고치면 됩니다. 각 항목은 `platformPct`(플랫폼 %), `platformFixed`(플랫폼 고정 $), `processingPct`(결제 처리 %), `processingFixed`(결제 처리 고정 $), `extraFixed`(주문당 고정 $ — 리스팅·출금 수수료 등), `note`(설명)로 이루어져 있습니다. 수정 후 테스트 스크립트를 다시 실행하고 `sitemap.xml`의 `lastmod`·JSON-LD `dateModified`를 갱신하세요.

## 7. 도메인을 바꿀 때

`index.html`(canonical·og:url·og:image·twitter:image·JSON-LD url), `robots.txt`(Sitemap), `sitemap.xml`(loc), `og-image.png` 하단 문구를 새 주소로 치환합니다.

```
sed -i 's#https://seongjin7229.github.io/global-fee-calc-2027/#https://새도메인/#g' index.html robots.txt sitemap.xml
```

## 8. 면책

이 페이지는 무료 참고 도구이며 세무·법률·투자 자문이 아닙니다. 수수료표는 예고 없이 바뀌므로 가격을 정하기 전에 각 플랫폼 공식 도움말 링크(페이지 하단 Sources)를 확인하세요. 수익을 보장하지 않습니다.
