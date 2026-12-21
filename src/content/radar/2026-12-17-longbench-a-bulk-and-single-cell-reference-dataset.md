---
title: "롱리드 RNA 시퀀싱 플랫폼 및 프로토콜 비교 벤치마크 데이터셋 구축"
date: 2026-12-17
kind: paper
summary: "bulk부터 single-cell, single-nucleus까지 ONT와 PacBio 플랫폼의 트랜스크립톰 분석 성능을 다각도로 평가했다."
sourceName: "Nature methods"
sourceUrl: "https://doi.org/10.1038/s41592-026-03353-x"
journal: "Nature methods"
doi: "10.1038/s41592-026-03353-x"
authors: ["You Y", "Solano AN", "Lancaster J", "David M", "Wang C", "Tan JW", "Su S", "Pasquali C"]
topics: ["시퀀싱 기술", "단일세포"]
aiGenerated: true
reviewed: false
draft: false
---

롱리드 RNA 시퀀싱은 풀랭스 아이소폼 분석에 유용하지만 플랫폼과 화학 기술의 변화가 빨라 데이터 신뢰성을 표준화하여 비교하기 어려웠다. 연구진은 롱리드 플랫폼 간 정밀 평가를 위해 bulk, single-cell, single-nucleus를 아우르는 다중 플랫폼 벤치마크 데이터셋인 LongBench를 구축했다. ONT와 PacBio, Illumina 숏리드를 병행해 유전자 및 아이소폼 수준에서 capture 정확도와 분석 일치도를 검증했다.

## 무엇을 했나

- 폐암 세포주 8종 및 합성 스파이크인 컨트롤을 이용해 ONT PCR cDNA, ONT direct RNA, PacBio Kinnex, Illumina 숏리드 데이터를 통합 생산했다.
- bulk 및 single-cell, single-nucleus 전사체 환경에서 정량 정확도, 아이소폼 사용, 변이 및 대립유전자 특이적 발현 분석을 계통적으로 수행했다.
- 유전자 발현 및 DEG 분석은 프로토콜 간 높은 일치도를 보였으나 아이소폼 수준 분석에서는 리드 길이 및 플랫폼 편향으로 인해 일치도가 감소했다.
- 단일세포 롱리드 데이터는 주요 피처에서 bulk 수준과 높은 동질성을 보였으나 단일핵 데이터는 전반적인 피처 검출률이 떨어졌다.

## 왜 눈여겨볼 만한가

유전자 발현 수준을 넘어 전사체 아이소폼 및 변이 분석에 롱리드를 적용할 때 플랫폼과 시퀀싱 프로토콜 선택이 결과에 큰 영향을 미침을 보여준다. Single-cell 단에서는 검출률 한계가 존재하는 단일핵 시퀀싱보다 단일세포 롱리드가 분석 신뢰도 면에서 유리할 수 있음을 제시한다. 공개된 벤치마크 자원을 활용해 자체 파이프라인의 정량 정확도를 평가하고 연구 목적에 최적화된 롱리드 플랜을 수립하는 데 참고할 만하다.

## 원문

- [Nature methods](https://doi.org/10.1038/s41592-026-03353-x) · DOI 10.1038/s41592-026-03353-x
