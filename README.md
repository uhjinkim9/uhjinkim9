# Hi, I'm Uhjin Kim 👋

2년간 TypeScript 백엔드로 일했고, 지금은 개인 프로젝트 **Mercury Lab**이라는 이름으로 서비스를 직접 설계·배포·운영하며 **DevOps와 운영 자동화**로 영역을 넓히고 있습니다.

- 🌐 **Portfolio**: [portfolio.mercury-lab.uk](https://portfolio.mercury-lab.uk/)
- 📝 **Tech Blog**: [velog.io/@uhjinkim9](https://velog.io/@uhjinkim9/series)
- 📝 **Personal Blog**: [blog.naver.com/rtqa](https://blog.naver.com/rtqa)
- 📫 **Email**: uhjinkim9@gmail.com

---

## ⚙️ MERCURY LAB — AWS 마이그레이션 및 인프라 운영 자동화

개인 서비스(씀씀이표·푸 다이어리·통합 인증)를 NHN Cloud에서 **AWS Private k3s** 환경으로 옮기고, 배포·백업·모니터링을 자동화해 운영하고 있습니다.

| 영역 | 상태 | 핵심 구성 및 검증 내용 |
| :--- | :---: | :--- |
| **NHN → AWS k3s** | 완료 | Public Bastion(HAProxy) → Private k3s(Traefik), HTTP 308 / HTTPS 200 검증 |
| **GitOps 배포** | 완료 | GitHub Actions → GHCR → Helm Chart → Argo CD App-of-Apps (`Synced / Healthy`) |
| **PostgreSQL 백업·알림** | 완료 | DB 4개 통합(18.6) · `pg_dump` + `age` 암호화 + Cloudflare R2 보관 · `systemd` 실패 시 Discord 알림 |
| **Terraform IaC** | 완료 | Bootstrap(S3 Backend · Native Lockfile · R2 백업) + Production VPC·네트워크·보안 그룹·EC2 3대 등 운영 리소스 34개 편입 완료 · Import-only Gate 검증 및 전체 Plan No Changes 확인 |
| **독립 모니터링** | 완료 | 별도 ARM64 EC2(`t4g.small`) Prometheus · Grafana · Alertmanager · Blackbox · HTTPS 5개 프로브(`8/8 UP`) · Grafana 중단 중에도 Discord 알림 유지 검증 |
| **성능·AIOps 검증** | 완료 | 3개 서비스(`/api/metrics`) Prometheus 14일 수집 · Grafana `Service Traffic Analysis` · `API Load Test (RED)` 대시보드 · `promtool` 검증 알람(`APIHighErrorRate`, `APIHighLatency`, `ScrapeTargetDown`) · 원본 알림과 분리된 Gemini 무료 티어(`gemini-3.5-flash-lite`) `aiops-bot` 원인 분석·Fallback 구축 |
| **부하 테스트 (k6)** | 완료 | 씀씀이표 API(0.5 vCPU/512Mi) 대상 `sleep(0.1)` 82.3 req/s · p95 88.1ms · 5xx 0%, `sleep(0)` 73,526건 · 98.03 req/s · 에러 0% · p95 1.27초 및 03:58 KST AIOps Bot 실전 원인 분석 동작 확인 |
| **향후 과제** | 예정 | `/api/dashboard/balance` 병목 최적화 · 쓰기(`POST`) 부하 검증 · Loki/Alloy 중앙 로그 수집 |

### 주요 저장소
- **aws-terraform** *(Private)* — AWS 인프라 IaC(Terraform) 및 독립 모니터링 스택
- **helm-chart** *(Private)* — Argo CD App-of-Apps 기반 k3s 서비스 Helm 차트 및 GitOps 배포 매니페스트
- [**household-budget**](https://github.com/uhjinkim9/household-budget) — 공유 가계부 웹·PWA 서비스 **씀씀이표** ([바로가기](https://household-budget.mercury-lab.uk/))
- [**poo-diary**](https://github.com/uhjinkim9/poo-diary) — 배변·식단·운동·주기 컨디션 로그 PWA **Poo Diary** ([바로가기](https://poo-diary.mercury-lab.uk/))
- [**portfolio**](https://github.com/uhjinkim9/portfolio) — 인프라 아키텍처와 운영 기록을 담은 포트폴리오 웹

---

## 🛠️ Tech Stacks

**DevOps & Cloud**
<p>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=plastic&logo=amazonwebservices&logoColor=white" />
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=plastic&logo=terraform&logoColor=white" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=plastic&logo=kubernetes&logoColor=white" />
  <img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=plastic&logo=argo&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=plastic&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=plastic&logo=prometheus&logoColor=white" />
  <img src="https://img.shields.io/badge/Grafana-F46800?style=plastic&logo=grafana&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=plastic&logo=githubactions&logoColor=white" />
  <img src="https://img.shields.io/badge/k6-7D64FF?style=plastic&logo=k6&logoColor=white" />
  <img src="https://img.shields.io/badge/Jenkins-D24939?style=plastic&logo=jenkins&logoColor=white" />
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=plastic&logo=cloudflare&logoColor=white" />
</p>

**Backend & Frontend**
<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=plastic&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=plastic&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=plastic&logo=nestjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=plastic&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=plastic&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=plastic&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=plastic&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=plastic&logo=rabbitmq&logoColor=white" />
</p>

---

## 📊 GitHub Stats

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=uhjinkim9&theme=github_dark" alt="uhjinkim9 GitHub 활동 요약" />
