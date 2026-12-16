---
title: "LeafCutter2를 활용한 비생산적 스플라이싱 정량화와 질환 연관성 분석"
date: 2026-12-15
kind: paper
summary: "NMD를 유발하는 스플라이싱을 정량화하고 알츠하이머병 위험과의 연관성을 확인했다."
sourceName: "Nature Genetics"
sourceUrl: "https://www.nature.com/articles/s41588-026-02874-7"
journal: "Nature Genetics"
doi: "10.1038/s41588-026-02874-7"
authors: ["Carlos F. Buen Abad Najar"]
topics: ["전사체"]
aiGenerated: true
reviewed: false
draft: false
---

기존 스플라이싱 분석에서는 nonsense-mediated mRNA decay(NMD)로 인해 빠르게 분해되는 비생산적(unproductive) 이소형을 정밀하게 측정하기 어려웠다. 연구진은 LeafCutter2를 개발해 NMD를 유발하는 대안적 스플라이싱을 식별하고 정량화하는 체계를 마련했다. 이를 통해 조직 간 스플라이싱 양상을 지도화하고 유전자 발현 및 알츠하이머병 위험과의 연관성을 분석했다.

## 무엇을 했나

- NMD를 유발하는 대안적 스플라이싱 사건을 식별하고 정량화하도록 LeafCutter2 파이프라인을 확장했다.
- 인간의 다양한 조직과 모델 생명체 전사체 데이터를 분석해 비생산적 스플라이싱의 전신적 분포를 지도화했다.
- 비생산적 스플라이싱 양상을 유전자 발현량 조절 및 알츠하이머병 발병 위험과 기능적으로 연결했다.

## 왜 눈여겨볼 만한가

기존 RNA-seq 데이터에서 분해되어 놓치기 쉬웠던 NMD 연관 변이를 대규모로 추적할 수 있게 되었다는 점에서 의미가 있다. sQTL 분석이나 발병 위험 변이의 미세매핑 시 기능적 메커니즘을 설명하는 도구로 활용할 만하다. 다만 숏리드 기반 정량의 한계나 단일세포 전사체 데이터 적용 여부는 초록만으로 판단하기 어려우므로 실제 적용 시 커버리지 검증이 필요하다.

## 원문

- [Nature Genetics](https://www.nature.com/articles/s41588-026-02874-7) · DOI 10.1038/s41588-026-02874-7
