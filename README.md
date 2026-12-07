# MICE 뉴스 브리핑 / MICE Daily News Briefing

MICE(회의·전시·인센티브·박람회) 산업 뉴스를 매일 수집해 모바일에서 읽기 좋은 한 페이지로 정리하는 자동 생성 브리핑입니다.

## 무엇을 하나요
- 전날 10:01부터 당일 10:00(KST)까지 나온 MICE 관련 뉴스를 수집합니다.
- 국내와 해외로 나누어 하루 약 4~5건씩 카드 형태로 보여줍니다.
- 각 카드에는 매체명과 날짜, 기사 제목(원문 링크), 2~3문장 요약이 들어갑니다.
- 모바일 화면(최대 폭 480px)에 맞춘 정적 HTML이라 별도 서버 없이 열립니다.

## 파일 구조
| 파일 | 설명 |
|---|---|
| `MICE_뉴스브리핑_YYYYMMDD.html` | 날짜별 브리핑 아카이브 (2026년 6월 1일 ~ 9월 29일) |
| `latest.html` | 가장 최근 브리핑 |
| `index.html` | `latest.html`로 이동하는 진입 페이지 |
| `seen_topics.json` | 이미 다룬 기사의 날짜, URL, 키워드 기록 |

## 중복 방지
`seen_topics.json`에 다룬 기사의 URL과 핵심 키워드를 쌓아 두고, 다음 브리핑을 만들 때 같은 주제가 반복되지 않도록 확인합니다.

## 왜 만들었나
국내외 MICE 업계 동향을 매일 빠르게 파악하려고, 직접 받아볼 용도로 만든 개인용 브리핑입니다.

## 현재 상태
2026년 6월 1일부터 9월 29일까지 운영했고, 현재는 중단한 상태입니다. 아카이브는 그대로 남겨 두었습니다.

---

## English summary
A fully automated daily news briefing for the MICE (meetings, incentives, conferences, exhibitions) industry, built for personal use.
- Collects news from the previous day (10:01 to 10:00 KST) and groups it into domestic and international sections.
- Each card shows the source, date, linked headline and a 2-3 sentence summary.
- Static, mobile-first HTML (max width 480px); no server needed.
- `seen_topics.json` stores URLs and keywords of covered stories to avoid repeats.
- Archive: daily issues from 2026-06-01 to 2026-09-29.
- Status: ran daily during that period; currently paused. The archive is kept as is.
