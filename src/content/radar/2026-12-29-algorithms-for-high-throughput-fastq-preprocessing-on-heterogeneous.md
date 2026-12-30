---
title: "FASTP 파이프라인 구조 개선을 통한 FASTQ 전처리 가속"
date: 2026-12-29
kind: paper
summary: "FASTP v1.3.3의 비동기 압축 해제와 입출력 병목을 재설계하여 WGS 데이터 처리 시간을 줄였다."
sourceName: "Journal of computational biology : a journal of computational molecular cell biology"
sourceUrl: "https://doi.org/10.1177/15578666261517258"
journal: "Journal of computational biology : a journal of computational molecular cell biology"
doi: "10.1177/15578666261517258"
authors: ["Panchev D", "Gueorguiev V", "Gabrovska K", "Simeonov S"]
topics: ["생물정보학"]
aiGenerated: true
reviewed: false
draft: false
---

숏리드 데이터 분석의 첫 단계인 FASTQ 전처리는 입출력 병목과 순차적 압축 해제 과정에서 많은 시간이 소요된다. 이 연구에서는 기존 FASTP v1.3.3의 통계 집계, gzip 압축 해제, 출력 압축 구조를 재설계한 FASTP-GPU를 제안한다. CPU 측 입출력 파이프라인을 개선하고 선택적인 GPU 연동 구조를 더해 전체 처리 시간을 단축했다.

## 무엇을 했나

- FASTP v1.3.3을 기반으로 비동기 이중 버퍼 압축 해제, 가변 통계 수집, 병렬 출력 압축 풀 및 CUDA 워프 단위 GPU 스케줄러를 구현했다.
- 6.7GB에서 41.3GB 용량의 전전체유전체(WGS) 데이터셋 4종을 구축하고 8개에서 32개 CPU 코어 조건에서 처리 성능을 검증했다.
- 개선된 CPU 빌드는 기존 FASTP 대비 벽시계 시간(wall time)을 19.5%~56.1% 단축했고, GPU 빌드는 CPU 빌드보다 3.2%~7.9%의 추가 단축을 보였다.

## 왜 눈여겨볼 만한가

성능 개선의 핵심은 GPU 가속보다 CPU 파이프라인 내 출력 압축 병렬화와 비동기 압축 해제 구조 개편에 있다. 고성능 GPU 인프라를 추가로 도입하지 않고 CPU 빌드 개선만 적용하더라도 대용량 WGS 데이터를 처리하는 기존 파이프라인의 속도를 끌어올릴 수 있을 것으로 보인다. GPU 연동으로 인한 추가 이득은 상대적으로 크지 않아 기존 CPU 클러스터 환경에 우선 적용하는 편이 현실적이다.

## 원문

- [Journal of computational biology : a journal of computational molecular cell biology](https://doi.org/10.1177/15578666261517258) · DOI 10.1177/15578666261517258
