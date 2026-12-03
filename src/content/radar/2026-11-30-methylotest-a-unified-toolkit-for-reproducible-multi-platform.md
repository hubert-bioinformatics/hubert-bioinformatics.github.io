---
title: "마이크로어레이와 NGS 메틸화 데이터를 통합 분석하는 R 패키지 mETHYLotest"
date: 2026-11-30
kind: paper
summary: "EPIC 어레이부터 WGBS, EM-seq, 롱리드까지 서로 다른 데이터 구조와 QC 절차를 R 기반으로 표준화했다."
sourceName: "Bioinformatics (Oxford, England)"
sourceUrl: "https://doi.org/10.1093/bioinformatics/btag884"
journal: "Bioinformatics (Oxford, England)"
doi: "10.1093/bioinformatics/btag884"
authors: ["Doldi N", "Nitschké P", "de Dieuleveult M", "Lombardi EP"]
topics: ["생물정보학", "시퀀싱 기술"]
aiGenerated: true
reviewed: false
draft: false
---

DNA 메틸화 연구는 EPIC 어레이, WGBS, EM-seq, 롱리드 시퀀싱 등 사용 플랫폼에 따라 분석 도구와 데이터 형식이 파편화되어 있었다. 이로 인해 분석 환경 구축 부담이 늘어나고 연구 간 재현성을 확보하기 어려웠다. 본 연구에서는 기존 Bioconductor 엔진을 활용해 QC부터 시그니처 평가 및 리포팅까지 통합한 R 패키지 mETHYLotest를 개발했다.

## 무엇을 했나

- ChAMP 기반의 EPIC 어레이 모듈과 methylKit 기반의 NGS(WGBS, EM-seq, 롱리드) 모듈을 단일 패키지로 구성했다.
- EPIC 어레이 데이터를 바탕으로 메틸화 시그니처 점수를 산출하는 Episignatures 모듈을 포함했다.
- 프로젝트 설정, QC 체크포인트 통일, 결과 검증, HTML 보고서 생성을 통합해 워크플로우를 표준화했다.
- Shiny 기반 대시보드와 스크립트 파이프라인을 모두 지원하며 기존 Bioconductor 객체와의 호환성을 유지했다.

## 왜 눈여겨볼 만한가

새로운 통계 알고리즘을 추가하기보다는 기존에 검증된 ChAMP와 methylKit을 다듬어 분석 재현성을 높이는 데 주안점을 둔 운용 중심 툴킷이다. 어레이와 NGS, 롱리드 데이터를 함께 다루는 멀티플랫폼 분석 환경에서 파이프라인 파편화와 QC 기준 불일치 문제를 줄이는 데 유용할 것으로 보인다. 다만 기존 Bioconductor 구조를 래핑한 형태이므로 세부 파라미터 튜닝이 필요한 대규모 custom NGS 데이터셋에서는 하부 패키지 직접 제어 대비 제약이 있을 수 있다.

## 원문

- [Bioinformatics (Oxford, England)](https://doi.org/10.1093/bioinformatics/btag884) · DOI 10.1093/bioinformatics/btag884
