---
title: "참조 유전체 없이 k-mer로 RNA-seq 변이와 신규 전사체를 발굴하는 KITE"
date: 2026-12-09
kind: paper
summary: "kCount·kFilter·kML 모듈로 raw 데이터에서 변이와 미주석 표지자를 직접 추출해 예측 정확도 96%를 달성했다."
sourceName: "NAR genomics and bioinformatics"
sourceUrl: "https://doi.org/10.1093/nargab/lqag144"
journal: "NAR genomics and bioinformatics"
doi: "10.1093/nargab/lqag144"
authors: ["Silva R", "Riedel C", "Amico M", "Bessière C", "Guibert B", "Sennaoui C", "Boureux A", "Ruffle F"]
topics: ["전사체", "생물정보학"]
aiGenerated: true
reviewed: false
draft: false
---

기존 레퍼런스 기반 RNA-seq 분석은 미주석 스플라이스 변이나 미세 염기 변이 등 유전체 주석에 포함되지 않은 변화를 포착하기 어렵다. KITE는 raw RNA-seq 서열에서 레퍼런스 없이 직접 k-mer를 카운팅하고 기계학습으로 주요 표지자를 선별하는 분석 흐름을 제시한다. 파이프라인 전체에서 k-mer 단위를 유지함으로써 정규 전사체와 비정규적 전사 변화를 편향 없이 탐지하도록 구성했다.

## 무엇을 했나

- 고효율 k-mer 카운팅(kCount), 출현 빈도 기반 필터링(kFilter), SHAP 기반 기계학습(kML)으로 구성된 3단계 reference-free 파이프라인을 개발했다.
- 5개 AML 코호트의 1,298개 RNA-seq 데이터를 사용하여 NPM1 변이 상태 예측 성능을 평가했다.
- 기존 차등 발현 유전자(DEG) 분석 기반 워크플로우보다 높은 96%의 변이 예측 정확도를 보였다.
- NPM1 변이 서열 자체뿐만 아니라 NPM1 변이와 공존하는 RPL27A 결손 전사체 신호까지 성공적으로 발굴했다.

## 왜 눈여겨볼 만한가

기존 DEG 패러다임에서 놓치기 쉬운 non-canonical 전사체나 시퀀스 수준 변이를 별도의 정밀 Alignment 없이 탐색할 때 유용하다. 암 전사체 분석이나 미주석 영역의 바이오마커 발굴 프로젝트에서 주석에 의존하지 않는 1차 스크리닝 도구로 검토할 만하다. 다만 노이즈 k-mer 선별 기준의 범용성과 대규모 데이터셋 처리 시 메모리 요구량에 대해서는 자체 파이프라인 적용 전 실증 검증이 필요해 보인다.

## 원문

- [NAR genomics and bioinformatics](https://doi.org/10.1093/nargab/lqag144) · DOI 10.1093/nargab/lqag144
