## 안녕하세요, 김재억입니다

Kubernetes ML·GPU 플랫폼 엔지니어. 폐쇄망 GPU 클러스터를 구축·운영하고, 분산 학습 성능 문제를 로그와 카운터로 추적합니다.

*증거로 원인을 확정하고, 실측으로 기준을 정한다.*

![CKA](https://img.shields.io/badge/CKA-Kubernetes%20Administrator-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![NCA-AIIO](https://img.shields.io/badge/NVIDIA-NCA--AIIO%20AI%20Infrastructure%20%26%20Operations-76B900?style=for-the-badge&logo=nvidia&logoColor=white)

### 소개

- 웹·풀스택 개발 약 8년 뒤 GPU 인프라로 옮겨 3년째 Kubernetes GPU 클러스터를 다루고 있습니다.
- 지금 하는 일:
  - B300 InfiniBand 클러스터에서 분산 학습 통신 문제 추적 (NCCL, GPUDirect RDMA)
  - GPU 공유와 대기열 기준을 실측으로 정하기 (HAMi, Volcano, Kueue)
  - 폐쇄망 오프라인 설치와 백업·재해 복구(DR) 절차 표준화 (k0s, Velero, CloudNativePG)

### 한 일

- **분산 학습 통신 복구**: InfiniBand를 쓰지 못하고 소켓으로 넘어가 약 600배 느려진 학습을 NCCL 로그와 IB 포트 카운터로 확정, all-reduce busbw 0.3 → 179.5 GB/s
- **GPU 공유 운영 기준**: HAMi 실측으로 "단일 GPU 작업은 공유, 분산 학습은 GPU 한 장 단위 배타 할당" 기준 수립, 동시 시작 때 사용량 제한이 빠지던 사례 15건 → 0건
- **GPU 전력 절감 에이전트(Perigee)**: 작업마다 전력 상한을 자동 조절하는 Kubernetes 에이전트 공동 개발(Go·Python)
- **폐쇄망 운영 체계**: 고객사 클러스터 7개(GPU 70장 이상)의 반복 장애를 설치 전 점검 항목과 복구 절차로 표준화

### 오픈소스 기여

| 저장소 | 내용 |
|---|---|
| [NVIDIA/deepops](https://github.com/NVIDIA/deepops) | DGX B300 Slurm 구축 중 찾은 결함 13건 반영 (epilog 정리 범위, NHC sshd 판별 등) |
| [Project-HAMi/volcano-vgpu-device-plugin](https://github.com/Project-HAMi/volcano-vgpu-device-plugin) | #119 `gpuMemoryFactor` 를 명령줄 기본값이 덮어써 vGPU 메모리가 0으로 잡히던 결함 수정 |
| [k0sproject/k0sctl](https://github.com/k0sproject/k0sctl) | #1211 SSH 인증 재시도 결함 수정 |

### 기술

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![NVIDIA](https://img.shields.io/badge/NVIDIA%20GPU-76B900?style=flat-square&logo=nvidia&logoColor=white)
![InfiniBand](https://img.shields.io/badge/InfiniBand%20%2F%20RDMA-555555?style=flat-square)
![Slurm](https://img.shields.io/badge/Slurm-0B3D91?style=flat-square)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

### 자격증

- **CKA**: Certified Kubernetes Administrator (2025)
- **NCA-AIIO**: NVIDIA-Certified Associate: AI Infrastructure and Operations (2026)

### 링크

- [LinkedIn](https://www.linkedin.com/in/kim-jea-eok-16b464143/)

[![GitHub Stats](https://github-stats-extended.vercel.app/api?username=100milliongold&show=prs_merged,prs_reviewed,contributions&show_icons=true&include_all_commits=true&theme=ambient_gradient)](https://github.com/100milliongold)
