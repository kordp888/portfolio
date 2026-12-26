# Derrick Hwang · Forward Deployed Engineer

광고 사업 창업과 고객관리·데이터분석 경험으로 고객 업무를 이해하고, 풀 문제와 범위를 정합니다. Claude Code와 Codex를 활용해 Python·LLM/API·Next.js로 구현하고 결과를 검증합니다.

[포트폴리오](https://kordp888.github.io/portfolio/) · [검증 범위](VERIFICATION.md)

## 경력

골드문파트너스 Founder & CEO (2024.06–2025.07)로 광고 사업을 창업·운영하며 고객 유입·상담·전환 흐름을 관리했습니다. 이전에는 코네의 팀장·데이터분석 (2021.03–2022.04), JW투자진흥원의 팀장·고객관리 및 데이터분석 (2020.03–2021.03), 채움의 팀장·광고기획 (2019.03–2020.03)을 맡았습니다. FDE는 현재 목표 직무이며 과거 직책을 바꾼 것이 아닙니다.

## 대표 사례

| 고객·운영 문제 | 구현한 것 | 확인 결과와 공개 자료 |
|---|---|---|
| 반복되는 콘텐츠 제작과 원본 대조 | Python으로 수집·LLM 초안·음성·영상·검증·비공개 업로드 연결, 개인 프로젝트로 기획·구현·운영 | 2026.09.09 정리한 과거 운영 집계에서 정시 파이프라인 업로드 게이트 도달 225건 중 37건 차단. [사례](projects/content-automation/). 정확도·오류 탐지율·효율 개선률이 아니며 원시 로그를 이번에 재집계하지 않았습니다. |
| 매장 인력·근무 관리 프로토타입의 업무 흐름과 적용 범위 | SeSAC 기업 연계 프로젝트에서 UX 프로토타입·MVP·데이터/API 접근 범위 협의 | 정적 HTML/CSS/JS UX 프로토타입(실제 LLM·API 없음)과 연동 요구사항 설계. [교육용 화면](https://wesop-shopsol-prototype.vercel.app/). 합성 데이터이며 상용 연동 완료·실데이터 접근·매출 효과를 뜻하지 않습니다. |
| 경험과 직무를 연결하는 AI 해석의 확인 | Career Insight Coach, Next.js·TypeScript 웹 프로토타입 Vercel 배포 | 사용자가 AI 해석을 확인·수정하는 화면. [초대 코드가 필요한 베타 웹](https://career-insight-coach.vercel.app/). 2026.12.26 확인에서 AI 분석은 꺼져 있었습니다. 저장·가져오기·내보내기·오류 상황은 확인·개선 중입니다. |
| 가맹본부의 리뷰·점검·매뉴얼 확인과 공지 작성 | 운영 AI 업무 도우미, 규칙 엔진 기반 웹 MVP, 개인 프로젝트로 기획·구현 | 2026.12.26 합성 데이터 재시험: 수치 대조 52건 모두 일치, 일상 말투 질문 60개 중 43개 정답, 승인 없는 발송 0건(발송 기능 꺼짐). [사례](projects/franchise-agent/). 질문은 AI가 만들었고 실사용자 검증 전입니다. |
| 시뮬레이터 보정, 센서 자율주행, 화면 예측 모델 | 크래프톤 AI R&D 해커톤 개인전 참가, Claude Code·Codex의 분담과 제출을 정하며 구현·실험 | 문제별 접근과 버린 실험을 정리. [사례](docs/case-studies/krafton-hackathon.md). 수상 실적이 아니며 문제 원문과 코드는 싣지 않았습니다. |

공모전 기획안: 2026.10.13 고용24 공모전에 「공고 요구와 경험 근거 비교」 기획안을 개인 참가로 제출했습니다. 접수는 본인 확인이며 대회는 2026.11.27 끝났습니다. 공개하는 것은 기획안과 합성 검증 자료까지입니다. [사례 문서](docs/case-studies/work24.md).

각 주장의 상태(measured, target, not_run, unverified)와 날짜는 [근거표](docs/portfolio-evidence.md)에 있습니다.

ZENITH, 다시ON5060, 린온, ONDA는 [보조 사례](https://kordp888.github.io/portfolio/#archive)에서 개인 역할·팀 결과·진행 상태를 구분해 설명합니다. 린온은 5인 팀 해커톤입니다. 2026년 11월 교육 과제로 다룬 소형 자율주행차의 연결·센서 문제 해결은 [과제 기록](docs/case-studies/altino-lite.md)에 정리했습니다.

## English

I am pursuing Forward Deployed Engineer roles. I define requirements using experience in founding an advertising business, customer operations and data analysis, then use Claude Code and Codex to build Python, LLM/API workflows and Next.js web prototypes and verify the results.

The YouTube multichannel workflow connects collection, drafts, voice, video, source comparison and private upload. Historical figures compiled on 2026.09.09 report 37 blocked attempts out of 225 scheduled pipeline attempts reaching the upload gate. Raw logs were not recounted in this update. This is not accuracy, an error detection rate or an efficiency gain. Public release is a human decision.

The store staffing and scheduling prototype is a SeSAC industry collaboration static UX prototype (no live LLM or backend) and an integration requirements exercise, not employment or completed commercial integration. Career Insight Coach is a deployed Next.js/TypeScript web prototype that currently requires an invitation code; AI analysis was off when checked on 2026.12.26, and save, import, export and error states remain under review and improvement.

The operations AI assistant is a rule-engine web MVP for franchise headquarters staff. Retested on synthetic data on 2026.12.26, all 52 figures matched separate calculations, 43 of 60 AI-written everyday questions were answered correctly and nothing was sent without approval (sending is switched off). It has not been validated with real users.

I also entered the KRAFTON AI R&D Hackathon in October 2026 as an individual, dividing the experiments between Claude Code and Codex and choosing every submission. This is not an award; the notes cover approaches and rejected experiments.

Contest proposal: an individual proposal, "Comparing posting requirements with experience evidence", was submitted to the Work24 contest on 2026.10.13. I confirmed receipt myself, and the contest closed on 2026.11.27. Only the proposal and synthetic validation set are published here.

## 운영

정적 HTML/CSS/JavaScript와 기존 GitHub Pages main 루트 배포를 유지합니다. 한국어 기본, 영어 전환, 모바일 메뉴와 인쇄를 제공합니다. 이력서는 연락 후 개별 전달하며 웹에서 다운로드를 제공하지 않습니다. 회사별 제출용 문서와 비공개 편집 메모는 이 저장소에 포함하지 않습니다.

`analytics.js`의 기존 분석 설정과 이벤트 목적을 유지합니다. ID가 비어 있으면 외부 분석 요청이 없습니다. 이벤트에는 연락처, 입력값, URL 쿼리, 원문 링크 텍스트를 넣지 않습니다.

```sh
python3 evidence/run_checks.py
python3 -m http.server 8765
```

화면은 웹에서 확인한 실제 산출물과 보존된 공개 화면을 사용합니다. 제품의 내부 규칙·프롬프트·원본 운영 자료는 추가하지 않습니다.
