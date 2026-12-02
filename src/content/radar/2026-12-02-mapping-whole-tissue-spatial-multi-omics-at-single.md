---
title: "STEP을 활용한 공간 멀티오믹스의 단일세포 해상도 통합"
date: 2026-12-02
kind: paper
summary: "조직 이미지, 공간전사체, scRNA-seq 데이터를 확률적 추론과 딥러닝으로 연동하는 컴퓨팅 프레임워크를 제안한다"
sourceName: "Nature Genetics"
sourceUrl: "https://www.nature.com/articles/s41588-026-02846-x"
journal: "Nature Genetics"
doi: "10.1038/s41588-026-02846-x"
authors: ["Zheqi Hu"]
topics: ["단일세포", "오믹스"]
aiGenerated: true
reviewed: false
draft: false
---

조직 이미지, 공간전사체, 단일세포 멀티오믹스 데이터는 각 기술마다 해상도와 측정 영역이 달라 전조직 수준에서 통합 분석하기 어려웠다. 본 연구는 이러한 데이터 간 해상도 불일치 문제를 해결하기 위해 계산 프레임워크 STEP을 개발했다. 확률적 추론과 딥러닝을 결합하여 이종의 전사체 및 오믹스 데이터를 단일세포 수준으로 연동한다.

## 무엇을 했나

- 조직학 이미지, 공간전사체, 단일세포 멀티오믹스 데이터를 통합하는 computational framework인 STEP을 개발했다.
- 확률적 추론(probabilistic inference) 기법을 적용해 이종 데이터 플랫폼 간 해상도 차이를 보정했다.
- 딥러닝 알고리즘을 결합하여 전조직 영역에 걸쳐 단일세포 해상도의 멀티오믹스 프로파일을 매핑했다.

## 왜 눈여겨볼 만한가

Visium이나 널찍한 영역을 다루는 공간 데이터는 스팟 내 여러 세포가 섞이는 한계가 있어 scRNA-seq과의 정교한 deconvolution 또는 맵핑이 필수적이다. STEP은 별도의 추가 실험 기법 없이 기존에 확보된 멀티오믹스 및 조직 이미지 데이터를 컴퓨팅 알고리즘으로 통합할 수 있는 대안을 제시한다. 다만 계산 모델 특성상 입력 데이터의 품질과 참조 단일세포 데이터 세트의 완전성에 의존할 가능성이 있으므로 실제 적용 시 조직 유형별 검증이 필요해 보인다.

## 원문

- [Nature Genetics](https://www.nature.com/articles/s41588-026-02846-x) · DOI 10.1038/s41588-026-02846-x
