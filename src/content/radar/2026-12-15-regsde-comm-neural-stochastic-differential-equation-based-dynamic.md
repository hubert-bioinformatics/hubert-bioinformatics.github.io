---
title: "Neural SDE 기반 공간 세포 간 신호전달 추론 도구 RegSDE-Comm"
date: 2026-12-15
kind: paper
summary: "공간 확산 모델링과 하류 리굴론 활성도를 결합하여 거짓 긍정 신호전달 추론을 줄인다."
sourceName: "IEEE transactions on neural networks and learning systems"
sourceUrl: "https://doi.org/10.1109/TNNLS.2026.3757826"
journal: "IEEE transactions on neural networks and learning systems"
doi: "10.1109/TNNLS.2026.3757826"
authors: ["Gao P", "Zhang Y", "Zou Q", "Cheng Y", "Wang Z", "Xu L", "Zhang Z", "Yao Y"]
topics: ["공간전사체", "단일세포"]
aiGenerated: true
reviewed: false
draft: false
---

기존 공간전사체 기반 세포 간 신호전달 추론 도구는 단순 발현 공발현이나 고정된 공간 이웃에 의존하여 실제 신호 도달 가능성을 반영하지 못하고 하류 전사 조절 근거가 부족한 한계가 있었다. RegSDE-Comm은 Neural SDE 기반의 동적 공간 접근성 모델링과 SCENIC 기반 리굴론 활성도를 통합해 이 문제를 해결한다. 리간드-수용체 쌍의 공간 특이성과 전사 조절 지지도를 함께 계산하여 신호전달 순위를 산출한다.

## 무엇을 했나

- Neural SDE를 활용해 공간 좌표상에서 리간드 확산에 따른 동적 접근성 에지를 학습하고 SCENIC으로 전사 조절 네트워크 지지도를 추출하는 프레임워크를 구축했다.
- 9종의 생물학적 모사 데이터셋 평가에서 평균 AUC 0.794, 공간 거짓 긍정률 0.0185를 기록하며 비교 도구 대비 높은 종합 성능을 보였다.
- 사람 편도 공간전사체 데이터에 적용하여 BGC-FDC 및 BGC-Tfh 세포 축 간의 신호전달 네트워크와 하류 리굴론 근거를 성공적으로 복원했다.

## 왜 눈여겨볼 만한가

발현량 기반 공발현으로 인해 발생하는 높은 거짓 긍정을 공간 확산 모델과 하류 전사 조절 데이터로 동시에 검증한다는 점에서 실용성이 높다. scRNA-seq 기반 SCENIC 분석 결과를 공간전사체 데이터와 연계하는 분석 파이프라인에서 검토해 볼 만하다. 다만 Neural SDE 학습 과정이 포함되어 있어 대용량 공간전사체 데이터 적용 시 계산 자원 요구량을 고려할 필요가 있다.

## 원문

- [IEEE transactions on neural networks and learning systems](https://doi.org/10.1109/TNNLS.2026.3757826) · DOI 10.1109/TNNLS.2026.3757826
