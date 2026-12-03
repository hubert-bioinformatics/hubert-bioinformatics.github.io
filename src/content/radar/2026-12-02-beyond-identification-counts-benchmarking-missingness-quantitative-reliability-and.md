---
title: "DIA 단백체 분석 파이프라인 4종의 정량 신뢰도 및 생물학적 해석 비교"
date: 2026-12-02
kind: paper
summary: "단순 동정 수를 넘어 DIA 파이프라인별 결측값 패턴과 정량 정밀도가 하류 생물학적 결론에 미치는 영향을 평가했다."
sourceName: "bioRxiv Bioinformatics"
sourceUrl: "\nhttps://www.biorxiv.org/content/10.64898/2026.12.01.770178v1?rss=1\n"
journal: "bioRxiv Bioinformatics"
doi: "10.64898/2026.12.01.770178"
authors: ["Vadadokhau", "U.", "Choopanian", "P.", "Ramezani", "F.", "Shabanova", "A."]
topics: ["생물정보학", "오믹스"]
aiGenerated: true
reviewed: false
draft: false
---

DIA 질량분석 데이터 해석 시 단순 동정 수만으로는 소프트웨어의 실질적인 성능을 정밀하게 평가하기 어렵다. 본 연구는 AlphaDIA, DIA-NN, MaxDIA, Spectronaut 4종의 DIA 파이프라인이 결측값 구조, 정량 정밀도, 차등 발현 분석 결과에 미치는 영향을 종합적으로 검증했다.

## 무엇을 했나

- c-Jun 넉아웃 및 약물 처리가 적용된 난소암 질량분석 데이터셋을 바탕으로 4개 DIA 파이프라인의 동정 수와 결측값 패턴을 비교했다.
- 동정 겹침 분석, 발현량 의존적 변동성, Fold-Change 일치도, 유전자-처치 상호작용 분석을 통해 하류 생물학적 해석의 차이를 평가했다.
- 타깃 표적인 JUN 단백질 발현 감소량과 넉아웃 유전형 분별 성능(AUC)을 파이프라인별로 검증했다.
- DIA-NN이 가장 높은 유전형 분별 성능(AUC 0.937)과 낮은 정량 변동성을 보인 반면, Spectronaut은 데이터 완전성은 높았으나 저발현 대역에서 잔여 변동성이 크게 나타났다.

## 왜 눈여겨볼 만한가

동정 수가 많다고 해서 정량 데이터의 완전성이 담보되지 않으며, 데이터 완전성이 높다고 해서 정량 정밀도가 항상 보장되는 것은 아님을 명확히 보여준다. 4개 파이프라인 모두에서 유전자-처치 상호작용이 공통으로 유의하게 검출된 단백질 그룹이 16개에 불과할 정도로 소프트웨어 선택에 따른 하류 해석의 격차가 크다. Proteomics 데이터를 기반으로 다변량 분석이나 바이오마커 발굴을 기획할 때, 단순 동정 수보다는 연구 타깃의 발현대와 정량 정밀도 특성에 맞는 소프트웨어 선택이 우선되어야 함을 시사한다.

## 원문

- [bioRxiv Bioinformatics](
https://www.biorxiv.org/content/10.64898/2026.12.01.770178v1?rss=1
) · DOI 10.64898/2026.12.01.770178
