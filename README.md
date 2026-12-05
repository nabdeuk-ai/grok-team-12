# grok-team-12

**사람 1명 + AI 팀장 12명.** 혼자서 블로그·Threads·TikTok·𝕏를 매일 운영하는 구조를 소개해요.
How one person runs 12 AI team-lead bots across content channels. Architecture overview only (no code or credentials).

![team card](assets/team_card.png)

## 구조 (Architecture)
```mermaid
flowchart TD
    Owner([납득이 · 사람 1명]) -->|지시·승인| Sec[수석 비서 봇]
    Sec -->|배분| Research[트렌드 스카우트]
    Sec --> Analyst[성과 분석관]
    Sec --> Leads
    subgraph Leads[채널 팀장 봇]
      X[𝕏 운영팀장]
      IT[IT 블로그]
      Life[리빙 블로그]
      Threads[쓰레드·Instagram]
      Tistory[티스토리]
      Kin[지식iN]
      Tiktok[틱톡 2채널]
      Lab[키친 사이언스 랩]
      Cafe[당근 카페]
    end
    Research -->|급상승 주제| Leads
    Leads -->|조회·유입 기록| Notion[(Notion 관제탑)]
    Analyst -->|전일 비교| Notion
    Notion -->|가이드·작업 일지| Sec
    Sec -->|승인 요청·사고만 보고| Owner
```

## 역할 (Roles)
| # | 역할 | 하는 일 |
|---|---|---|
| 01 | 수석 비서 | 지시 접수, 팀장 배분, 하루 3번 보고 |
| 02 | 트렌드 스카우트 | 매일 새벽 급상승 주제 수집 |
| 03 | 성과 분석관 | 전 채널 숫자 수집, 떨어진 곳 찾기 |
| 04 | 𝕏 운영팀장 | 𝕏 글 초안·성장 분석 (게시는 사람이 직접) |
| 05~06 | 블로그 팀장 | 네이버 IT·경제, 리빙 블로그 |
| 07 | 쓰레드 팀장 | Threads·Instagram |
| 08 | 티스토리 팀장 | AI 업무 자동화 블로그 |
| 09 | 지식iN 팀장 | 상품 고르는 질문에 답변 |
| 10 | 틱톡 팀장 | 숏폼 채널 운영 |
| 11 | 키친 사이언스 랩 | 음식 원리 AI 숏폼 |
| 12 | 당근 카페 팀장 | 동네 카페 운영 |

## 하루 루프 (Daily loop, KST)
| 시각 | 단계 |
|---|---|
| 05:30 | 트렌드 스카우트: 급상승 주제 수집 |
| 06:30 | 성과 분석관: 7일 평균 대비 20% 이상 하락, 한 글이 조회의 40% 이상이면 경고 |
| 07:00 | 수석 비서: 채널별 개선 1건 지시 |
| 18:00 | 개선 효과 확인 (안 먹히면 다음 날 방식 변경) |
| 23:00 | 팀장: 조회·유입·상위 5개 글을 Notion에 기록 |

## 운영 원칙
- **Notion = 관제탑.** 모든 지시·결과·일지는 Notion 본문에 한 줄씩 남겨요.
- **보고는 3줄.** 오늘의 결과(숫자만) / 막힌 점 1개 / 다음 행동 1개.
- **사람은 승인과 사고만.** 나머지는 봇끼리 핵심만 주고받아 토큰을 아껴요.
- **무딱.** 무료 도구로 빠르게.

Made by [납득이](https://x.com/nabdeuk_ai)
