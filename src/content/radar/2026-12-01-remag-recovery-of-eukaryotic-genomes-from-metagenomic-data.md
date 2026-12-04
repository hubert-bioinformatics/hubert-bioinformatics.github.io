---
title: "롱리드 메타지놈 데이터에서 진핵생물 게놈을 복구하는 비닝 도구 REMAG"
date: 2026-12-01
kind: paper
summary: "HyenaDNA 필터링과 Barlow Twins 임베딩을 결합해 파편화를 줄이고 진핵생물 MAG 회수율을 높였다."
sourceName: "Bioinformatics (Oxford, England)"
sourceUrl: "https://doi.org/10.1093/bioinformatics/btag901"
journal: "Bioinformatics (Oxford, England)"
doi: "10.1093/bioinformatics/btag901"
authors: ["Gómez-Pérez D", "Raguideau S", "Warring S", "James R", "Doré H", "Marbouty M", "Maignien L", "Hildebrand F"]
topics: ["생물정보학", "시퀀싱 기술"]
aiGenerated: true
reviewed: false
draft: false
---

메타지놈 데이터에서 진핵생물 게놈(MAG)을 복구하는 작업은 원핵생물 중심의 참조 데이터베이스와 비닝 파이프라인 때문에 한계가 있었다. 기존 도구를 사용하면 진핵생물 contig 비닝 결과가 크게 파편화되는 문제가 지속되어 왔다. 연구진은 파운데이션 모델과 비대조 자기지도학습을 결합해 롱리드 메타지놈 환경에서 진핵생물 게놈 회수 효율을 높인 REMAG을 개발했다.

## 무엇을 했나

- HyenaDNA 파운데이션 모델을 미세조정하여 메타지놈 contig 중 진핵생물 유래 서열을 사전에 필터링했다.
- contig 서열 조성과 차등 커버리지를 Barlow Twins 기반 Dual-encoder 네트워크로 통합해 공통 임베딩 공간을 구축했다.
- 진핵생물 단일 카피 핵심 유전자 제약조건을 적용한 탐욕적 반복 Leiden 클러스터링으로 고품질 bin을 추출했다.
- 시뮬레이션 및 실제 데이터셋 벤치마크를 통해 기존 도구 대비 완결성 높은 진핵생물 게놈을 더 많이 복구함을 확인했다.

## 왜 눈여겨볼 만한가

원핵생물 위주로 편향되어 있던 기존 비닝 도구의 한계를 보완하여 균류나 원생생물이 포함된 환경 및 임상 롱리드 메타지놈 데이터 해석에 유용하게 쓰일 수 있다. 다만 파운데이션 모델 필터링과 단일 카피 유전자 검증 과정이 포함되어 있어 고사양 계산 자원이 요구될 가능성이 있다.

## 원문

- [Bioinformatics (Oxford, England)](https://doi.org/10.1093/bioinformatics/btag901) · DOI 10.1093/bioinformatics/btag901
