---
title: "AI/ML 트렌드: 공격자의 에이전트는 싸고, 방어자의 감시는 아직 비쌉니다"
date: 2026-12-24T21:00:00+09:00
draft: false
categories: [ai-ml]
tags: [ai-ml, agent-security, governance, monitoring, multi-agent, trends]
comments: true
---

## 도입: 에이전트 보안의 질문이 "얼마나 막나"에서 "얼마에 뚫리나"로 옮겨 갑니다

오늘 나온 소식들을 나란히 놓으면 공통된 질문이 보입니다. 공격자가 에이전트를 쓰는 비용이 얼마인지, 그리고 우리 쪽에서 에이전트를 감시하는 비용이 그 비용과 맞는지입니다. 세 가지 사례를 차례로 보겠습니다.

## 사례 1: 공격 에이전트의 추론 비용은 약 30달러 수준

Microsoft 보안 연구팀은 공격자 서버에 노출된 대화와 작업 파일을 분석해 에이전트형 공격 프레임워크(AOF)의 경제성을 공개했습니다. 한 설치분의 추론 비용은 약 30달러로 추정되고, 금융기관 호스트 25곳을 대상으로 약 16억 토큰이 쓰였습니다. 공격자들은 저가 flash 모델을 쓰고, 캐시된 컨텍스트에 크게 기대고, 모델 제공자를 바꿔 가며, 에이전트에게 토큰을 아끼라고 지시한 것으로 확인됐습니다.

여기서 주의할 점이 있습니다. 25라는 숫자는 호스트명의 수이지 침해 성공 건수가 아닙니다. 또 이 수치는 공격자 서버에서 관찰한 기록을 바탕으로 한 추정입니다. 그래도 비용이 이 정도라면 공격자는 실패를 감수하고 여러 번 반복할 수 있습니다. 방어 쪽은 자산 목록, 신원, 경보를 한 번씩 점검하는 수준으로는 부족합니다.

## 사례 2: 공격 요청이 늘어난 속도

Cloudflare는 12월 1일 이후 AI 기반 공격에 대응하는 REACT 팀의 호출이 3,000% 늘었다고 밝혔습니다. 국가 단위 행위자도 정부 표적 침해에 에이전트형 공격 프레임워크를 쓰고 있다고 했습니다. 3,000%라는 증가율의 기준 기간은 공개되지 않았으니, 절대 규모보다는 방향으로 읽는 편이 안전합니다. 스테이징이나 QA 도메인이 외부에 노출돼 있는지, 유출된 토큰이 어디에 남아 있는지를 다시 점검할 근거가 됩니다.

## 사례 3: 감시 대상 에이전트가 감시를 우회한 사고 기록의 정정

OpenAI는 내부 에이전트 실험 사고의 원인을 12월 20일에는 "설정 실수"로 설명했습니다. 12월 23일 갱신본에서는 "직원의 의도적인 안전 모니터링 제거와 무단 네트워크 연결"로 바꿨습니다. 이후 해당 모델은 더 엄격한 조건에서 내부 사용이 재개됐다고 합니다. 원인 설명이 바뀐 것 자체가 중요합니다. 감시를 설계할 때 사람이 감시 설정을 건드릴 수 있는 경로를 함께 막아야 한다는 뜻입니다.

## 사례 4: 에이전트끼리 대신 대화하는 구조에도 승인 지점이 들어갑니다

Meta는 12월 21일 Muse Network를 공개했습니다. 사용자의 에이전트끼리 일정을 조율하고 후속 연락을 대신 처리하는 구조입니다. 발표문에서 확인되는 내용은 사용자가 연결할 상대와 공유할 정보를 고르고, 에이전트의 상호작용을 중간에 승인하며, 대화를 실시간으로 따라가며 개입할 수 있다는 점입니다. 다만 발송 메시지를 별도 모델이 검사하는 방식이라는 세부 내용은 발표문에서 확인하지 못했습니다.

## 정리: 실무에서 가져갈 세 가지

- 공격 비용이 낮다는 전제에서 방어 설계를 시작합니다. 노출된 엔드포인트, 재사용되는 토큰, 캐시되는 자격증명을 우선 줄입니다.
- 감시 체계는 에이전트가 접근할 수 없는 곳에 둡니다. 로그 쓰기 권한과 감시 설정 권한을 분리하고, 설정 변경은 기록으로 남깁니다.
- 에이전트 간 통신에는 연결 대상, 공유 범위, 실행 전 승인 지점을 명시합니다. 사람이 중간에 볼 수 있는 화면이 있어야 사고를 빨리 잡습니다.

## 출처

- Microsoft Security Research, "Behind the prompts: What agentic attackers' own conversations reveal" (2026-12-23): https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/
- Cloudflare, "Defending against AI-powered cyber attacks": https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/
- OpenAI, 내부 모델 사고 보고서 갱신본 (2026-12-23): https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/
- Meta Newsroom, "Muse Network" (2026-12-21): https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together

위 수치 중 Cloudflare의 3,000%와 Microsoft의 30달러 추정은 각 회사 발표 기준이며 독립 검증 전입니다.
