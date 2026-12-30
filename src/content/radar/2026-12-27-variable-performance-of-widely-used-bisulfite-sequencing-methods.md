---
title: "라이브러리 제작 방식과 얼라이너에 따른 DNA 메틸화 분석 변동성 비교"
date: 2026-12-27
kind: paper
summary: "RRBS와 WGBS, 5종의 얼라이너 조합에 따른 DNA 메틸화 측정 차이와 데이터 필터링의 영향을 다각도로 평가했다."
sourceName: "Ecology and evolution"
sourceUrl: "https://doi.org/10.1002/ece3.74949"
journal: "Ecology and evolution"
doi: "10.1002/ece3.74949"
authors: ["Kerns EV", "Weber JN"]
topics: ["생물정보학", "NGS"]
aiGenerated: true
reviewed: false
draft: false
---

자연 집단의 DNA 메틸화 연구가 늘고 있으나 라이브러리 제작 방식과 얼라이너 조합에 따른 분석 편향 검증은 여전히 부족하다. 본 연구는 가시고기 조직과 공공 데이터를 활용해 RRBS 및 WGBS 데이터셋에서 주요 맵핑 툴 5종의 성능과 분석 결과의 일치성을 검증했다.

## 무엇을 했나

- 가시고기 간 조직의 RRBS·WGBS 리드와 다양한 종의 공공 시퀀싱 데이터를 수집하여 Bismark, HISAT-3N, BWA-meth, BiSulfite Bolt, Biscuit 5종의 얼라이너 성능을 비교했다.
- 테스트한 모든 툴이 Bismark보다 높은 맵핑 효율을 보였으나, 커버리지가 낮은 샘플에서는 최신 툴들이 메틸화 비율을 과대평가하는 현상을 확인했다.
- WGBS 전용 메틸화 부위는 인트론 및 유전자 간 부위에 주로 위치한 반면, RRBS 전용 부위는 프로모터와 엑손 영역에 집중됨을 확인했다.
- 개체 내 중간 수준 메틸화(intermediate methylation) 비율이 RRBS 데이터에서 크게 감소함을 검증하여 기능적 유의 변이 탐색 시의 특징을 밝혔다.

## 왜 눈여겨볼 만한가

관행적으로 사용되던 Bismark 중심 파이프라인에서 최신 툴로 전환할 때 시퀀싱 깊이에 따라 메틸화 수치가 왜곡될 수 있음을 지적한다. 타깃 영역 선택과 커버리지 필터링 조건이 메틸화 프로파일에 미치는 영향이 크므로, 분석 목적에 맞춘 툴 선택과 정교한 QC 기준 설정이 필요해 보인다. 효소 기반 메틸화 시퀀싱(EM-seq) 데이터셋에 대한 직접적 비교가 포함되지 않은 점은 한계로 남는다.

## 원문

- [Ecology and evolution](https://doi.org/10.1002/ece3.74949) · DOI 10.1002/ece3.74949
