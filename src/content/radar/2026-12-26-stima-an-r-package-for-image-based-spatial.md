---
title: "발현 데이터 왜곡 없는 이미지 기반 공간전사체 정렬 도구 STIMA"
date: 2026-12-26
kind: paper
summary: "유전자 발현 통합 없이 조직 이미지만으로 공간전사체 스팟 그리드를 정렬한다."
sourceName: "Genomics, proteomics & bioinformatics"
sourceUrl: "https://doi.org/10.1093/gpbjnl/qzag127"
journal: "Genomics, proteomics & bioinformatics"
doi: "10.1093/gpbjnl/qzag127"
authors: ["Gaya-Martín VA", "Tarazona S", "Conesa A"]
topics: ["공간전사체", "생물정보학"]
aiGenerated: true
reviewed: false
draft: false
---

공간전사체 데이터 비교 시 샘플 간 조직 형태와 방향 차이를 보정하기 위해 기존 도구들은 유전자 발현량 통합을 함께 수행하는 경우가 많았다. 이 방식은 개체별 전사체 프로파일의 독립성을 손상시킬 수 있는 한계가 존재했다. STIMA는 유전자 발현 정보에 의존하지 않고 조직 이미지에만 기반하여 공간전사체 데이터를 1:1로 정렬하는 R 패키지다.

## 무엇을 했나

- GTEM, 프로크루스테스 변환, ImageJ 플러그인을 기반으로 유전자 발현 정보와 독립된 3가지 이미지 정렬 알고리즘을 구현했다.
- 정상 인간 척수 조직 절편과 마우스 뇌 공간전사체 데이터셋을 사용해 기존 정렬 도구들과 정확도를 비교했다.
- 벤치마크 결과 STIMA가 기존 정렬 도구보다 높았으며, 3가지 접근법 중 GTEM 방식이 가장 우수한 정렬 성능을 보였다.

## 왜 눈여겨볼 만한가

발현량 데이터 통합 과정에서 발생할 수 있는 인위적인 데이터 왜곡 없이 샘플 간 공간 좌표를 비교해야 할 때 유용하다. 조직 구조를 변형하지 않고 스팟 그리드 좌표를 정밀하게 맞추므로, 샘플 고유의 전사체 데이터 독립성을 유지하면서 하위 분석을 수행하기에 적합할 것으로 보인다. 다만 이미지 해상도나 조직 절편의 손상 여부에 정렬 성능이 의존할 수 있으므로 입력 이미지 품질에 대한 사전 확인이 필요하다.

## 원문

- [Genomics, proteomics & bioinformatics](https://doi.org/10.1093/gpbjnl/qzag127) · DOI 10.1093/gpbjnl/qzag127
