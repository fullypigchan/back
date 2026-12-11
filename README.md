# 🎯 TRY-CATCH — Back-End

기업이 단계별 체험 프로그램(하루 체험 → 인턴 → 계약직 → 정규직)을 등록하고, 구직자가 체험으로 실무 경험을 쌓는 **체험 기반 취업 플랫폼**의 Spring Boot 서버입니다.

> 팀 레포 [gb-team-try-catch/back](https://github.com/gb-team-try-catch/back)의 fork입니다.

| | |
| --- | --- |
| **유형** | 팀 프로젝트 · 백엔드 담당 (2026.02, 코리아IT 아카데미) |
| **담당** | 회원(로그인 · 개인/기업 가입 · 카카오 · SMS 인증) · 마이페이지 · 알림 · 별 포인트 |

## 🛠️ Tech Stack

- **Backend** — Java 17, Spring Boot 3.5, Thymeleaf
- **Persistence** — MyBatis, MySQL 8.0 (63 tables)
- **External** — Kakao 로그인, SOLAPI(SMS 인증), BootPay(결제), Spring Mail
- **Infra** — AWS EC2

## ⚙️ 담당 구현

| 도메인 | 구현 내용 |
| --- | --- |
| 회원 | 개인·기업 회원가입과 로그인, 카카오 간편 가입, SOLAPI 휴대폰 인증번호 발송·확인 |
| 마이페이지 | 프로필 요약, 회원정보 수정, 체험 지원 현황(상태 필터 · 지원 취소), 회원 탈퇴 |
| 알림 | 알림 목록(날짜별 그룹 · 유형 필터), 인터셉터로 모든 페이지 헤더에 알림 데이터 주입 |
| 별 포인트 | BootPay 결제 충전, 충전 내역, 구매 취소 |
| 공통 | 공통 예외 처리, MyBatis 타입 핸들러, DB 테이블 설계 |

Controller → Service → DAO → Mapper(XML) 계층 구조이며, 화면 요청은 DTO, DB 매핑은 VO로 분리했습니다.

## 🔗 Related

- 프론트(퍼블리싱): [front](https://github.com/fullypigchan/front)
- 배포본(Oracle Cloud + TiDB, AI 추천·RAG 상담봇): [trycatch-oracle](https://github.com/fullypigchan/trycatch-oracle)
