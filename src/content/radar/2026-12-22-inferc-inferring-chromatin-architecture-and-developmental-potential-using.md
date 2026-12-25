---
title: "scATAC-seq 기반 염색질 3차 구조 및 세포 분화 궤적 추론 도구 InferC"
date: 2026-12-22
kind: paper
summary: "염색질 접근성 데이터의 피크 간 유사도와 서열 보전성을 분석해 3D 게놈 루프 신호와 발달 순서를 예측한다."
sourceName: "IEEE transactions on computational biology and bioinformatics"
sourceUrl: "https://doi.org/10.1109/TCBBIO.2026.3766314"
journal: "IEEE transactions on computational biology and bioinformatics"
doi: "10.1109/TCBBIO.2026.3766314"
authors: ["Yan Z", "Yang Y", "Hao P", "Wang Y", "Zhang F"]
topics: ["오믹스", "단일세포"]
aiGenerated: true
reviewed: false
draft: false
---

단일세포 수준에서 염색질 3차 구조 데이터를 직접 확보하는 scHi-C 기술은 높은 비용과 기술적 난이도로 인해 넓게 활용하기 어렵다. InferC는 상대적으로 접근성이 좋은 scATAC-seq 데이터만을 활용해 염색질 루프 강도와 세포 발달 전위를 추론하도록 설계된 계산 도구다.

## 무엇을 했나

- 세포 전체 피크 쌍의 코사인 유사도로 글로벌 루프 신호를 구한 뒤 클러스터별 가중치 점수를 적용해 로컬 루프 신호를 산출했다.
- 계산된 염색질 루프 신호와 피크 쌍의 서열 보전성 정보를 결합해 세포의 발달 및 분화 순서를 예측했다.
- 인간 전두엽 피질의 단일세포 3D 게놈 데이터로 염색질 상호작용 추론 정확도를 평가하고, 망막·췌장·테라토마 등 다양한 scATAC-seq 데이터셋에서 분화 궤적 예측 기능을 검증했다.
- 컨택 맵과 개별 루프, virtual 4C 신호 형태로 계산 결과를 시각화하는 유저 인터페이스를 구현했다.

## 왜 눈여겨볼 만한가

scHi-C 실험을 추가로 진행하지 않고도 기존에 확보한 scATAC-seq 데이터에서 virtual 4C 수준의 3차 구조 정보를 추출할 수 있어 연구 비용을 절감하는 데 도움이 된다. 다만 크로마틴 접근성 간의 상관관계와 서열 보전성에 의존하여 구조를 역추론하는 방식이므로, 접근성 변화와 3차 구조 변화가 일치하지 않는 특정 지능적 유전자좌에서는 한계가 있을 수 있어 실제 3D 게놈 데이터와의 비교 검증이 필요해 보인다.

## 원문

- [IEEE transactions on computational biology and bioinformatics](https://doi.org/10.1109/TCBBIO.2026.3766314) · DOI 10.1109/TCBBIO.2026.3766314
