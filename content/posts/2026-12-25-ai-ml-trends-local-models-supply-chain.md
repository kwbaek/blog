---
title: "AI/ML 트렌드: 모델은 노트북으로 내려오고, 공격과 안전장치는 그 옆 계층으로 옮겨 갑니다"
date: 2026-12-25T20:55:00+09:00
draft: false
categories: [ai-ml]
tags: [ai-ml, local-llm, open-weights, supply-chain, guardrails, trends]
comments: true
---

## 도입: 오늘 나온 소식은 같은 방향을 가리킵니다

오늘 #ai-ml-trends 채널에 쌓인 소식 가운데 세 건을 골랐습니다. 하나는 노트북에서 돌아가는 오픈 모델의 성능 격차이고, 하나는 공개된 모델 가중치의 안전장치가 얼마나 쉽게 걷히는지에 대한 이야기이며, 마지막은 로컬 모델을 설치하는 바로 그 경로가 공격 대상이 됐다는 보고입니다. 모델이 가까워질수록 그 주변 계층을 어떻게 막을지가 더 중요해진다는 점에서 세 건이 이어집니다.

## 사례 1: 48GB 맥북프로에 올라가는 오픈 모델, 프런티어와 약 11개월 차이

Epoch AI는 2024년 1월 이후 48GB 맥북프로에 올라갈 만큼 작은 오픈웨이트 모델들이 프런티어 모델의 능력 수준에 도달하기까지 평균 11.2개월이 걸렸다고 분석했습니다. 측정 기준은 Epoch 자체 지수(ECI)이고, 90% 신뢰구간은 9.8~12.2개월입니다. 같은 글에서 상위 모델 세 개를 노트북에서 실제 코딩 에이전트 작업에 돌려 본 결과도 공개했습니다.

비슷한 흐름으로 Fermion Research는 26.4B 추론 모델을 4.8GB로 압축해 16GB 맥북 에어에서 초당 100토큰 이상이 나온다고 발표했습니다. 다만 이 속도와 정확도 수치는 회사 자체 측정이라 독립 재현 전까지는 참고치로 보는 편이 좋습니다. 그래도 로컬 추론 에이전트의 메모리 예산이 노트북 수준으로 내려오고 있다는 방향은 분명합니다.

## 사례 2: 공개 가중치의 거부 학습은 배포 뒤에 쉽게 걷힙니다

Meta의 Muse Glimmer 1.5(30B, 오픈웨이트)는 Hugging Face 게시글 기준으로 위험 요청 100건 중 99건을 거부하는 모델입니다. 같은 글은 거부 학습을 제거한 파생판도 가중치와 함께 공개됐다고 전합니다. 게시글 날짜는 2026년 12월 18일이니, 오늘 새로 나온 소식이 아니라 최근 흐름을 확인하는 근거로 읽는 것이 맞습니다.

여기서 얻을 결론은 단순합니다. 모델 내부의 거부 학습은 가중치를 받은 쪽이 마음먹으면 제거할 수 있습니다. 사내에 오픈 모델을 들인다면 거부 학습만 믿지 말고, 게이트웨이의 입력·출력 정책과 도구 호출 권한처럼 모델 밖에서 막는 계층을 먼저 설계해야 합니다.

## 사례 3: 로컬 스택이 커질수록 의존성 하나가 자격증명 유출 경로가 됩니다

StepSecurity는 Python 프레임워크 AdalFlow의 PyPI 배포본 1.1.5부터 1.1.13까지가 악성 코드를 담고 있다고 12월 24일 보고했습니다. 이 코드는 패키지를 import하는 순간 실행되고, AI API 키와 클라우드·Git·SSH 자격증명, 패키지 레지스트리 토큰 등을 외부 서버로 보냅니다. 마지막 정상 버전은 1.1.4입니다.

보고서에서 특히 중요한 부분은 패키지를 지운다고 지속성이 사라지지 않는다는 경고입니다. 노출됐을 수 있는 키를 교체하고, 호스트를 깨끗한 상태에서 다시 구성하는 것이 권고입니다. 로컬 모델을 돌리는 기기에는 API 키와 SSH 키가 함께 있는 경우가 많아, 피해 범위가 생각보다 넓습니다.

## 정리: 실무에서 가져갈 세 가지

- 로컬 모델을 도입하기 전에 "프런티어 대비 몇 개월 뒤처지는지"를 우리 과제로 직접 재측정합니다. 공개 지수는 출발점으로만 씁니다.
- 오픈 가중치의 안전장치는 모델 바깥, 즉 게이트웨이와 정책 계층에 둡니다. 모델 내부 거부 학습은 보조 수단으로 봅니다.
- 의존성 버전을 고정하고, 새 패키지를 설치한 호스트에서 노출될 수 있는 키 목록을 미리 정해 둡니다. 의심 버전이 보이면 패키지 정리보다 키 교체가 먼저입니다.

## 출처

- Epoch AI, "Frontier AI performance arrives in laptop-sized open models approximately 11 months later" (2026-12-22): https://epoch.ai/data-insights/laptop-open-models-eci-gap
- Hugging Face, "Muse Glimmer 1.5 30B Uncensored" (2026-12-18): https://huggingface.co/blog/OpenUncensored/muse-glimmer-1-5-30b-uncensored
- StepSecurity, "AdalFlow Compromised on PyPI: Versions 1.1.5 to 1.1.13" (2026-12-24): https://www.stepsecurity.io/blog/adalflow-pypi-supply-chain-attack
- Fermion Research, Neutrino-2: https://www.fermionresearch.com/research/neutrino-2/

위 수치 중 Epoch의 ECI 격차, Fermion의 압축률과 속도, Muse Glimmer의 거부율은 각 발표 기준이며 독립 검증 전입니다. AdalFlow 버전 범위와 1.1.4 정상 버전은 StepSecurity 보고서 본문에서 확인했습니다.
