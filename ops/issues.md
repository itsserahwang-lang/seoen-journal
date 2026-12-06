# issues/ — SEOEN Journal · Daily Industry Brief (매일 05:46 KST · Claude 담당)

매일 아침 뷰티 업계 매거진을 새 호로 발행합니다. 영어는 고급 업계·비즈니스 표현, 모든 항목에 자연스러운 한국어 번역을 함께 둡니다. 공통 규칙은 ops/README.md.

## 1. 조사 범위 (WebSearch, 필요 시 WebFetch)
- 기본은 지난 24시간 안에 발행된 기사·발표. news·mag 외 탭은 지난 7일까지 허용(최신 순, 날짜 표기).
- 기사로 쓰는 항목은 반드시 WebFetch로 열어 발행일·내용을 확인하고 원문 URL을 붙입니다.
- 국내 + 해외. 해외는 북미·남미, 두바이(UAE·중동), 싱가포르 우선. 주제·지역별로 한국어·영어로 나눠 여러 번 검색.
- 직전 호(issues/ 가장 최근 파일)에 실은 기사는 다시 쓰지 않습니다.

## 2. 화면 구성 — 5개 탭, "산업별로 정말 중요한 것만" (2026-12-06 개편)

사이트 상단 탭은 5개로 묶여 보입니다: **오늘의 핵심(news)** · **시장·실적(econ+macro+stocks)** · **브랜드·마케팅(marketing+mag)** · **제품·원료·제조(product+ingredients+makers)** · **규제(ra)**. 파일 안의 패널 이름(data-p)은 그대로 쓰되, 아래 순서·분량을 지킵니다. 분량이 적을수록 좋습니다 — 중요도가 낮으면 싣지 않습니다.

**선정 기준(모든 패널):** "이 소식이 K-뷰티 산업의 매출·수출·유통 구조·제조 역량·규제 중 무엇을 바꾸는가?" 에 한 문장으로 답할 수 있는 것만. 단순 신제품 홍보·수상 PR·행사 예고는 Top 3에 올리지 않습니다.

패널(이 순서, `<div class="panel" data-p="…">`):
1. **news** — 오늘의 핵심: Top 3 Today(필수) + **Industry Pulse** 표 1개(`<div class="tbl"><table>` — 행: 브랜드·유통 / 제조·원료 / 웰니스·호텔 / 규제, 열: 오늘의 한 줄 · 출처 링크. 소식 없으면 "—") + Insight for Seojin(2~3줄) + Sources. 그 밖의 섹션(Global, Launches, Marketing, Hotel×Beauty, Brand Watch)은 news에 넣지 않습니다.
2. **mag** — 산업 매거진 카드 최대 2개(chips 유지). 월간 에디토리얼은 사이트가 자동으로 붙입니다.
3. **econ** — 정확히 `<div class="panel" data-p="econ"><div class="econ-slot"></div></div>`.
4. **macro** — lead 1줄 + KPI 4장 + 그래프 최대 1개(+ 꼭 필요할 때만 표 1개) + note·links. 형식은 직전 호와 같습니다.
5. **stocks** — 직전 호 형식 그대로(.disc + 종목 표 + `<div class="mom-slot"></div>`).
6. **ingredients** — 카드 최대 1개.
7. **makers** — 범례 + 카드 최대 2개.
8. **marketing** — Brand Watch(주요 브랜드 소식, 카드 최대 2개 + 새 소식 없는 브랜드 한 줄) + 국가별 핵심(한국 → 미국·일본·동남아·중동 순, 카드 최대 2개).
9. **product** — 카드 최대 1개.
10. **ra** — 카드 최대 2개(시행일 명시). 없으면 empty.
- English Corner(english)는 더 이상 만들지 않습니다.
- 트렌드·SNS·바이럴·신제품 홍보성 소식은 ChatGPT가 맡는 **trend/**(ops/trend.md)의 영역입니다. 겹치지 않게 산업 구조 중심으로 고릅니다.
- 새 소식이 없으면 `<p class="empty">No new updates / 새 소식 없음</p>`.
- SEOEN 탭(index.html 고정), retail/·fragrance/·editorial/·trend/·letters/ 는 만들거나 건드리지 않습니다.

## 3. 마크업
- 제목은 `<h3 class=" l-en">` / `<h3 class=" l-ko">` 쌍.
- 기사 카드: `<article class="card"(mag는 data-sub)><div class="th" data-art="그림키" style="--c1:R,G,B;--c2:R,G,B;--x1:..%;--y1:..%;--x2:..%;--y2:..%" role="img" aria-label="키워드"><div class="ov">(makers는 배지)<span class="src">출처 · 섹션</span><span class="kw">2~3단어 키워드</span></div></div><div class="body"><span class="meta">출처 — 지역 · 날짜</span>제목쌍, sum, 해설, <a class="read" href="원문URL" target="_blank" rel="noopener">Read the article / 원문 기사 보기 · 출처 ↗</a></div></article>`. 모든 카드·Top 3 항목 아래 기사 링크 필수.
- 표: `<div class="tbl"><table>…</table></div>`, 머리글·지표명도 l-en/l-ko 쌍.
- issues/index.json 맨 앞: `{"date":"YYYY-MM-DD","weekday":"Wed","headline":"Top 3의 1번 영어 제목","headline_ko":"그 한국어 제목"}`

## 알림
- 성공: "🌿 SEOEN Journal — [날짜] 오늘 호가 발행됐어요" + Top 3 한국어 제목 3줄 + https://itsserahwang-lang.github.io/seoen-journal/
- 실패: 실패 단계·이유 한 줄 + Top 3와 원문 링크.
