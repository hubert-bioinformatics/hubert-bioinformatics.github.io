---
title: "RNA-seq·ChIP-seq·ATAC-seq 통합 분석 파이프라인 Pyntegrate"
date: 2026-12-29
kind: paper
summary: "메모리 매핑 기반 아웃오브코어 연산으로 대용량 멀티오믹스 데이터를 일반 워크스테이션에서 빠르게 처리한다."
sourceName: "bioRxiv Bioinformatics"
sourceUrl: "\nhttps://www.biorxiv.org/content/10.64898/2026.12.18.775207v1?rss=1\n"
journal: "bioRxiv Bioinformatics"
doi: "10.64898/2026.12.18.775207"
authors: ["Martinez", "S. G.", "Vidal-Aragon", "G. F.", "Alvarez-Benayas", "J.", "Sanchez-Arevalo", "V. J."]
topics: ["전사체", "생물정보학"]
aiGenerated: true
reviewed: false
draft: false
---

RNA-seq, ChIP-seq, ATAC-seq를 함께 분석해 전사 조절 기전을 규명하려는 시도가 늘었으나, 데이터 포맷과 해상도가 제각각이고 데이터 규모가 커 기존 툴로는 처리 지연이 심했다. 본 연구는 단일 API로 세 가지 서열 데이터를 입력받아 교차 오믹스 시각화까지 지원하는 파이썬 프레임워크 Pyntegrate를 제안한다. 메모리 매핑 기법과 병렬 처리 알고리즘을 도입해 물리 RAM 한계를 넘어서는 대규모 지놈 신호 행렬을 효율적으로 다루도록 설계했다.

## 무엇을 했나

- 단일 API 환경에서 RNA-seq, ChIP-seq, ATAC-seq 데이터를 동시에 입력받아 통합 분석 및 시각화를 수행하는 파이썬 프레임워크를 개발했다.
- 메모리 매핑 기반 NumPy 배열과 구간 중심 신호 행렬 구조를 적용해 RAM 용량을 초과하는 지놈 데이터를 아웃오브코어 방식으로 병렬 처리했다.
- 공개 인간 다중오믹스 데이터셋(GSE98758) 재분석을 통해 원 연구 결과를 재현하고 3개 레이어 전체에서 반응하는 주요 로커스를 단일 연산으로 도출했다.
- 8코어 표준 워크스테이션 환경에서 수시간 소요되던 통합 연산 작업을 수분 이내로 단축하는 성능을 확인했다.

## 왜 눈여겨볼 만한가

다중오믹스 데이터 통합 시 파일 포맷 변환이나 메모리 부족으로 파이프라인 병목이 발생하는 연구 환경에서 유용하다. 고성능 컴퓨팅 클러스터 없이 일반 워크스테이션 수준에서 대용량 peak 신호 행렬을 빠르게 집계할 수 있다는 점이 실무적인 장점이다. 다만 초록 내용으로 보아 벌크 차원의 시그널 행렬 집계에 특화되어 있어 단일세포 수준의 scATAC-seq이나 공간전사체 데이터 처리에는 별도의 파이프라인 검토가 필요해 보인다.

## 원문

- [bioRxiv Bioinformatics](
https://www.biorxiv.org/content/10.64898/2026.12.18.775207v1?rss=1
) · DOI 10.64898/2026.12.18.775207
