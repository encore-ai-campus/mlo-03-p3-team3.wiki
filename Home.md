# TMI · 클린 SNS와 통합 관제 시스템

사용자 행동·콘텐츠 데이터로 유해 콘텐츠와 비정상 활동을 감지하고, 운영자가 서비스·안전 운영은 관리자 페이지에서, 시스템 상태는 Grafana(Prometheus·Loki·Alloy)에서 관제하는 SNS 프로젝트입니다.

> 이 Wiki는 **요약과 길잡이**입니다. 기준 문서는 저장소에 있고, 내용이 다르면 저장소 문서가 맞습니다.

## 빠른 길잡이

| 알고 싶은 것 | Wiki | 저장소 기준 문서 |
| --- | --- | --- |
| 무엇을 만드나 | [[서비스 분담]] | [TMI 기획서](https://github.com/encore-ai-campus/mlo-03-p3-team3/blob/develop/docs/planning/tmi-service-spec.md) |
| 관리자 페이지에 무엇을 보여주나 | [[관리자 페이지]] | [12/18 회의록 §6](https://github.com/encore-ai-campus/mlo-03-p3-team3/blob/develop/meetings/2026-12-18.md) |
| 검색이 얼마나 빨라야 하나 | [[검색 성능 요구사항]] | `backend/app/modules/search` |
| 개발 환경과 검사 | [[개발 시작하기]] | [공통 개발 규칙](https://github.com/encore-ai-campus/mlo-03-p3-team3/blob/develop/docs/development-guide.md) |
| 이슈·PR 라벨 | [[라벨 가이드]] | [개발 가이드 · GitHub 라벨](https://github.com/encore-ai-campus/mlo-03-p3-team3/blob/develop/docs/development-guide.md#github-라벨) |
| 배포·Blue/Green·버전 | [[배포와 버전 관리]] | [개발 가이드 · 배포와 버전 관리](https://github.com/encore-ai-campus/mlo-03-p3-team3/blob/develop/docs/development-guide.md#배포와-버전-관리) |

## 현재 상태 (2026-12-18)

- 기준 기획서 v0.4, 5개 서비스 구조로 저장소 정리
- 게시글 API: `POST /api/posts`, `PATCH·DELETE /api/posts/{id}`
- GitHub Actions CI(ruff·pytest·ESLint·Vitest·build), Jenkins Blue/Green 배포
- 시스템 모니터링: Prometheus·Loki·Alloy·Grafana (관리자 페이지와 분리)
- 릴리스는 main 병합 시 `vX.Y.Z` 태그로 기록 → [Releases](https://github.com/encore-ai-campus/mlo-03-p3-team3/releases)
