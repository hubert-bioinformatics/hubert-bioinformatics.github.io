---
title: "GeoMx DSP 공간전사체 분석 전 과정을 모듈화한 파이프라인 프로토콜"
date: 2026-12-23
kind: paper
summary: "메타데이터 QC부터 DEG, 공간 디콘볼루션까지 YAML 설정으로 수행하는 GeoMx 분석 프로토콜이다."
sourceName: "STAR protocols"
sourceUrl: "https://doi.org/10.1016/j.xpro.2026.105071"
journal: "STAR protocols"
doi: "10.1016/j.xpro.2026.105071"
authors: ["Thompson M", "Johnson E", "Ecclestone GB", "Edmondson JA", "Saur D", "Walsh N", "Jamieson NB", "Costello E"]
topics: ["생물정보학", "전사체"]
aiGenerated: true
reviewed: false
draft: false
---

GeoMx DSP 기반 공간전사체 데이터 분석은 ROI 메타데이터 정제와 QC, 정규화 기준 설정 등 단계별 처리 방식이 표준화되어 있지 않아 파이프라인 구축이 까다롭다. 본 연구에서는 췌장관선암 코호트의 Whole Transcriptome Atlas 데이터를 바탕으로 전처리부터 하위 분석까지 체계화한 프로토콜을 제시한다. YAML 헤더 제어 방식을 도입하여 연구자가 자신의 GeoMx 코호트 데이터에 쉽게 맞춤형 분석을 적용할 수 있다.

## 무엇을 했나

- 췌장관선암 코호트의 NanoString GeoMx DSP NGS Whole Transcriptome Atlas 데이터를 다루는 전체 분석 프로토콜을 작성했다.
- 메타데이터 큐레이션부터 QC, 정규화, 탐색적 데이터 분석, DEG 도출로 이어지는 단계별 워크플로를 구체화했다.
- 하위 분석 단계로 경로 농축 분석과 옵션형 공간 디콘볼루션 절차를 파이프라인에 포함했다.
- 모든 분석 단계를 YAML 헤더 파일로 설정할 수 있게 구성하여 연구자가 소유한 GeoMx DSP 데이터셋에 모듈형으로 재사용할 수 있게 했다.

## 왜 눈여겨볼 만한가

GeoMx DSP 데이터를 분석할 때 연구자마다 다르게 적용하던 QC 및 정규화 기준을 YAML 기반 모듈형 파이프라인으로 일관되게 적용할 수 있다. 특히 췌장암처럼 간질과 종양 세포가 복잡하게 얽힌 조직에서 공간 디콘볼루션까지 연계되는 일련의 스크립트를 재현성 있게 돌려볼 때 유용하다. 다만 초록상 NanoString GeoMx WTA 플랫폼 데이터 분석에 맞춰진 파이프라인이므로, Visium이나 Xenium 등 세포 해상도가 다른 플랫폼 데이터에 그대로 적용하기는 어려울 것으로 보인다.

## 원문

- [STAR protocols](https://doi.org/10.1016/j.xpro.2026.105071) · DOI 10.1016/j.xpro.2026.105071
