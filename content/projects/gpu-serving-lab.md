---
title: "gpu-serving-lab"
summary: "OpenStack·Kubernetes 기반 GPU 서빙 인프라 구축 및 장애 복구·성능 격리 검증"
description: "단일 GPU 홈랩에서 LLM 서빙, 관측 가능성, DNS 장애 대응과 멀티테넌시 성능 간섭을 실측한 인프라 엔지니어링 사례"
techTags: ["OpenStack", "Kubernetes", "NVIDIA GPU", "vLLM", "Prometheus", "Grafana", "Python", "Docker"]
date: 2026-11-03
thumbnail: "/images/og-default.svg"
cover: "/images/og-default.svg"
repo: "https://github.com/swlee3306/gpu-serving-lab"
draft: false
---

## 해결하려는 문제

GPUaaS / LLMaaS 플랫폼을 운영하려면 GPU를 Kubernetes 리소스로 제공하는 것뿐 아니라, 서비스의 용량 한계, 장애 시 의존성, 테넌트 간 성능 간섭을 파악해야 합니다. 소비자용 GPU 한 장을 활용해 실제 서빙 환경을 구성하고, 부하 및 장애를 주입하여 운영 관점의 설계 가정과 한계를 검증했습니다.

개인 홈랩 프로젝트이며 상용 운영 환경의 성과가 아닙니다. 실험 환경 구성, 명령 실행, 결과 확인과 기술적 의사결정을 수행하고, AI 코딩 도구를 활용해 실험 코드·문서를 작성하고 검토했습니다.

## 실험 환경 및 아키텍처

| 구분 | 구성 |
| --- | --- |
| 제어 영역 | OpenStack VM 위의 단일 k3s 컨트롤 플레인 |
| 실행 영역 | Ubuntu 24.04 물리 GPU 워커, RTX 4070 Ti SUPER 16GB |
| GPU 연동 | NVIDIA Container Toolkit, NVIDIA Device Plugin, RuntimeClass |
| 추론 서비스 | vLLM, OpenAI 호환 API, Qwen 계열 모델 |
| 관측 | DCGM Exporter, vLLM Metrics, Prometheus, Grafana |
| 테넌트 정책 | Namespace, ResourceQuota, NetworkPolicy, RBAC, Pod Security Admission |
| 실험 도구 | Python 부하 생성기, Shell 스크립트, Kubernetes YAML |

```text
OpenStack VM                     Physical GPU Worker
+----------------------+         +--------------------------+
| k3s Control Plane    |---------| k3s Agent                |
| CoreDNS replica      |         | CoreDNS replica          |
+----------------------+         | NVIDIA Device Plugin     |
                                 | RTX 4070 Ti SUPER 16GB    |
                                 | vLLM workloads           |
                                 +--------------------------+
                                 GPU host: DCGM Exporter,
                                 Prometheus / Grafana
```

아키텍처는 실험 단계에서 구성한 논리 구조입니다. CoreDNS 분산 배치는 장애 개선 시험의 구성이고, 관측 스택은 GPU 호스트에 배치했습니다. 여러 실험 단계의 구성을 항상 동시에 운영했다는 의미는 아닙니다.

## 주요 측정 결과

| 실험 | 실제 측정 결과 |
| --- | --- |
| 컨트롤 플레인 VM 장애 중 DNS | CoreDNS 2개 + Local 정책 적용 후 90초 동안 93/93건 성공 |
| vLLM 컨테이너 강제 중지 후 복구 | 개선 전 5분 이상 기동 실패 → 개선 후 약 55초에 `/health` HTTP 200 |
| GPU time-slicing 간섭 | 피해 테넌트 p50 1.44초 → 3.06~3.07초, 처리량 약 46% 감소 |
| 공유 vLLM 우선순위 스케줄링 | FCFS 대비 피해 테넌트 p50 5.88초 → 2.51초(약 57% 감소) |
| 현실적 추론 부하 | 혼합 길이·포아송 도착 조건에서 약 1,300 tok/s 포화, KV cache 99.6% |

### 1. Kubernetes GPU 리소스 연동 및 장애 복구

NVIDIA Device Plugin을 이용해 물리 GPU를 `nvidia.com/gpu` 확장 리소스로 노출하고, NVIDIA RuntimeClass를 통해 vLLM 파드를 기동했습니다. Time-slicing으로 GPU 자원 공유를 구성하고 시험 종료 후 물리 GPU 리소스 수를 원복했습니다.

컨트롤 플레인 VM을 중단하자 이미 실행 중이던 파드는 서비스를 유지했지만, 재시작한 vLLM 컨테이너는 모델 캐시 확인 과정에서 DNS 조회 실패로 5분 넘게 기동하지 못했습니다.

CoreDNS를 두 노드에 분산한 후에도 DNS 요청 일부가 실패했습니다. `iptables-save`에서 장애 노드의 DNS 엔드포인트가 kube-proxy 규칙에 남아 있는 것을 확인했고, `kube-dns` Service의 `internalTrafficPolicy: Local`을 적용해 워커가 로컬 DNS 엔드포인트를 사용하도록 변경했습니다.

| 구성 | DNS 성공 / 전체 | 관찰 성공률 |
| --- | ---: | ---: |
| CoreDNS 1개(컨트롤 플레인 VM) | 3/25 | 12.0% |
| CoreDNS 2개(노드별 1개) | 24/41 | 58.5% |
| CoreDNS 2개 + Local 정책 | 93/93 | 100% |

각 구성은 90초간의 단일 장애 관찰이며 조회 타임아웃 때문에 표본 수가 다릅니다. 개선 후 컨트롤 플레인 VM이 꺼진 상태에서 vLLM 컨테이너를 강제 중지했을 때 약 55초에 헬스체크가 정상화됐습니다. 이는 단일 워커에서 관찰한 컨테이너 복구 시간이지 서비스 전체의 RTO나 Kubernetes HA 보장이 아닙니다. Local 정책은 로컬 CoreDNS가 없는 노드의 DNS 접근을 막을 수 있습니다.

근거: [Step 3 - Kubernetes GPU 노드, 시험 G/H](https://github.com/swlee3306/gpu-serving-lab/blob/main/docs/step-3-k8s-gpu-node.md)

### 2. GPU 공유와 멀티테넌시 성능 간섭

두 테넌트에 GPU 쿼터를 부여하고 NetworkPolicy, RBAC, Pod Security Admission을 적용했습니다. 쿼터 초과 생성 거부, 다른 네임스페이스로의 ingress 차단, 테넌트의 제한 정책 변경 거부 및 `hostPath` 접근 시도 거부를 확인했습니다. 자원 할당 정책과 실제 성능 격리를 구분하기 위해 noisy neighbor 부하를 주입했습니다.

| 구성 | 피해 테넌트 지연 p50 | 피해 테넌트 처리량 |
| --- | ---: | ---: |
| Time-slicing 단독 부하(2회) | 1.44초 | 354~355 tok/s |
| 다른 테넌트 부하 동시 실행(2회) | 3.06~3.07초 | 192~193 tok/s |
| 이웃 부하 제거 후 | 1.44초 | 355 tok/s |
| MPS 단독 부하 | 1.45초 | 351 tok/s |
| MPS 이웃 부하 동시 실행 | 2.97~2.99초 | 223~225 tok/s |

GPU 쿼터를 준수해도 time-slicing에서 피해 테넌트 지연이 약 2.1배 증가했습니다. MPS 역시 시험 조건에서 성능 간섭을 제거하지 못했습니다. Time-slicing은 replica 4, MPS는 replica 2로 구성했으므로 두 방식의 성능 우열을 일반화하지 않습니다. 별도 MPS 합성 부하 시험에서는 GPU 오류가 발생해 비교가 성립하지 않았습니다. 간섭의 근본 원인이나 메모리 대역폭 포화는 직접 입증하지 못했습니다.

공유 vLLM 엔진에서는 `--max-num-seqs 16`으로 대기열이 생기는 조건에서 FCFS와 priority 정책을 비교했습니다.

| 정책 | 피해 테넌트 p50 / p95 | 피해 테넌트 처리량 | 이웃 처리량 |
| --- | --- | ---: | ---: |
| FCFS | 5.88 / 6.97초 | 88 tok/s | 1,311 tok/s |
| Priority | 2.51 / 2.94초 | 235 tok/s | 1,308 tok/s |

우선순위 적용 후 피해 테넌트 p50이 약 57% 감소했지만 단독 기준선(1.44초)까지 회복하지는 못했습니다. 이는 vLLM 내부 요청 스케줄링 결과이며 Kubernetes `PriorityClass` 검증이 아닙니다. 테넌트별 인증 및 우선순위 강제 정책은 검증하지 않았습니다.

근거: [Step 4 - 멀티테넌시](https://github.com/swlee3306/gpu-serving-lab/blob/main/docs/step-4-multitenancy.md) · [Time-slicing 원본 로그](https://github.com/swlee3306/gpu-serving-lab/blob/main/k8s/k8s-tenancy/results/noisy_timeslicing.txt) · [FCFS 원본 로그](https://github.com/swlee3306/gpu-serving-lab/blob/main/k8s/k8s-tenancy/results/shared_fcfs.txt) · [Priority 원본 로그](https://github.com/swlee3306/gpu-serving-lab/blob/main/k8s/k8s-tenancy/results/shared_priority.txt)

### 3. 서빙 용량 측정과 관측 가능성

동시성 기반 벤치마크와 포아송 도착·혼합 요청 길이 기반 부하 시험을 구분했습니다. Qwen2.5-3B의 이상화된 동일 요청·prefix cache 적중 조건에서는 약 10,677 tok/s까지 측정됐으나, 현실적 부하에서는 약 1,300 tok/s에서 포화됐습니다. 서로 다른 부하 조건의 결과이므로 동일한 서비스 용량으로 해석하지 않습니다.

실험에서는 TTFT p95 300ms 이하, 사용자당 생성 속도 30 tok/s 이상을 SLO 기준으로 설정했습니다. 기록상 현실적 부하에서 대략 5~10 req/s까지 기준을 유지했으며, 장기 SLA 보장이나 모든 모델의 처리 용량을 의미하지 않습니다.

GPU 사용률뿐 아니라 KV cache 사용률, 대기 요청 수, TTFT, 토큰 처리량을 함께 관측했습니다. Prometheus와 Grafana로 11개 패널, 8개 알림 규칙을 구성하고 `nvidia-smi` 1초 샘플과 비교했습니다. 15초 스크레이프에서는 짧은 전력 및 요청 수 피크를 놓칠 수 있음을 확인했습니다.

관측 스택은 GPU 호스트에 함께 배치되어 호스트 장애 시 모니터링도 중단될 수 있습니다. Alertmanager 외부 알림 전달은 연동하지 않았고, 설정 및 대시보드 JSON과 Step 1 원본 벤치마크 출력은 공개 저장소에 포함되지 않아 해당 수치는 실험 노트에 근거합니다.

근거: [부하 테스트](https://github.com/swlee3306/gpu-serving-lab/blob/main/docs/step-1b-load-testing.md) · [관측 실험](https://github.com/swlee3306/gpu-serving-lab/blob/main/docs/step-2-observability.md)

## 검증 범위와 한계

| 구분 | 확인한 범위 / 남은 과제 |
| --- | --- |
| 실측 완료 | GPU 리소스 연동, 부하 시험, CoreDNS 장애 대응, 두 테넌트의 성능 간섭, 우선순위 스케줄링 |
| 정책 동작 확인 | GPU 쿼터, ingress 정책, RBAC, baseline Pod Security. egress 및 전체 보안 경계 검증은 미완료 |
| 부분 검증 | 공유 엔진 prefix cache 타이밍 신호 및 `cache_salt` 효과. 실제 공격 및 인증 체계는 미검증 |
| 부분 검증 | HAMi-core 한도 적용은 eager 모드에서 관찰했으나 CUDA graph 모드 vLLM에는 적용되지 않음 |
| 미검증 | GPU 워커 장애, 로컬 CoreDNS 장애, 다중 컨트롤 플레인 HA, 롤링 업데이트 및 배포 롤백 |
| 미검증 | GPU 메모리·장애 격리, 3개 이상 테넌트, `PriorityClass`, vCluster 비교, 테넌트 온보딩 자동화 |
| 계획 단계 | GPU 사용량 계량·과금, GPUaaS API, 종합 장애 복구 실험, KVM/OpenStack GPU 패스스루 정리 |

대부분 단일 GPU의 제한된 실험이며 다수의 항목은 단일 실행입니다. Noisy neighbor 등 일부 시험은 반복 및 대조군을 포함했습니다. 실험 결과를 운영 SLA, 전체 보안 격리, 상용 GPUaaS 구축 완료로 확대하지 않습니다.

## 코드와 검증

- [프로젝트 README 및 전체 결과](https://github.com/swlee3306/gpu-serving-lab#readme)
- [Python 부하 생성기 및 평가 코드](https://github.com/swlee3306/gpu-serving-lab/tree/main/bench)
- [Kubernetes 매니페스트와 정책 테스트](https://github.com/swlee3306/gpu-serving-lab/tree/main/k8s/k8s-tenancy)
- [원본 멀티테넌시 측정 로그](https://github.com/swlee3306/gpu-serving-lab/tree/main/k8s/k8s-tenancy/results)
- [실험용 롤백 및 확인 스크립트](https://github.com/swlee3306/gpu-serving-lab/tree/main/k8s/k3s-lab)
- [단계별 계획 및 미완료 항목](https://github.com/swlee3306/gpu-serving-lab/blob/main/docs/plan.md)

## 인프라 엔지니어링 관점에서 얻은 결과

- OpenStack VM과 물리 GPU 서버를 연결해 Kubernetes 기반 추론 환경을 구성했습니다.
- 장애 증상을 애플리케이션 로그와 네트워크 규칙에서 교차 확인하고 DNS 의존성을 개선했습니다.
- GPU 사용률 하나로 용량을 판단하지 않고 추론 지연, 대기열, KV cache 등 서비스 관점의 병목 지표를 사용했습니다.
- 자원 쿼터와 성능 격리를 구분하고 부하 주입 및 대조군으로 정책의 실효성과 한계를 검증했습니다.
- 성공한 결과뿐 아니라 실패 및 미검증 조건을 기록해 후속 인프라 설계의 근거로 남겼습니다.

[GitHub 저장소](https://github.com/swlee3306/gpu-serving-lab)
