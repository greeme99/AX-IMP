# AX-IMP

AX-IMP는 전산팀(MIS) 전용 IT 관제탑(IT Management Portal)이자 **AX-EP 개발 표준 규칙집의 관리 주체**다. AX-EP Mother 모듈(IMP·AMP·HRP) 중 하나로 시스템 상태 모니터링, 배치/연계 관제 및 표준 거버넌스를 담당한다.

## 구성

| 영역 | 위치 | 비고 |
|---|---|---|
| Backend | `services/ax-imp` | Rust 2021 · Axum · sqlx, 포트 `4110`(`127.0.0.1`) |
| Frontend | `portal/imp.html`, `portal/mother-portal.css` | 통합 포털 `:3010/imp.html` 연동 |
| DB | PostgreSQL `:15432` (`axedp`) | Mother 공용/모듈 테이블 |
| 표준 원본 | `AX-Platform/platform/apps/all-in-one-portal/dev-standards.md` | 규칙집 단일 원본 (`imp.html` 6번 탭 열람) |

## 실행 및 검증

```bash
# Rust 서비스 단위 테스트 및 기동 (:4110)
cd services/ax-imp
cargo test
PORT=4110 DATABASE_URL="postgresql://greeme:CHANGE_ME@127.0.0.1:15432/axedp" cargo run
```

공통 UI 스크립트 원본은 `AX-Platform/platform/apps/all-in-one-portal/ax-common.js`에서 관리하며, 통합 포털 반영 시 `AX-Platform`으로 동기화한다.
