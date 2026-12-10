---
title: "외부 데이터 없이 공간 고유 앵커 세포로 세포형을 분류하는 ABCT"
date: 2026-12-07
kind: paper
summary: "마커 유전자와 공간 이웃 정보를 결합해 자체 참조 프로파일을 생성하고 세포형을 주석화한다."
sourceName: "Genomics, proteomics & bioinformatics"
sourceUrl: "https://doi.org/10.1093/gpbjnl/qzag117"
journal: "Genomics, proteomics & bioinformatics"
doi: "10.1093/gpbjnl/qzag117"
authors: ["Moon J", "Yu J", "Jung S", "Seo ES", "Park WY", "Lee S"]
topics: ["단일세포", "공간전사체"]
aiGenerated: true
reviewed: false
draft: false
---

In situ 공간전사체 데이터는 패널 유전자 수가 적어 기존 scRNA-seq 참조 데이터를 이용할 때 플랫폼 간 불일치와 배치 이펙트가 발생하기 쉽다. 마커 유전자 기반 분류 역시 공간적 맥락을 반영하지 못해 희귀 세포나 종양 미세환경 해석에 한계가 있었다. 이 연구에서는 공간 이웃 정보로 신뢰도 높은 앵커 세포를 선별하고, 이를 바탕으로 자체 참조 프로파일을 만들어 세포형을 주석화하는 ABCT 알고리즘을 제안한다.

## 무엇을 했나

- 마커 유전자 발현과 공간 이웃 정보를 함께 계산하여 신뢰도가 높은 앵커 세포를 선별하는 점수 산출 로직을 개발했다.
- 선정된 앵커 세포들의 발현 프로파일을 합산해 외부 scRNA-seq 참조 데이터 없이 타깃 데이터 고유의 참조 프로파일을 생성하도록 설계했다.
- 종양 조직 분석을 위해 악성 세포를 우선 식별한 후 나머지 기질 및 면역 세포를 단계적으로 분류하는 모듈을 구현했다.
- Xenium, CosMx, MERFISH, CODEX 등 다양한 in situ 플랫폼과 유전자 패널 크기 조건에서 벤치마크를 수행해 분류 성능을 검증했다.

## 왜 눈여겨볼 만한가

외부 단일세포 참조 데이터를 가져와 통합하는 이종 플랫폼 데이터 전처리 과정을 생략할 수 있어 분석 파이프라인이 단순해진다. 커스텀 마커 목록을 직접 주입할 수 있어 패널 수가 제한된 Xenium이나 CosMx 분석 시 희귀 세포군을 정의하는 용도로 검토해 볼 만하다. 다만 앵커 세포 선택이 초기 입력 마커 정보에 의존하므로, 표적 패널 구성 단계에서 마커 유전자가 제대로 포함되어 있지 않다면 분리능이 떨어질 가능성이 있다.

## 원문

- [Genomics, proteomics & bioinformatics](https://doi.org/10.1093/gpbjnl/qzag117) · DOI 10.1093/gpbjnl/qzag117
