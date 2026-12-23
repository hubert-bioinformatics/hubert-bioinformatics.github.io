---
title: "단일세포 파운데이션 모델 경량화 프레임워크 scHLC"
date: 2026-12-21
kind: paper
summary: "scGPT와 scFoundation의 파라미터를 20%대로 줄이면서 다운스트림 성능을 유지했다."
sourceName: "PLoS computational biology"
sourceUrl: "https://doi.org/10.1371/journal.pcbi.1015027"
journal: "PLoS computational biology"
doi: "10.1371/journal.pcbi.1015027"
authors: ["Shi E", "Xie Y", "Sun J", "Qin X", "Qiao G", "Wang G", "Li Y"]
topics: ["오믹스", "단일세포"]
aiGenerated: true
reviewed: false
draft: false
---

scGPT나 scFoundation 같은 단일세포 파운데이션 모델은 파라미터가 비대해 배포와 파인튜닝 비용이 높다는 문제가 있다. 이 연구는 모델 구성 요소별 압축 가능성의 차이를 반영한 이종 저랭크 압축 프레임워크 scHLC를 제안한다. 파라미터 공간의 구조적 잉여성을 활용해 생물학적 신호를 유지한 채 모델을 경량화했다.

## 무엇을 했나

- 구성 요소별 저랭크 분해와 활성화 기반 보존, 적응형 랭크 할당을 결합한 압축 프레임워크 scHLC를 구축했다.
- scGPT와 scFoundation에 적용하여 파라미터 수를 각각 원본의 24.20%와 21.28% 수준으로 감소시켰다.
- 세포형 주석, 배치 통합, 약물 반응 및 교란 예측 등 5개 다운스트림 태스크에서 원본 성능의 94% 이상을 유지했다.
- 세포 집단 구조는 잘 보존되었으나 미세한 유전자 교란이나 약물 반응 신호는 랭크 감소에 민감하게 반응함을 확인했다.

## 왜 눈여겨볼 만한가

고성능 GPU 자원이 부족한 환경에서 단일세포 파운데이션 모델을 로컬에 서빙하거나 파인튜닝할 때 온프레미스 자원 부담을 대폭 줄일 수 있다. 다만 약물 반응이나 perturbation 예측처럼 미세한 전사체 변화를 포착해야 하는 분석에서는 정보 손실이 발생할 수 있어 목적별 검토가 필요해 보인다.

## 원문

- [PLoS computational biology](https://doi.org/10.1371/journal.pcbi.1015027) · DOI 10.1371/journal.pcbi.1015027
