---
title: "STAMPseq 파이프라인으로 RNA-단백질 상호작용 분석 표준화"
date: 2026-12-05
kind: paper
summary: "bulk 및 단일세포 STAMP 데이터의 C-to-U 편집 분석과 필터링을 자동화한 Nextflow 파이프라인이다."
sourceName: "bioRxiv Bioinformatics"
sourceUrl: "\nhttps://www.biorxiv.org/content/10.64898/2026.12.04.771166v1?rss=1\n"
journal: "bioRxiv Bioinformatics"
doi: "10.64898/2026.12.04.771166"
authors: ["Sundaravadivelu", "A.", "Maniero", "L. H.", "Kofman", "E. R.", "Xu", "S."]
topics: ["생물정보학", "단일세포"]
aiGenerated: true
reviewed: false
draft: false
---

APOBEC 기반 C-to-U 서열 편집을 추적하는 STAMP 데이터 분석은 정렬부터 변이 콜링, 위양성 필터링, 클러스터링까지 개별 도구를 수동으로 연결해야 해 재현성 확보가 어려웠다. 본 연구에서는 이를 해결하기 위해 bulk와 single-cell 데이터를 모두 지원하는 통합 Nextflow 파이프라인인 nf-core/stampseq을 구축했다.

## 무엇을 했나

- RBP-STAMP와 Ribo-STAMP 실험 데이터를 bulk 및 single-cell 수준에서 처리하는 Nextflow 파이프라인을 개발했다.
- 서로 다른 두 가지 직교적 C-to-U 변이 콜링 알고리즘을 단일 인터페이스로 통합했다.
- 사용자 설정이 가능한 통합 필터링 프레임워크와 선택적 편집 클러스터 동정 기능을 구현했다.

## 왜 눈여겨볼 만한가

파편화된 분석 도구로 인해 접근성이 떨어지던 STAMP 기법을 nf-core 생태계 내에서 재현성 있게 분석할 수 있게 되었다. 단일세포 수준의 RBP 결합 부위나 번역 활성을 검증하려는 연구실에서 분석 파이프라인 구축 부담을 크게 줄여줄 것으로 보인다. 다만 시퀀싱 데이터의 노이즈와 편집 효율에 맞춰 파라미터 최적화를 선행해야 할 것으로 판단된다.

## 원문

- [bioRxiv Bioinformatics](
https://www.biorxiv.org/content/10.64898/2026.12.04.771166v1?rss=1
) · DOI 10.64898/2026.12.04.771166
