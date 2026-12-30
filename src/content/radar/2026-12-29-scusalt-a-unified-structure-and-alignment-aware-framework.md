---
title: "scRNA-seq 데이터로 scATAC-seq 주석을 전이하는 scUSALT"
date: 2026-12-29
kind: paper
summary: "희소성이 높은 scATAC-seq에 scRNA-seq 레퍼런스의 레이블을 정교하게 이식하는 교차 모달 통합 모델이다."
sourceName: "Bioinformatics (Oxford, England)"
sourceUrl: "https://doi.org/10.1093/bioinformatics/btag982"
journal: "Bioinformatics (Oxford, England)"
doi: "10.1093/bioinformatics/btag982"
authors: ["Chen X", "Wu J", "Hu H", "Li G", "Liu J"]
topics: ["단일세포", "전사체"]
aiGenerated: true
reviewed: false
draft: false
---

scATAC-seq 데이터는 극심한 희소성과 고차원 특성 때문에 단독으로 정확한 세포 유형을 주석화하기 어렵다. 반면 scRNA-seq은 상대적으로 구축된 레퍼런스 아틀라스가 풍부하여 이를 활용한 교차 모달 레이블 전이가 실용적인 대안으로 꼽힌다. 연구진은 전사체와 염색질 접근성 데이터 간의 공통 잠재 공간을 정밀하게 학습하는 구조 및 정렬 인지 프레임워크 scUSALT를 제안한다.

## 무엇을 했나

- 임베딩 정규화, 2단계 앵커 정렬, 적대적 도메인 정렬, scATAC 전용 그래프 대조 학습을 통합한 알고리즘을 구축했다.
- scRNA-seq의 주석 정보로 임베딩 공간을 최적화하여 염색질 접근성 데이터와의 정렬 효율을 높였다.
- 페어드 및 언페어드, 크로스 플랫폼 단일세포 데이터셋에서 6개의 기존 SOTA 모델과 성능을 비교했다.

## 왜 눈여겨볼 만한가

기존 앵커 기반 이관 기법은 scATAC-seq 특유의 노이즈와 희소성 때문에 세부 세포군 분류 시 정렬 오류가 자주 발생했다. scUSALT는 그래프 대조 학습과 적대적 정렬을 동시에 적용해 모달리티 간 비대칭성을 완화하려는 시도로 보인다. 싱글셀 멀티옴 데이터 분석 시 scATAC-seq 주석 공수를 줄이는 데 유용할 수 있으나, 이질성이 극심한 암 조직이나 신규 세포군이 많은 샘플에서도 안정적인 성능을 보일지는 실제 데이터셋 검토가 필요하다.

## 원문

- [Bioinformatics (Oxford, England)](https://doi.org/10.1093/bioinformatics/btag982) · DOI 10.1093/bioinformatics/btag982
