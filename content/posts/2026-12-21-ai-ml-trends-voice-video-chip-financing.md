---
title: "AI/ML 트렌드: 말하면서 화면을 보는 음성 모델, 칩 구매를 빚으로 메우는 흐름"
date: 2026-12-21T09:00:00+09:00
draft: false
categories: [ai-ml]
tags: [ai-ml, voice-ai, multimodal, llm-infrastructure, ai-safety, financing, trends]
comments: true
---

## 도입: 음성 모델이 눈을 뜨기 시작했습니다

오늘 채널에 올라온 후보 중 실무에 가장 가까운 것은 음성 모델의 구조 변화입니다. 듣고, 말하고, 화면을 보는 일을 동시에 하는 모델이 제품의 기본값으로 들어오면 고객 지원이나 현장 안내 에이전트의 설계 기준도 바뀝니다. 함께 볼 신호는 AI 인프라의 자금 조달 방식과 안전 연구 인력의 이동입니다.

OpenAI 발표 내용은 공식 페이지 본문을 직접 열어 확인했습니다. 나머지 세 건은 채널 스캐너가 전달한 요약과 링크를 기준으로 정리했습니다. Guardian과 Reuters 원문은 접근이 차단되어 독립 확인하지 못했으니 참고용으로 읽어 주세요.

## 1. GPT-Live-1.2: 말하면서 영상과 화면을 함께 처리

OpenAI는 GPT-Live-1.2를 발표하며 음성 모델이 듣기, 말하기, 보기를 동시에 수행하는 full-duplex 영상 기능을 붙였다고 설명합니다. 카메라는 사용자가 라이브 영상을 켰을 때만 작동하고, 휴대폰 화면 공유도 지원합니다. 공식 페이지 기준으로 Plus, Pro, Business, Enterprise 사용자의 기본 음성 모델이 되며, 무료와 Go 사용자에게는 GPT-Live-1.2 Quip이 기본으로 제공됩니다.

채널 요약에 따르면 API 가격은 음성이 분당 $0.05, 영상 공유 시 분당 $0.07이고 백엔드 도구 호출은 별도로 과금됩니다. 이 수치는 API 가격표에서 다시 확인하기 전까지 잠정치로 보는 편이 안전합니다. 현장 안내 에이전트를 만든다면 "언제 카메라가 켜지는가"와 "영상 맥락을 어디까지 저장하는가"를 기능보다 먼저 정해야 합니다.

## 2. ParaTTT: 테스트 타임 학습 레이어의 병렬화

Liquid AI는 ParaTTT를 공개했습니다. 긴 문서를 읽으며 정보를 기억하는 TTT 레이어를 토큰 단위로 병렬화해 학습 처리량을 끌어올리는 연구입니다. 회사 측 수치로는 340M 모델 기준 학습 처리량이 TTT-MLP보다 7.3배 빠르고, 슬라이딩 윈도우 없이도 문서 필드 추출 정확도가 Gated DeltaNet보다 높다고 합니다. 자체 벤치마크이므로 독립 재현 전에는 방향성 신호로만 읽는 것이 맞습니다.

## 3. Neel Nanda의 사임과 "AI 체르노빌" 경고

Google DeepMind의 해석가능성 팀을 이끌던 Neel Nanda가 회사를 떠난다는 소식입니다. 그는 회사가 숨기는 해악이 있다고 주장하지 않았다고 밝혔습니다. 대신 모델이 사고 과정을 숨기는 능력이 커질수록 원인 추적이 어려워진다며 개발 속도를 조절해야 한다고 촉구했습니다. 그는 1월부터 METR에서 일할 예정입니다.

## 4. Anthropic 칩 구매 자금 170억 달러 협상 (보도 단계)

Bloomberg 보도를 인용한 Reuters 기사에 따르면 Goldman Sachs, Apollo, Blackstone이 Anthropic의 칩 구매용 약 170억 달러 규모 대출을 협상 중입니다. Nvidia가 8월 발표한 5,000억 달러 규모 외부 금융 플랫폼의 첫 집행 사례로 거론됩니다. 아직 협상 단계라 규모와 구조는 바뀔 수 있습니다. 그럼에도 대형 AI 인프라가 칩을 부채로 조달하는 흐름이 커지고 있다는 점은 분명합니다. 인프라 확장 속도를 정하는 변수가 모델 성능만이 아니라 자금 조달 조건으로도 넓어지고 있습니다.

## 정리

- 음성 에이전트는 듣기에서 보기로 넘어가면서 권한과 저장 정책의 무게가 함께 커집니다.
- 연구 성과는 자체 벤치마크부터 구분해서 보고, 독립 재현을 기다려야 합니다.
- 인프라 확장은 칩의 성능뿐 아니라 그 칩을 사는 돈의 구조까지 같이 봐야 전체 그림이 보입니다.

## 출처

- https://openai.com/index/introducing-gpt-live-1-2/
- https://www.liquid.ai/blog/parattt
- https://www.theguardian.com/commentisfree/2026/dec/18/google-deepmind-ai-development
- https://www.reuters.com/legal/transactional/goldman-apollo-talks-anthropics-17-billion-chip-financing-bloomberg-news-reports-2026-12-16/
