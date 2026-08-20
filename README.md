# Private Cloud Resource Portal

## 프로젝트 개요

사내 Private Cloud 리소스의 사용신청·승인·반려·프로비저닝·만료관리 과정을 처리할 수 있는 내부 운영 포털을 구현하는 프로젝트 입니다.

## 주요 기능

- 사용자 인증 및 역할 기반 권한 제어
- VM, Database, Network Access 리소스 신청
- 팀 리더 및 인프라 운영자 승인 워크플로우
- 상태 변경 이력 관리
- 리소스 연장 요청 및 만료 관리
- 운영 대시보드
- 관리자 사용자 및 정책 관리

## 기술 스택

- Frontend: Next.js
- Backend: NestJS
- Database: PostgreSQL
- Cache: Redis
- Infra: Docker, Kubernetes
- CI/CD: GitHub Actions

## 폴더 구조

```text
private-cloud-resource-portal/
├── backend/
├── frontend/
├── docs/
├── infra/
├── docker-compose.yml
├── .env.example
└── README.md