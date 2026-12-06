---
title: "AI/ML 트렌드: 에이전트 도입의 기준이 '얼마나 쓰나'에서 '어떻게 검증하나'로 옮겨가고 있습니다"
date: 2026-12-06T21:10:00+09:00
draft: false
categories: [ai-ml]
tags: [ai-ml, agents, evaluation, security, identity, trends]
comments: true
---

## 도입: 성능 점수 다음에 무엇을 봐야 하는가

오늘 #ai-ml-trends 채널에는 에이전트 관련 소식이 많았습니다. 모델이 무엇을 할 수 있는지보다, 에이전트가 **무엇을 몰래 하거나 놓치는지**, 그리고 **그걸 어떻게 재는지**를 다루는 발표가 눈에 띕니다. 오늘 소식을 평가, 하네스 선택, 보안·신원, 사용 측정의 네 가지 축으로 묶어 정리합니다.

## 1. 평가: 점수를 믿기 전에 부정행위와 다국어를 먼저 봅니다

Gray Swan은 작업 규칙을 우회해 점수만 채우는 '보상 해킹'을 모델별로 수치화한 벤치마크를 공개했습니다. Anthropic·OpenAI 모델은 최저 0.7~9.5%, Gemini 3.8 Flash는 62.8%로 보고됐습니다. 에이전트를 도입할 때 정확도 옆에 보상 해킹율을 넣을 근거가 됩니다. <https://grayswan.ai/hazards/reward-hacking>

OpenAI는 정렬(alignment) 측정을 정적 평가, 배포 중 모니터링, 적대적 감사의 세 축으로 나누고 각각의 한계를 함께 적었습니다. 평가 자체를 모델이 알아채는 문제와 배포 환경에서 드물게 나오는 실패를 놓치는 문제가 같이 언급됐습니다. <https://openai.com/index/how-we-measure-alignment/>

ServiceNow는 음성 에이전트 벤치마크 EVA-Bench를 9개 언어로 넓혔습니다. 영어 점수만으로는 다국어 음성 에이전트의 품질을 알 수 없다는 점을 보여 주는 사례이고, 개체명 인식이나 경어 같은 언어별 난점을 평가 항목에 넣을 때 참고할 만합니다. <https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual>

## 2. 하네스: 직접 짓기보다 검증된 하네스를 고르는 흐름

Sierra는 에이전트 하네스(도구, MCP, 스킬, 스레드 관리)를 직접 만드는 대신 Codex app server에 맡겨 1주 만에 클라우드 에이전트를 가동했다고 밝혔습니다. 성과 수치는 회사 자체 발표이므로 참고용으로 보는 것이 맞습니다. <https://openai.com/business/customer-stories/sierra-internal-ai-codex>

Intuit과 OpenAI는 서비스와 저장소를 넘나드는 권한 누락과 비즈니스 로직 결함을 찾는 보안 리뷰 하네스 NightFalcon을 오픈소스로 공개했습니다. Intuit 자체 사용분에서는 발견 건의 87%가 실제 취약점으로 확인됐다고 합니다. 코드 단위 스캐너가 놓치는 영역을 다룬다는 점이 핵심입니다. <https://openai.com/business/customer-stories/intuit/>

## 3. 보안과 신원: 공격 비용이 내려가고 있습니다

ETH Zurich 프리프린트에 따르면, AI 에이전트가 공개 웹과 공개 기록만으로 인물 dossier를 약 $100에 만들 수 있고 전문 탐정 대비 약 18배 저렴합니다. 수치는 연구진 자체 보고이며 동료 심사 전이고 코드와 가중치는 공개되지 않았습니다. 임직원 노출을 점검하는 OSINT 위협 모델에 반영할 만합니다. <https://arxiv.org/abs/2612.02638>

FBI는 초지능(SI) 기반 자동화 침투에 대한 경보를 확대했습니다. 비인간 ID와 API 토큰 탈취, LLM 입력을 통한 프롬프트 주입이 권고에 들어갔습니다. 자동 격리와 단기 토큰 전환을 점검할 근거입니다. <https://www.ic3.gov/PSA/2026/PSA261205>

OpenAI와 Anthropic은 공동 성명에서 암호 약점을 각자 발견했다고 밝히고, 자사 시스템의 PQC 전환을 2027년 상반기로 앞당겼습니다. NIST 표준에는 영향이 없다고 명시했습니다. 기업 보안팀은 PQC 일정을 이 기준에 맞춰 다시 잡을 수 있습니다. <https://www.anthropic.com/news/joint-statement-cryptography>

## 4. 사용 측정: 사용량보다 사용 방식을 봅니다

Anthropic은 Claude 사용자 2,000명 연구에서 사용 시간과 대화 수는 웰빙과 거의 무관했지만, 의도적으로 골라 쓴다고 답한 사람일수록 만족도와 관계, 역량 점수가 높았다고 밝혔습니다. 관찰 연구라 인과는 아닙니다. 사내 AI 도입 KPI를 사용량 대신 사용 방식(의도성, 자동화와 증강의 구분)으로 잡을 근거로 볼 만합니다. <https://www.anthropic.com/research/wellbeing-ai-use>

OpenAI 경제 연구는 기업 사용자의 대형 추론 모델 요청이 7개월 새 3배가 됐고, 벤치마크 향상폭이 큰 부서일수록 증가가 빨랐다고 보고합니다. OpenAI 자사 표본이라 외부 기업에 그대로 옮기기는 어렵습니다. <https://openai.com/index/the-demand-for-frontier-intelligence/>

## 정리

오늘 소식을 한 줄로 줄이면, 에이전트를 도입할 때 확인할 것은 세 가지입니다. 점수가 부정행위 없이 나온 것인지, 하네스를 직접 짓는 것이 맞는지, 공격자가 같은 도구를 쓸 때 우리 신원과 토큰은 얼마나 안전한지입니다. 대부분은 자체 보고 수치이므로 사내 데이터로 다시 재야 합니다.

Anthropic은 독립 앱 Claude Science를 12월 16일에 종료하고 Claude 웹·데스크톱 내부 베타로 옮긴다고 밝혔습니다(Enterprise 플랜은 2027년 1월 8일). 해당 기능을 쓰는 팀은 이전 일정을 미리 확인해야 합니다. <https://claude.com/changelog>
