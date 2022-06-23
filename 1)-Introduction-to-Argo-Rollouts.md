---

2022.04. 이장재    📧 cine0831@gmail.com     📂 [https://github.com/jangjaelee](https://github.com/jangjaelee)    📒 [http://www.awx.kr](http://www.awx.kr)

---

## Introduction

Argo Rollouts는 Kubernetes 클러스터에 blue-green, canary, canary analysis, progressive delivery 기능과 같은 고급 배포 접근 방식을 제공하기 위한 [*Kubernetes controller*](https://kubernetes.io/docs/concepts/architecture/controller/)와 *[CRDs](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/)*의 집합체 입니다.

또한, 선택사항으로 *[ingress controllers](https://kubernetes.io/docs/concepts/services-networking/ingress/)* 및 *Service Mesh*와 통합되어 traffic shaping 기능을 활용하여 업데이트 중에 traffice을 새 버전으로 점진적으로 전환할 수 있습니다.

추가적으로, Argo Rollouts은 다양한 제공자의 쿼리 및 메트릭 수집을 해석할 수 있으며, 업데이트 중에 주요 KPI(Key Performance Indicator - 핵심 성과 지표)를 확인하고 쿼리와 메트릭 수집을 사용하여 자동화된 배포 및 롤백을 구축할 수 있습니다.

&nbsp;

## Controller Features

Argo Rollouts의 주요 기능(특징)은 다음과 같습니다.

- Blue-Green 배포 전략
- Canary 배포 전략
- 세분화된 가중치 기반의 트래픽 이동
- 자동화된 롤백 및 배포
- 비즈니스 핵심성과지표(KPI)의 맞춤형 메트릭 쿼리 및 분석
- Ingress Controller 통합 : [NGINX](https://kubernetes.github.io/ingress-nginx/), [ALB(Application Load Balancer)](https://kubernetes-sigs.github.io/aws-load-balancer-controller/), [Ambassador](https://www.getambassador.io/)
- Service Mesh 통합 : [Istio](https://istio.io/), [Linkerd](https://linkerd.io/), [SMI](https://smi-spec.io/), [AppMesh](https://docs.aws.amazon.com/app-mesh/)
- 다중 공급자의 동시 사용 : SMI + NGINX, Istio + ALB, etc...  *(Available since v1.2)*
- 메트릭 공급자 통합 : Prometheus, Wavefront, Kayenta, Web, Kubernetes Job, Datadog, New Relic, Graphite

&nbsp;

## Architecture

![argo-rollout-architecture.png](https://raw.githubusercontent.com/jangjaelee/tutorials-argo-rollouts/main/img/argo-rollout-architecture.png)

## Components

- **Argo Rollouts controller**
    
    클러스터의 이벤트를 모니터링하고 `Rollout` resource 유형이 변경 될 때마다 반응하는 주요 컨트롤러
    
    쿠버네티스의 `[Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)` resource에서 발생하는 변경 사항에 대해서는 응답하지 않음
    
- **Rollout resource**
    
    `Rollout` resouece는 Argo Rollouts에서 도입 및 관리하는 사용자 지정 resource로서 쿠버네티스의 `Deployment` resource와 대부분 호환되며, Canary 및 Blue/Green 배포와 같은 고급 배포 방법을 제공
    
- **Replica sets for old and new version**
    
    애플리케이션의 일부 다른 버전을 추적하기 위해 일부 추가적인 메타데이터를 추가(넣음)
    
- **Ingress/Service**
    
    애플리케이션 업데이트(배포)중 클러스터에 트래픽이 유입될때 적절한 버전으로 트래픽이 유입될 수 있게 하는 메커니즘 제공
    
    또한, 단순한 트래픽 균형 조정 대신 특정 비율로 트래픽을 분할하기 위한 여러 Service Mesh 및 Ingress를 지원하며 여러 라우팅 공급자를 동시에 사용 가능
    
- **[AnalysisTemplate and AnalysisRun](https://argoproj.github.io/argo-rollouts/architecture/#analysistemplate-and-analysisrun)**
- **Metric providers**
    
    Argo Rollouts은 몇가지 인기 있는 메트릭 제공자가 기본통합되며, `Analysis` resource는 자동으로 롤아웃 승격하거나 롤백을 할 수 있음
    
- **[Argo Rollouts CLI](https://argoproj.github.io/argo-rollouts/features/kubectl-plugin/)** and **[integrated UI Dashboard](https://argoproj.github.io/argo-rollouts/dashboard/)**
    
    kubectl 명령을 확장하여 plugin 형태로 CLI를 통해 시각화를 제공하며, 내장된 사용자 인터페이스 대시보드(UI Dashboard)를 사용하여 브라우저에서 시각화를 제공
    

&nbsp;

## Concepts

- Rollout
- Progressive Delivery
- Deployment Strategies
    - Rolling Update
    - Recreate
    - Blue-Green
    - Canary

&nbsp;

## Official Website

- Website
    - [https://argoproj.github.io](https://argoproj.github.io/)
    - [https://argoproj.github.io/rollouts](https://argoproj.github.io/rollouts)
    - [https://argoproj.github.io/argo-rollouts/](https://argoproj.github.io/argo-rollouts/)
- GitHub
    - [https://github.com/argoproj/argo-rollouts](https://github.com/argoproj/argo-rollouts)
        - for AppMesh
            - [https://github.com/argoproj/argo-rollouts/tree/master/rollout/trafficrouting/appmesh](https://github.com/argoproj/argo-rollouts/tree/master/rollout/trafficrouting/appmesh)
            - [https://github.com/argoproj/argo-rollouts/pull/1606https://github.com/argoproj/argo-rollouts/pull/1606](https://github.com/argoproj/argo-rollouts/pull/1606)
            - [https://github.com/argoproj/argo-rollouts/commit/5f0f8b4558467f5a1a09e7d08057ccf9973c01c7https://github.com/argoproj/argo-rollouts/commit/5f0f8b4558467f5a1a09e7d08057ccf9973c01c7](https://github.com/argoproj/argo-rollouts/commit/5f0f8b4558467f5a1a09e7d08057ccf9973c01c7)
- Artifact Hub
    - [https://artifacthub.io/packages/helm/argo/argo-rollouts](https://artifacthub.io/packages/helm/argo/argo-rollouts)
- Slack
    - [https://argoproj.github.io/community/join-slack](https://argoproj.github.io/community/join-slack)

&nbsp;

##

**END**