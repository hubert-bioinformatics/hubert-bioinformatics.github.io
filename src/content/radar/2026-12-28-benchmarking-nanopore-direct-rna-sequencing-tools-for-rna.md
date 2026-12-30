---
title: "나노포어 dRNA-seq 기반 m6A 탐지 알고리즘 벤치마크"
date: 2026-12-28
kind: paper
summary: "RNA004 케미스트리와 GLORI 참조 데이터를 활용해 15개 m6A 탐지 알고리즘 성능을 정밀 비교했다."
sourceName: "Advanced science (Weinheim, Baden-Wurttemberg, Germany)"
sourceUrl: "https://doi.org/10.1002/advs.79419"
journal: "Advanced science (Weinheim, Baden-Wurttemberg, Germany)"
doi: "10.1002/advs.79419"
authors: ["Liu X", "Wang Y", "Sun Y", "Qin H", "Li Y", "Zhao D"]
topics: ["생물정보학", "시퀀싱 기술"]
aiGenerated: true
reviewed: false
draft: false
---

나노포어 direct RNA 시퀀싱(dRNA-seq) 기반 m6A 탐지 툴은 계속 늘고 있지만, 최신 RNA004 케미스트리와 다양한 종, 직교 검증 데이터를 결합한 종합 벤치마크는 부재했다. 연구진은 합성 컨트롤(Curlcake)과 GLORI 시퀀싱 데이터를 참값(ground truth)으로 설정하여 15개 탐지 알고리즘 및 Dorado 내장 모델을 통합 평가했다.

## 무엇을 했나

- 합성 컨트롤과 인간·마우스·애기장대·대장균 시퀀싱 데이터에 직교 검증 기술인 GLORI 참조 데이터셋을 적용했다.
- 15개 m6A 탐지 알고리즘과 RNA004용 Dorado 내장 모델을 대상으로 탐지 정확도와 서열 위치 허용 오차를 평가했다.
- GLORI 벤치마크 기준 m6Anet이 Matthews 상관계수(MCC)에서 가장 높은 성능을 보였으나 절대 수치는 보수적인 수준이었다.
- DRACH 모티프 기반 Dorado 모델은 GLORI 기준 가장 높은 양성 예측도(PPV)와 음성 컨트롤에서의 낮은 위양성률을 기록했다.

## 왜 눈여겨볼 만한가

RNA004 케미스트리 도입 이후 서열 정확도가 향상되었으나, 탐지 알고리즘의 서열 맥락 확장(flanking extension)이 실제 탐지력 향상이 아닌 위치 오차 수용에 불과할 수 있음을 지적한다. 연구 현장에서 dRNA-seq로 m6A를 분석할 때는 단일 툴의 P-value에 의존하기보다 DRACH 모티프 필터링이나 명시적 음성 대조군을 활용한 보정이 필수적이다. 서열 정밀도가 중요한 에피트랜스크립톰 연구라면 GLORI 등 직교 플랫폼 데이터와의 교차 검증을 병행하는 것이 안전하다.

## 원문

- [Advanced science (Weinheim, Baden-Wurttemberg, Germany)](https://doi.org/10.1002/advs.79419) · DOI 10.1002/advs.79419
