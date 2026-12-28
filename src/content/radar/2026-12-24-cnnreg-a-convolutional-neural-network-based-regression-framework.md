---
title: "bulk RNA-seq 세포 조성 추정을 위한 CNN 회귀 프레임워크"
date: 2026-12-24
kind: paper
summary: "의사단일세포 데이터 비교와 TCGA GBM 코호트 분석으로 세포 상태 비율과 예후의 연관성을 제시한다."
sourceName: "Bioinformatics (Oxford, England)"
sourceUrl: "https://doi.org/10.1093/bioinformatics/btag955"
journal: "Bioinformatics (Oxford, England)"
doi: "10.1093/bioinformatics/btag955"
authors: ["Wang X", "Chen D", "Liu Y", "Chen X", "Tsai W", "Zhou S", "Wickland DP", "İş Ö"]
topics: ["전사체", "생물정보학"]
aiGenerated: true
reviewed: false
draft: false
---

bulk RNA-seq 데이터에서 정확한 세포 조성을 추정하는 deconvolution 분석은 복잡한 노이즈와 생물학적 변동성으로 인해 알고리즘별 성능 차이가 컸다. 특히 딥러닝 기반 회귀 접근법은 블랙박스 모델이라는 인식 때문에 제한적으로 검토되어 왔다. 본 연구진은 CNN 기반 회귀 프레임워크인 CNNreg를 개발하여 기존 대중적 도구들과 비교 검증하고 실제 TCGA GBM 데이터에 적용했다.

## 무엇을 했나

- bulk RNA-seq 데이터에서 세포 유형 비율을 추정하기 위해 합성곱 신경망 기반의 회귀 프레임워크인 CNNreg를 개발했다.
- GBM, 정상 뇌, PBMC 등의 pseudo-bulk 데이터셋에서 BayesPrism, CIBERSORTx, dtangle, Scaden과 Pearson 상관계수 및 NRMSE를 비교 평가했다.
- TCGA GBM 환자 코호트에 적용하여 MES-like 종양 세포 비율이 높을수록 무진행 생존 기간(PFI)이 짧아지는 임상적 연관성을 확인했다.

## 왜 눈여겨볼 만한가

deconvolution 분야에서 모든 데이터 조건에 압도적인 단일 툴은 없으므로, CNNreg는 Scaden이나 BayesPrism 이외에 검토할 수 있는 유용한 딥러닝 대안이 된다. 노이즈 수준에 따라 타 알고리즘 대비 우위를 보이는 상황이 달라지므로 분석 대상 조직의 특성에 맞춘 사전 벤치마킹이 필요하다. bulk 데이터 기반의 종양 미세환경 및 세포 상태별 예후 예측 스크리닝 단계에서 적용을 검토해 볼 만하다.

## 원문

- [Bioinformatics (Oxford, England)](https://doi.org/10.1093/bioinformatics/btag955) · DOI 10.1093/bioinformatics/btag955
