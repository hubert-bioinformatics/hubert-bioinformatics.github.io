---
title: "Visium 데이터에서 RNA 스플라이싱과 UTR 조절의 공간적 편향 분석"
date: 2026-12-02
kind: paper
summary: "ReadZS와 SpliZ로 10x Visium 데이터에서 조직 위치별 스플라이싱 및 UTR 변이를 직접 발굴했다."
sourceName: "eLife"
sourceUrl: "https://doi.org/10.7554/eLife.87211"
journal: "eLife"
doi: "10.7554/eLife.87211"
authors: ["Olivieri JE", "Salzman J"]
topics: ["단일세포", "공간전사체"]
aiGenerated: true
reviewed: false
draft: false
---

공간전사체(ST) 데이터는 세포 위치별 유전자 발현량을 파악하는 데 주로 활용되지만, 계산상의 한계로 대안적 스플라이싱이나 UTR 사용 차이 같은 RNA 처리(processing) 과정을 직접 분석한 사례는 드물었다. 본 연구는 단일세포 전사체 분석용 알고리즘인 ReadZS와 SpliZ를 공간전사체 데이터에 적용하여 RNA 처리 현상의 공간적 편향을 탐색하는 프레임워크를 제시한다.

## 무엇을 했나

- 단일세포 RNA-seq 분석 도구인 ReadZS와 SpliZ를 활용해 시퀀싱 리드 단위에서 엑손 스플라이싱 및 UTR 조절 변이를 탐지하는 방식을 구현했다.
- 마우스 뇌와 신장의 공개 Visium 데이터셋에 해당 방식을 적용하고 Moran's I 지표로 공간적 자기상관관계를 계산했다.
- 기존에 알려진 Myl6의 공간적 스플라이싱 조절을 재확인했을 뿐만 아니라 Rps24, Gng13, Slc8a1, Gpx3 등 다수 유전자에서 새로운 공간적 RNA 조절 현상을 발굴했다.

## 왜 눈여겨볼 만한가

새로운 시퀀싱이나 실험 추가 없이 기존에 누적된 10x Visium 숏리드 데이터셋을 재분석하는 것만으로 isoform 수준의 공간적 불균일성을 발견할 수 있음을 보여준다. 다만 숏리드 3' 캡처 기반 데이터의 특성상 전장(full-length) isoform 구조 전체를 복원하는 데는 한계가 있어, 발굴된 변이의 기능적 검증이나 롱리드 공간전사체와의 병행 검토가 필요할 것으로 보인다.

## 원문

- [eLife](https://doi.org/10.7554/eLife.87211) · DOI 10.7554/eLife.87211
