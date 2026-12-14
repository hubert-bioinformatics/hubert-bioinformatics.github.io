---
title: "범유전체 기반 변이 호출 파이프라인 PanVariants"
date: 2026-12-12
kind: paper
summary: "기존 범유전체 변이 호출의 한계를 극복하고 신규 변이까지 정확히 검출한다."
sourceName: "GigaScience"
sourceUrl: "https://doi.org/10.1093/gigascience/giag105"
journal: "GigaScience"
doi: "10.1093/gigascience/giag105"
authors: ["Yi H", "Wang L", "Chen X", "Ding Y", "Carroll A", "Chang PC", "Shafin K", "Xu L"]
topics: ["시퀀싱 기술", "생물정보학"]
aiGenerated: true
reviewed: false
draft: false
---

기존 선형 참조 유전체 기반의 변이 호출은 인구집단 다양성 반영에 한계가 있었고, 기존 범유전체 기반 도구들은 그래프에 저장된 알려진 변이만 검출할 수 있었다. 본 연구에서는 알려진 변이와 신규 변이를 모두 정확하게 찾아내기 위해 k-mer 기반과 매핑 기반 방법을 통합한 PanVariants 파이프라인을 개발했다.

## 무엇을 했나

- Genome in a Bottle 샘플을 활용해 소형 변이와 구조 변이의 정확도를 기존 선형 및 범유전체 도구와 비교 평가했다.
- T2T Q100 정답 세트를 기준으로 SNV 오류를 선형 참조 방식 및 기존 범유전체 방식 대비 유의하게 줄였다.
- 임상 양성 샘플을 통해 질병 유발 변이 검출 능력을 검증하고 코호트 조인트 콜링 성능을 측정했다.

## 왜 눈여겨볼 만한가

PanVariants는 선형 참조 유전체에서 범유전체 기반으로 전환을 고민하는 연구자에게 실질적인 대안이 될 수 있다. 특히 구조 변이 검출에서 롱리드 시퀀싱에 근접한 성능을 보여주어 쇼트리드 중심의 분석 파이프라인을 개선할 때 검토해 볼 만하다. 다만, 실제 현업 파이프라인에 도입할 때는 추가적인 연산 자원과 데이터 재학습 등의 절차가 요구되는지 세부적인 확인이 필요하다.

## 원문

- [GigaScience](https://doi.org/10.1093/gigascience/giag105) · DOI 10.1093/gigascience/giag105
