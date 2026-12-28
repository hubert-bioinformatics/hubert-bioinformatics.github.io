---
title: "ModkitOpt 기반 나노포어 RNA 수식 탐색 최적화"
date: 2026-12-23
kind: paper
summary: "직교 검증 데이터셋을 활용해 modkit의 필터링 및 양론성 컷오프 기준을 체계적으로 산출한다."
sourceName: "Bioinformatics (Oxford, England)"
sourceUrl: "https://doi.org/10.1093/bioinformatics/btag964"
journal: "Bioinformatics (Oxford, England)"
doi: "10.1093/bioinformatics/btag964"
authors: ["Sneddon A", "Prodic S", "Eyras E"]
topics: ["생물정보학", "시퀀싱 기술"]
aiGenerated: true
reviewed: false
draft: false
---

나노포어 시퀀싱 기반의 RNA 수식 탐지 시 modkit 필터링 기준이 표준화되지 않아 사이트 호출의 정확도를 안정적으로 확보하기 어려웠다. 이 연구는 직교 기술로 검증된 수식 사이트 정보를 입력받아 modkit의 임계값과 양론성 컷오프를 최적화하는 파이프라인인 ModkitOpt를 제안한다. 시퀀싱 샘플과 직교 검증 데이터의 생물학적 컨텍스트가 달라도 수식 호출 정확도를 개선할 수 있다.

## 무엇을 했나

- 직교 검증된 수식 부위 정보를 활용해 modkit의 필터링 임계값과 양론성 컷오프를 체계적으로 최적화하는 파이프라인을 구축했다.
- m6A 및 pseU 수식을 대상으로 파이프라인을 적용해 정확도를 극대화하는 최적의 사이트 호출 매개변수를 산출했다.
- 나노포어 샘플과 검증용 사이트의 생물학적 출처가 일치하지 않는 조건에서도 사이트 호출 정확도가 유의미하게 향상됨을 확인했다.

## 왜 눈여겨볼 만한가

기존 modkit 분석에서 주관적으로 설정되던 컷오프 기준을 객관화할 수 있어 다이렉트 RNA 시퀀싱 기반 수식 분석의 신뢰도를 높이는 데 도움이 된다. 다만 최적화 절차를 진행하려면 타깃 수식에 대한 신뢰할 수 있는 직교 검증 데이터셋이 사전에 확보되어야 하는 제약이 있다. m6A나 pseU 외의 다른 RNA 수식 유형에 적용할 때는 직교 데이터의 유무와 품질을 먼저 검토할 필요가 있을 것으로 보인다.

## 원문

- [Bioinformatics (Oxford, England)](https://doi.org/10.1093/bioinformatics/btag964) · DOI 10.1093/bioinformatics/btag964
