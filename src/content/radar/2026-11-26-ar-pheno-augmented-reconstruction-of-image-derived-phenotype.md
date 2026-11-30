---
title: "광학 바코딩 손실 세포의 영상 형질을 전사체로 예측하는 AR pheno"
date: 2026-11-26
kind: paper
summary: "실측 데이터로 학습한 ML로 바코드 오류로 누락된 단일세포의 영상 형질을 전사체 프로파일에서 예측 복원한다."
sourceName: "Small (Weinheim an der Bergstrasse, Germany)"
sourceUrl: "https://doi.org/10.1002/smll.76852"
journal: "Small (Weinheim an der Bergstrasse, Germany)"
doi: "10.1002/smll.76852"
authors: ["Kaneko T", "Tsuchida A", "Nishikawa K", "Kawasaki M", "Shintaku H"]
topics: ["오믹스", "단일세포"]
aiGenerated: true
reviewed: false
draft: false
---

단일세포 전사체와 세포 이미지 정보를 결합하는 실험 기법은 광학 바코딩의 디코딩 오류나 충돌로 인해 연결이 끊기는 세포가 대량 발생한다. 이로 인한 데이터 손실은 전체 분석의 통계적 검출력을 떨어뜨리는 원인이 된다. AR pheno는 실험적으로 연결된 소수의 세포를 학습시켜 이미지 형질 정보가 누락된 세포의 표현형을 전사체 데이터로부터 예측하는 지도학습 프레임워크다.

## 무엇을 했나

- 이미지와 전사체가 정상 연결된 단일세포 데이터를 학습시켜 미연결 세포의 영상 형질을 예측하는 지도학습 프레임워크 AR pheno를 개발했다.
- 이중 형광 단백질 측정과 유전자 발현을 동시에 다루기 위해 광-조합 인덱싱(opto-combinatorial indexing)을 개선하여 색인 용량과 측정 정확도를 높였다.
- CDK4/6 억제제를 처리한 유방암 세포 분석에서 Fucci 의사시간(pseudotime)을 예측해 분석 대상 세포를 100개에서 486개로 확장하고 G1 정지 반응 연관 경로를 선별했다.
- 파클리탁셀을 처리한 HeLa 세포에 적용해 AUC 0.69 수준으로 다핵화(multinucleation) 현상을 예측하고 관련 후보 유전자로 UQCR11을 도출했다.

## 왜 눈여겨볼 만한가

광학 바코딩 손실로 폐기되던 단일세포 데이터의 수율을 보완해 표현형 기반 전사체 분석의 통계적 검출력을 높일 수 있는 방법이다. 다만 파클리탁셀 조건의 다핵화 예측 성능이 AUC 0.69 수준에 머물러 종양 세포 종류나 약물 기전에 따라 예측 정밀도 차이가 존재할 수 있다. 또한 모델 학습을 위한 초기 실측 연결 데이터셋이 반드시 필요하므로, 이미지-전사체 멀티오믹스 데이터의 유효 세포 수를 늘리는 보조 도구로 검토해 볼 만하다.

## 원문

- [Small (Weinheim an der Bergstrasse, Germany)](https://doi.org/10.1002/smll.76852) · DOI 10.1002/smll.76852
