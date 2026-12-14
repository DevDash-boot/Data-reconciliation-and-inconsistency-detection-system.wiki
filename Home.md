# Recon — 결제·주문 데이터 대조 및 불일치 탐지

결제 내역(PortOne)과 내부 주문을 대조해 누락·중복·값 불일치를 찾고, 처리 상태까지 관리하는 백엔드 시스템입니다.

## 현재 상태 (2026-12-14)
- M1~M6 과 웹 화면을 마쳤고 열린 이슈가 없습니다.
- 테스트 251개 통과, 라인 커버리지 87%.
- 실행 방법: [README](https://github.com/DevDash-boot/Data-reconciliation-and-inconsistency-detection-system/blob/main/README.md)
- 전체 이력과 확인하지 못한 것: [프로젝트 전체 기록](https://github.com/DevDash-boot/Data-reconciliation-and-inconsistency-detection-system/blob/main/docs/PROJECT-RECORD.md)

## 목차
1. [프로젝트 개요](1.-프로젝트-개요)
2. [도메인 정의](2.-도메인-정의)
3. [요구사항](3.-요구사항)
4. [아키텍처](4.-아키텍처)
5. [ERD & 테이블 설계](5.-ERD-&-테이블-설계)
6. [대조 알고리즘](6.-대조-알고리즘)
7. [성능 측정 기록](7.-성능-측정-기록)
8. [의사결정 기록](8.-의사결정-기록)
9. [트러블슈팅](9.-트러블슈팅)
10. [프로젝트 회고](10.-프로젝트-회고)
11. [AI 보조 기능](11.-AI-보조-기능)

이 위키는 저장소의 [docs/wiki-pages](https://github.com/DevDash-boot/Data-reconciliation-and-inconsistency-detection-system/tree/main/docs/wiki-pages) 원고를 옮긴 것입니다. 고칠 때는 원고를 먼저 고칩니다.
