# trend/ — Trend Edit (매일 09:00 KST · ChatGPT 담당)

Claude가 쓰는 issues/(산업 브리핑: 수출·실적·유통 구조·제조·규제)와 **겹치지 않는** 소비자·트렌드 중심의 하루 한 장. 공통 규칙은 ops/README.md.

## 다루는 것 / 다루지 않는 것
- 다룸: SNS(틱톡·인스타그램·유튜브) 화제 제품·챌린지, 바이럴 성분·루틴 키워드, 신제품·한정판, 브랜드 캠페인·팝업·콜라보, 인플루언서·셀럽, 올리브영·세포라·아마존 랭킹 화제.
- 다루지 않음: 수출 통계, 기업 실적·주가, ODM·원료사 산업 소식, 규제(issues/ 담당). 같은 날 issues/ Top 3와 같은 기사는 쓰지 않습니다.

## 구성 — trend/YYYY-MM-DD.html
```html
<div class="panel" data-p="trend"><section>
<div class="sh"><h2>Trend Edit</h2><small>오늘의 트렌드 한 장</small></div>
<p class="lead"><span class="l-en">오늘의 한 줄</span><span class="l-ko">번역</span></p>
<!-- 카드 4~6개: issues/ 와 같은 article.card 마크업(data-art 키, 출처 링크 필수) -->
<div class="sh sub"><h2><span class="l-en">Keywords of the day</span><span class="l-ko">오늘의 키워드</span></h2></div>
<ul class="src"><li>#키워드 — 한 줄 설명</li>…(3~5개)</ul>
<div class="sh sub"><h2><span class="l-en">For SEOEN</span><span class="l-ko">SEOEN 적용</span></h2></div>
<div class="ins"><div class="row"><h3>짧은 영어 제목</h3><p class="ko" style="border:0;padding:0">한국어 한두 문장</p></div>…(2개)</div>
</section></div>
```
- 카드 마크업·그림 키·출처 규칙은 ops/issues.md 3절과 같습니다.
- trend/index.json 맨 앞: `{"date":"YYYY-MM-DD","title":"영어 한 줄","title_ko":"한국어 한 줄"}`.
- 커밋 메시지 `trend: YYYY-MM-DD`, `git add trend/` 만.

## 알림
"✨ Trend Edit — [날짜]" + 카드 제목 3줄 + https://itsserahwang-lang.github.io/seoen-journal/#trend
