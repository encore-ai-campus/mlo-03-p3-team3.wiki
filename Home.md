# TMI · 클린 SNS와 통합 관제 시스템

사용자 행동·콘텐츠 데이터로 유해 콘텐츠와 비정상 활동을 감지하고, 운영자가 서비스·안전 운영은 관리자 페이지에서, 시스템 상태는 Grafana(Prometheus·Loki·Alloy)에서 관제하는 SNS 프로젝트입니다.

> 이 Wiki는 **요약과 길잡이**입니다. 기준 문서는 저장소에 있고, 내용이 다르면 저장소 문서가 맞습니다.

## 빠른 길잡이

| 알고 싶은 것 | Wiki | 저장소 기준 문서 |
| --- | --- | --- |
| 무엇을 만드나 | [[서비스 분담]] | [TMI 기획서](https://github.com/encore-ai-campus/mlo-03-p3-team3/blob/develop/docs/planning/tmi-service-spec.md) |
| 관리자 페이지에 무엇을 보여주나 | [[관리자 페이지]] | [12/18 회의록 §6](https://github.com/encore-ai-campus/mlo-03-p3-team3/blob/develop/meetings/2026-12-18.md) |
| 검색이 얼마나 빨라야 하나 | [[검색 성능 요구사항]] | [검색 구조](https://github.com/encore-ai-campus/mlo-03-p3-team3/blob/develop/docs/design/search-architecture.md) |
| 개발 환경과 검사 | [[개발 시작하기]] | [공통 개발 규칙](https://github.com/encore-ai-campus/mlo-03-p3-team3/blob/develop/docs/development-guide.md) |
| 이슈·PR 라벨 | [[라벨 가이드]] | [개발 가이드 · GitHub 라벨](https://github.com/encore-ai-campus/mlo-03-p3-team3/blob/develop/docs/development-guide.md#github-라벨) |
| 배포·Blue/Green·버전 | [[배포와 버전 관리]] | [개발 가이드 · 배포와 버전 관리](https://github.com/encore-ai-campus/mlo-03-p3-team3/blob/develop/docs/development-guide.md#배포와-버전-관리) |

## 현재 상태 (2026-12-23, v0.11.0)

- 회원, 게시물, 댓글과 답글, 사람 태그, 추천 피드, 검색, 알림, 채팅, 사진 업로드를 운영 중
- 검색: Elasticsearch로 글을 찾고 MariaDB에서 원문 확인
- GitHub Actions CI(ruff·pytest·ESLint·Vitest·build), Jenkins Blue/Green 배포
- 시스템 모니터링: Prometheus·Loki·Alloy·Grafana (관리자 페이지와 분리)
- 버전별 변경 내용 → [Releases](https://github.com/encore-ai-campus/mlo-03-p3-team3/releases)

## 최근 작업 요약 (2026-12-23)

- **검색 부하 테스트**: 최대 처리량이 초당 3.2건에서 25건으로 증가(ES, 확인한 값). 같은 조건의 MariaDB는 약 12.5건 → [[검색 성능 요구사항]]
- **검색 멈춤 해결**: 24명 이상이 동시에 검색하면 30초씩 멈추던 문제를 v0.11.0에서 수정([#209](https://github.com/encore-ai-campus/mlo-03-p3-team3/issues/209))
- **남은 일**: ELK 전환과 새 글 자동 반영([#144](https://github.com/encore-ai-campus/mlo-03-p3-team3/issues/144)), 요청 55건 이상이 몰릴 때의 멈춤([#216](https://github.com/encore-ai-campus/mlo-03-p3-team3/issues/216))
- **데이터 이관(12-22)**: 수집 데이터(가명 계정 `bs_*` 약 1.6만, 사진 게시물 1.8만, 영상 2.4천, 프로필)를 운영 DB·스토리지에 반영. 필터링에서 걸러진 데이터는 넣지 않음
