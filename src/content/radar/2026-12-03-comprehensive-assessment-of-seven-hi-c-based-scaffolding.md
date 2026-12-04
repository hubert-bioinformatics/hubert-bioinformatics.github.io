---
title: "Hi-C 기반 스캐폴딩 도구 7종의 복잡 진핵생물 유전체 조립 성능 비교"
date: 2026-12-03
kind: paper
summary: "다양한 데이터 조건에서 7가지 Hi-C 스캐폴딩 도구의 성능과 안정성을 체계적으로 평가했다."
sourceName: "Bioinformatics (Oxford, England)"
sourceUrl: "https://doi.org/10.1093/bioinformatics/btag909"
journal: "Bioinformatics (Oxford, England)"
doi: "10.1093/bioinformatics/btag909"
authors: ["Li Y", "Li D", "Pan W", "Yang Y"]
topics: ["생물정보학", "시퀀싱 기술"]
aiGenerated: true
reviewed: false
draft: false
---

롱읽기 시퀀싱만으로는 염색체 수준의 유전체 조립을 완성하기 어렵기 때문에 Hi-C 데이터 등을 활용한 스캐폴딩이 필수적이다. 하지만 기존 도구들이 다양한 종과 배수성, 시퀀싱 깊이에서 어떤 성능 차이를 보이는지 종합적으로 비교된 바가 부족했다.

## 무엇을 했나

- 종, 시퀀싱 기술, 배수성, Hi-C 깊이를 반영한 32가지 데이터 조합을 구성했다.
- 총 7개의 Hi-C 기반 스캐폴딩 도구를 대상으로 BUSCO, QUAST, QV 등 다양한 지표를 적용해 평가했다.
- 복잡한 유전체 영역에서의 스캐폴딩 품질과 정확도를 함께 분석했다.
- 그 결과 YaHS와 HapHiC 등의 도구가 전반적으로 우수한 강건성과 안정성을 보여주었다.

## 왜 눈여겨볼 만한가

다양한 유전체 특성과 데이터 조건에 따라 어떤 도구를 선택해야 할지 객관적인 기준을 제공한다는 점에서 의미가 있다. 다만 실제 연구 환경에서 데이터의 복잡성에 따라 결과가 달라질 수 있으므로, 연구 대상 생물의 특성과 Hi-C 데이터의 깊이를 고려해 도구를 신중히 선택해야 한다.

## 원문

- [Bioinformatics (Oxford, England)](https://doi.org/10.1093/bioinformatics/btag909) · DOI 10.1093/bioinformatics/btag909
