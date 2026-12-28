---
title: "타깃 시퀀싱 위상 데이터 표준화 포맷 PMO 개발"
date: 2026-12-26
kind: paper
summary: "앰플리콘 및 MIP 타깃 데이터 저장과 파이프라인 통합을 위한 JSON 기반 표준 규격과 처리 도구를 제공한다."
sourceName: "Bioinformatics (Oxford, England)"
sourceUrl: "https://doi.org/10.1093/bioinformatics/btag958"
journal: "Bioinformatics (Oxford, England)"
doi: "10.1093/bioinformatics/btag958"
authors: ["Hathaway NJ", "Murie K", "Murphy M", "Simkin A", "Amaya-Romero J", "Hubbard A", "Briggs J", "Aranda-Díaz A"]
topics: ["생물정보학"]
aiGenerated: true
reviewed: false
draft: false
---

앰플리콘이나 MIP 기반 타깃 시퀀싱 데이터가 급증하고 있으나 위상화된 마이크로해플로타입을 저장하는 표준 규격이 없어 데이터 공유에 어려움이 있었다. 본 연구에서는 이를 해결하기 위해 포괄적인 메타데이터와 위상 정보를 정형화된 구조로 저장하는 PMO 규격을 제안한다. 이를 통해 커스텀 스크립트에 의존하던 앰플리콘 분석 환경의 상호운용성을 높이고자 했다.

## 무엇을 했나

- JSON을 기본 저장 형식으로 지정하여 시작과 끝 위치가 정의된 마이크로해플로타입 데이터를 손실 없이 표현하는 PMO 규격을 정의했다.
- 필수 필드를 최소화하고 검증된 온톨로지 기반의 선택 필드를 구성하여 확장성을 높였다.
- PMO 생성, 조작, 검증 및 포맷 변환을 돕는 파이썬 패키지 pmotools-python과 웹 기반 애플리케이션을 개발했다.
- 플라스모디움, 아노펠레스, 대장균, 황색포도상구균 데이터셋에 적용하여 포맷의 범용성을 확인했다.

## 왜 눈여겨볼 만한가

커스텀 포맷이나 텍스트 파일 형태로 파편화되어 관리되던 앰플리콘 및 MIP 타깃 시퀀싱 위상 데이터를 통합 관리하는 데 유용할 수 있다. 널리 쓰이는 JSON 구조라 분석 파이프라인 간 연동이나 웹 기반 데이터베이스 구축 시 도입을 검토해 볼 만하다. 다만 기존 VCF 중심의 생태계에 완전히 정착하려면 기존 분석 도구들과의 추가적인 변환 연동 작업이 수반되어야 한다.

## 원문

- [Bioinformatics (Oxford, England)](https://doi.org/10.1093/bioinformatics/btag958) · DOI 10.1093/bioinformatics/btag958
