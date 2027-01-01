---
title: "상관관계 임계값 변화에 강건한 공표현 모듈을 찾는 CoreSpan"
date: 2026-12-31
kind: paper
summary: "기존 공표현 네트워크의 임계값 의존성을 위상수학적 지속성 분석으로 극복했다."
sourceName: "bioRxiv Bioinformatics"
sourceUrl: "\nhttps://www.biorxiv.org/content/10.64898/2026.12.30.777670v1?rss=1\n"
journal: "bioRxiv Bioinformatics"
doi: "10.64898/2026.12.30.777670"
authors: ["Im", "G.", "Nam", "D."]
topics: ["단일세포", "공간전사체"]
aiGenerated: true
reviewed: false
draft: false
---

단일세포 및 공간전사체 분석에서 공표현 모듈을 추출할 때 상관관계 임계값 설정에 따라 네트워크 구조가 크게 흔들리는 문제가 있다. CoreSpan은 여러 임계값 범위에 걸쳐 연결성을 유지하는 유전자 모듈을 지속성(persistence) 기반으로 선별하는 알고리즘이다. 마우스 뇌, 인간 태아 장 공간전사체 및 오가노이드 데이터셋에서 기존 hdWGCNA나 CS-CORE보다 뛰어난 세포군 분리 능력과 재현성을 입증했다.

## 무엇을 했나

- 크기 가중 지속성을 최대화하여 중복되지 않는 유전자 공표현 모듈을 선별하는 그래프 알고리즘 CoreSpan을 개발했다.
- 인간 태아 장 공간전사체 데이터에서 hdWGCNA 및 Smoothie 대비 세포 주석군을 더 명확하게 분리하는 모듈을 발굴했다.
- 유전자당 상위 50개 양의 상관관계 엣지만 남겨도 전체 그래프 기반 모듈 선별 결과가 보존됨을 확인했다.
- 인간 중뇌 오가노이드 단일세포 데이터에서 발견 집단과 검증 집단 간 엣지 가중치 순위 일치도가 hdWGCNA 및 CS-CORE보다 높음을 보였다.

## 왜 눈여겨볼 만한가

scRNA-seq 및 공간전사체 분석 시 임계값 선택에 따라 모듈 탐색 결과가 달라지던 기존 hdWGCNA의 한계를 보완할 수 있는 선택지다. 각 유전자당 상위 50개 엣지만 남기는 프리프루닝(pre-pruning) 전략으로도 모듈 구조가 유지되어 대용량 데이터셋 처리 시 계산 효율을 극대화할 수 있다. 다만 위상수학적 지속성 기준이 희소성(sparsity)이 매우 높은 10x나 Xenium 데이터에서 얼마나 안정적인지는 실제 데이터 적용을 통한 검증이 필요하다.

## 원문

- [bioRxiv Bioinformatics](
https://www.biorxiv.org/content/10.64898/2026.12.30.777670v1?rss=1
) · DOI 10.64898/2026.12.30.777670
