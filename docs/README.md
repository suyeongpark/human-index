# Human Index 문서

프로젝트 소개와 로컬 실행 방법은 [루트 README](../README.md)를 참고하세요.

## 목차

### 요구사항 — `requirements/`

무엇을 왜 만드는지 정리합니다. 아직 작성된 문서가 없습니다.

### 구현 — `implementations/`

어떻게 만들고 운영하는지 정리합니다.

| 문서 | 내용 |
|------|------|
| [프로젝트 구조](implementations/project-structure.md) | 전체 아키텍처, 디렉토리, 데이터 수집 흐름 |
| [DB 스키마](implementations/db-schema.md) | ER 다이어그램, 테이블 정의, 설계 결정 |
| [DB 초기화 SQL](implementations/init-db.sql) | 테이블 생성 스크립트 |
| [개발 가이드](implementations/development-guide.md) | 모듈·페이지·SQL·크롤러 작성 규칙, 보안 |
| [디자인 가이드](implementations/design-guide.md) | Streamlit UI 색상, 컴포넌트, 타이포그래피 |
| [배포 가이드](implementations/deploy-guide.md) | Streamlit Cloud, GitHub Actions, launchd 운영과 트러블슈팅 |

## 상황별로 읽을 문서

- **프로젝트를 처음 볼 때:** 프로젝트 구조 → DB 스키마
- **기능을 추가할 때:** 개발 가이드, 화면 변경이 있으면 디자인 가이드
- **배포하거나 수집 장애를 확인할 때:** 배포 가이드

## 문서 추가 규칙

- 요구사항·기획은 `requirements/`, 구조·구현·운영은 `implementations/`에 둡니다.
- 문서를 추가하거나 옮기면 이 목차도 함께 수정합니다.
