---
title: "GMM과 유전자 시그니처로 scRNA-seq 타깃 세포를 선별하는 SIGMA"
date: 2026-12-22
kind: paper
summary: "AnnData 매트릭스에서 타깃 및 배제 유전자 시그니처 확률을 GMM으로 계산해 원하는 세포군을 선별한다."
sourceName: "GigaScience"
sourceUrl: "https://doi.org/10.1093/gigascience/giag109"
journal: "GigaScience"
doi: "10.1093/gigascience/giag109"
authors: ["Lemaire G", "Leclercq M", "Boilard É", "Droit A"]
topics: ["단일세포", "전사체"]
aiGenerated: true
reviewed: false
draft: false
---

scRNA-seq 데이터에서 특정 세포군만 선택적으로 추출하는 작업은 파라미터 설정, 배치 효과, 주석 품질에 따라 결과가 크게 달라지며 관련 도구도 파편화되어 있다. 이 연구에서는 AnnData 기반 카운트 매트릭스에서 타깃 및 배제 유전자 시그니처를 바탕으로 가우시안 혼합 모델을 적용해 목적 세포군을 추출하는 워크플로 SIGMA를 제안한다. QC부터 더블릿 제거, 시그니처 기반 확률 계산까지 일관된 절차로 수행하도록 구성했다.

## 무엇을 했나

- 타깃 및 배제 유전자 시그니처의 동시 검출 수준을 평가하고 가우시안 혼합 모델을 통해 세포별 소속 확률과 종합 점수를 산출한다.
- 면역 아틀라스 데이터셋에 적용하여 2,509개의 효과 메모리 세포독성 T세포를 선별해 추출했다.
- 거대핵세포 클러스터 내에서 S100A8 및 S100A9 발현 세포를 유지하면서 일관된 시그니처를 가진 1,781개 세포를 정제했다.
- 여포 헬퍼 T세포가 없는 마우스 PBMC 음성 대조군 데이터에서는 후보 세포 전체에 낮은 점수를 부여하는 보수적 결과를 보였다.

## 왜 눈여겨볼 만한가

기존 클러스터링 기반 주석이나 외부 참조 데이터 의존 방식과 달리, 시그니처 기준으로 특정 세포 서브셋을 직접 정제할 수 있어 세부 세포군 분석 시 유용하다. 다만 자체적인 배치 보정을 수행하지 않고 시그니처 유전자의 데이터 내 발현 여부에 크게 영향을 받으므로, 마커 유전자 세트의 정밀한 설계와 점수 검증이 선행되어야 한다.

## 원문

- [GigaScience](https://doi.org/10.1093/gigascience/giag109) · DOI 10.1093/gigascience/giag109
