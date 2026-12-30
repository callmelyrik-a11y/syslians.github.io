---
layout: post
title: "Mac VMware Fusion 기반 Kubernetes 3노드 구축"
date: 2026-12-30
categories: ["DevOps", "Cloud", "가상화", "Kubernetes"]
tags: ["VMware Fusion", "Kubernetes", "Kubespray", "Ansible", "Ubuntu", "Cilium", "Hubble", "LVM", "Intel Mac"]
notion_source: "https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34"
---

> 문서 목적: Intel MacBook Pro에서 기존 macOS를 유지하면서 VMware Fusion 기반 Kubernetes 실습 환경을 새로 구성한다. 이후 같은 장비에서 Xen 중첩 가상화 실험을 추가하되, 첫 번째 구축 단계에서는 Kubernetes 클러스터를 우선 완성한다.

## 1. 프로젝트 개요

### 목표

- VMware Fusion을 1차 가상화 플랫폼으로 사용한다.
- Ubuntu Server VM 3대(Control Plane 1대 + Worker 2대)로 Kubernetes 클러스터를 구축한다.
- Kubespray와 Ansible을 이용해 설치 과정을 자동화한다.
- 초기 CNI는 검증이 쉬운 기본 구성으로 클러스터를 먼저 완성하고, 이후 Cilium으로 전환·검증한다.

### 현재 결정 사항

| 항목 | 결정 / 현재 상태 |
| --- | --- |
| 호스트 | 2018 Intel MacBook Pro 15,1 |
| CPU | Intel Core i7, 6코어 |
| 메모리 | 16GB |
| 내장 SSD | 256GB |
| 최근 정리 후 여유 공간 | 약 64GB |
| 1차 가상화 | VMware Fusion |
| Kubernetes 노드 | Control Plane 1대 + Worker 2대 |
| 게스트 OS | Ubuntu Server LTS 계열(정확한 릴리스는 설치 시 확정) |
| 설치 자동화 | Kubespray + Ansible |
| 컨테이너 런타임 | containerd |
| CNI | 기본 클러스터 검증 후 Cilium 적용 |
| Xen | Kubernetes 1차 구축 이후 별도 검증 |

> 64GB는 이전 정리 직후 확인된 macOS 파일시스템 여유 공간이다. VMware VM 디스크, 스냅샷, 업데이트가 실제로 차지할 공간을 고려해 설치 직전에 다시 확인한다. VM 디스크는 thin provisioning으로 설정하되, thin provisioning이 실제 디스크 사용량을 없애는 것은 아니다.

## 2. 기존 환경 및 정리 이력

### Mac 정리 결과

- Docker의 기존 Ubuntu XFCE 컨테이너는 정리 스크립트의 컨테이너 ID 비교 오류로 삭제됐다.
- Ubuntu 홈 데이터 볼륨 `docker-ubuntu-gui_ubuntu-home`은 보존됐으나, 컨테이너와 연결이 끊긴 상태로 확인됐다.
- Docker build cache 등 불필요한 이미지·컨테이너·캐시를 정리했다.
- Minikube 프로필과 `~/.minikube`는 제거했다.
- Ollama 모델 디렉터리 삭제 명령은 실행됐으나, 앱 및 Application Support 경로는 별도 확인이 필요하다.
- Claude 앱 데이터 정리 명령에는 경로 오타와 공백 미인용 문제가 있었으므로 실제 삭제 여부를 확인하기 전까지 삭제 완료로 간주하지 않는다.
- Codex, Notion, Homebrew, Git 저장소, SSH/AWS 설정, 사진, `syslians.github.io` 저장소는 보존 대상이다.
- macOS 및 사용자 홈 전체를 초기화하지 않는다.

### 기존 가상화 / Kubernetes 실습 이력

이전 실습에서 사용한 노드 주소는 다음과 같다.

| 기존 노드 | 기존 IP | 참고 |
| --- | --- | --- |
| master | 192.168.2.60 | 기존 VMware Kubernetes 랩 |
| node1 | 192.168.2.61 | 기존 Worker |
| node2 | 192.168.2.62 | 기존 Worker |
| node3 | 192.168.2.63 | 기존 Worker |
| LB | 192.168.2.80 | 기존 실습용 LB |

기존 VMware NAT 실습에서는 별도로 `192.168.253.0/24` 대역과 NAT Gateway `192.168.253.2`를 사용한 기록도 있다. 이는 Windows Host의 VMware VMnet8 환경에서 사용했던 설정이다.


기존 참고 문서:

- [VMware·EVE-NG 기반 Kubernetes 노드 구성 트러블슈팅 기록](https://app.notion.com/p/3a4aa16a5aa4805ab666ef540ff0b45e)
- [Kubespray로 구축한 4노드 Kubernetes 클러스터: VMware·Ansible·containerd 아키텍처](https://app.notion.com/p/3dbaa16a5aa48191b76acc7a4f97f76e)
- [Kubespray API Server 401 복구 및 Static Pod 백업 파일 원인 분석 (2026-12-27)](https://app.notion.com/p/443aa16a5aa481b89d7ac326d6938a99)

## 3. 목표 아키텍처


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


**1. cilium 도입 배경**

Kubernetes 기반의 클라우드 네이티브 환경을 구축하면서 가장 중요하게 생각한 부분은 가시성과 네트워크 효율성의 향상, 인프라 레벨에서의 보안이엿다. 기존 eks, 및 프로젝트에서 진행한 Kubernetes 환경에서는 일반적으로 CNI(Container Network Interface)를 통해 Pod 간 통신과 네트워크 연결을 구성했다. 하지만 네트워크가 복잡해지고 서비스가 세분화될수록 단순한 연결성 확보만으로는 충분하지 않다.

어떤 Pod가 어떤 서비스와 통신하는지, 불필요한 통신은 없는지, 네트워크 정책이 실제 트래픽에 어떻게 적용되는지 파악할 수 있어야 한다.

이러한 문제의식을 바탕으로 이번 Kubernetes 구축 프로젝트에서는 Cilium을 네트워크 구성 요소로 도입하기로 했다.

Cilium을 선택한 이유는 다음과 같다.

**2. Cilium 도입 목적**

**2.1 클라우드 네이티브 공급망 보안에 대한 이해 확대**

최근 클라우드 네이티브 환경에서는 애플리케이션 코드뿐 아니라 컨테이너 이미지, 오픈소스 라이브러리, 빌드 파이프라인, 배포 구성 요소 등 다양한 영역에서 보안 위협이 발생할 수 있다.

특히 Kubernetes에서는 여러 컨테이너와 서비스가 서로 통신하기 때문에 하나의 구성 요소가 침해되더라도 다른 서비스로 위협이 확산되지 않도록 통신 경계를 설정하는 것이 중요하다.

Cilium의 네트워크 정책과 L3/L4 및 L7 트래픽 제어 기능을 활용하면 서비스 간 통신을 필요한 범위로 제한하고, 네트워크 관점에서 공격 표면을 줄이는 방법을 학습할 수 있다.

또한 Hubble을 활용해 서비스 간 통신 흐름을 관찰하고 비정상적이거나 예상하지 못한 통신을 식별하는 기반을 마련하고자 했다.


다만 공급망 보안은 이미지 취약점 분석, SBOM 관리, 이미지 서명 및 검증, CI/CD 파이프라인 보호 등을 함께 고려해야 하는 영역이다. Cilium은 이 중 런타임 네트워크 보안과 통신 가시성을 담당하는 구성 요소로 활용한다. 나머지 부분또한 이후에 살펴볼것이다. 


**2.2 eBPF 기반 최신 네트워크 기술 학습**

Cilium을 도입한 중요한 이유 중 하나는 eBPF(extended Berkeley Packet Filter) 기술을 직접 경험하기 위해서다.

기존 Linux 네트워크 환경에서는 iptables와 같은 커널 네트워크 기능을 활용해 패킷 처리와 방화벽 정책을 구성하는 경우가 많았다.

반면 eBPF는 Linux 커널 내부에서 안전하게 실행되는 프로그램을 통해 네트워크 패킷 처리, 모니터링, 보안 정책 적용 등의 기능을 구현할 수 있도록 한다.

Cilium은 이러한 eBPF 기술을 활용해 Kubernetes 네트워킹과 보안 기능을 제공한다.

이를 통해 단순히 CNI를 설치하는 수준을 넘어 다음과 같은 기술을 학습하고자 했다.

- Linux 커널 네트워크 처리 구조
- eBPF 프로그램의 동작 방식
- XDP 및 TC 기반 패킷 처리
- Kubernetes Pod 간 통신 경로
- 서비스 로드밸런싱과 네트워크 정책 적용
- Hubble을 활용한 네트워크 흐름 관찰

최종적으로는 Kubernetes 네트워크가 추상화된 설정만으로 동작하는 것이 아니라 Linux 커널의 네트워크 처리 과정과 연결되어 있다는 점을 이해하는 것이 목표다.

**2.3 네트워크 및 시스템 역량 강화**

Kubernetes를 운영할 때 발생하는 장애는 애플리케이션 내부에서만 발생하지 않는다.

Pod 간 통신 실패, DNS 조회 오류, 서비스 접근 불가, MTU 불일치, 라우팅 문제 등은 네트워크와 운영체제 영역에 대한 이해가 있어야 원인을 추적할 수 있다.

따라서 이번 프로젝트에서는 Cilium을 단순한 네트워크 플러그인으로 사용하는 데 그치지 않고, Kubernetes 내부 네트워크를 분석하기 위한 학습 도구로 활용하고자 했다.

특히 다음 영역을 중점적으로 살펴볼 계획이다.

- Pod 및 Node 간 패킷 전달 과정
- Linux 네트워크 인터페이스와 라우팅 테이블
- TCP/IP 통신 과정과 연결 상태
- 네트워크 정책에 따른 트래픽 허용 및 차단
- 서비스 로드밸런싱과 연결 추적
- 네트워크 장애 발생 시 패킷 흐름 분석

이를 통해 애플리케이션, 컨테이너, 운영체제, 네트워크 계층을 연결해서 문제를 분석할 수 있는 역량을 확보하고자 한다.

**2.4 C 언어와 저수준 시스템 프로그래밍 역량 강화**

Cilium과 eBPF를 학습 대상으로 선정한 또 다른 이유는 C 언어와 저수준 시스템 프로그래밍에 대한 이해를 높이기 위해서다.

eBPF 프로그램은 C 언어를 활용해 작성할 수 있으며, 이를 통해 Linux 커널과 사용자 공간 사이에서 발생하는 데이터 처리 과정을 이해할 수 있다.

또한 이번 프로젝트에서는 Cilium 도입과 별개로 C 언어 기반의 Mini L4 Load Balancer를 직접 구현하고 있다.

기존 로드밸런서 제품을 설치하는 대신 TCP 소켓, Non-blocking I/O, epoll 이벤트 루프 등을 직접 구현하면서 네트워크 연결이 처리되는 과정을 이해하는 것이 목적이다.

이를 통해 다음과 같은 역량을 강화하고자 한다.

- TCP 소켓 생성 및 연결 처리
- Non-blocking Socket 기반 I/O
- epoll을 활용한 멀티 클라이언트 처리
- 클라이언트와 백엔드 서버 간 데이터 중계
- 네트워크 연결 및 자원 관리
- 향후 Round Robin, 및 ewma, least connection등을 통한 백엔드 분산 처리

Cilium이 Linux 커널 수준의 네트워크 처리와 정책 적용을 이해하기 위한 기술이라면, Mini L4 Load Balancer는 사용자 공간에서 TCP 연결과 이벤트를 직접 처리하기 위한 실습이다.

두 기술을 함께 학습함으로써 커널 네트워크 처리와 애플리케이션 수준의 네트워크 프로그래밍을 연결해서 이해하고자 한다.

**2.5 네트워크 처리 효율성과 가시성 향상**

Kubernetes 환경에서 네트워크 성능은 서비스 응답 시간과 시스템 자원 사용량에 직접적인 영향을 미친다.

Cilium은 eBPF 기반 데이터 경로를 활용해 네트워크 패킷 처리와 서비스 로드밸런싱을 수행할 수 있다.

환경과 설정에 따라 기존 iptables 기반 처리 경로의 일부 오버헤드를 줄일 수 있으며, 네트워크 정책 적용과 트래픽 관찰을 통합적으로 수행할 수 있다는 장점이 있다.

이번 프로젝트에서는 다음 사항을 확인하고자 한다.

- eBPF 기반 네트워크 처리 구조
- Pod 간 통신 경로 및 패킷 처리 과정
- 서비스 접근 시 로드밸런싱 동작
- 네트워크 정책 적용에 따른 통신 변화
- Hubble을 활용한 트래픽 흐름 분석
- 네트워크 처리 방식에 따른 성능 차이

단순히 성능이 향상될 것이라고 가정하기보다는 실제 구성과 트래픽을 기준으로 처리 구조와 성능을 확인하는 것을 목표로 한다.

**3. 최종 목표**

이번 프로젝트에서 Cilium을 도입하는 목적은 Kubernetes 클러스터를 구성하는 데 필요한 네트워크 기능을 확보하는 것만이 아니다.

eBPF 기반 네트워크 기술을 학습하고, Linux 커널의 네트워크 처리 구조를 이해하며, 보안 정책과 트래픽 가시성을 활용해 클라우드 네이티브 환경을 운영할 수 있는 기반을 마련하는 데 의미가 있다.

또한 C 언어 기반 Mini L4 Load Balancer를 직접 구현함으로써 TCP/IP, 소켓 프로그래밍, 이벤트 기반 I/O 처리에 대한 이해를 확장하고자 하며, cka 시험을 대비하기 위한 환경을 구축하고 테스트하는것까지 목표로 한다.

궁극적으로는 다음과 같은 역량을 확보하는 것이 목표다.

1. **보안:** Kubernetes 네트워크 정책과 런타임 통신 가시성을 활용한 공격 표면 최소화
2. **최신 기술:** eBPF와 Cilium 기반 클라우드 네이티브 네트워킹 학습
3. **네트워크:** Linux 커널 네트워크 구조와 TCP/IP 패킷 처리 과정 이해
4. **시스템 프로그래밍:** C 언어, Non-blocking I/O, epoll 기반 네트워크 프로그래밍
5. **운영 효율성:** 네트워크 흐름 관찰과 정책 기반 통신 제어를 통한 장애 분석 및 운영 효율화
6. CKA 시험 준비

이번 구축을 통해 Kubernetes를 단순히 사용하는 수준에서 벗어나, 내부 네트워크가 어떻게 구성되고 동작하는지 이해하며 직접 분석하고 제어할 수 있는 환경을 만드는 것을 목표로 한다.


### 노드 역할

| 노드 | 역할 | 초기 자원 계획 |
| --- | --- | --- |
| cp-01 | Control Plane + etcd + Kubespray 실행 호스트 | 2 vCPU / 3GB RAM / 16GB 가상 디스크 |
| worker-01 | Kubernetes Worker | 1 vCPU / 2GB RAM / 10GB 가상 디스크 |
| worker-02 | Kubernetes Worker | 1 vCPU / 2GB RAM / 10GB 가상 디스크 |

가상 디스크는 thin provisioning을 우선 검토한다. 디스크 크기는 상한값이며 실제 사용량은 OS, 이미지, 로그, Pod 데이터에 따라 증가한다.

CPU는 총 4 vCPU를 우선 배정한다. 메모리는 VM에 총 7GB를 할당하는 계획이며, macOS와 VMware 오버헤드 및 파일 캐시를 위한 여유를 남긴다. 세 VM을 동시에 켰을 때 메모리 압박이 발생하면 Worker 메모리를 줄이기보다 먼저 동시 실행 워크로드와 불필요한 macOS 앱을 줄이고, 필요하면 노드 수를 축소하는 방향으로 진행한다. 로컬에서 상당히 빠듯하다…. 새 컴퓨터를 사거나 후에 클라우드 환경을 구축하면 이전하는 방향을 검토하자.

### 초기 네트워크 설계

아래 값은 설계 예시이며, VMware Fusion의 실제 네트워크 확인 후 확정한다.

| 항목 | 계획 |
| --- | --- |
| 네트워크 방식 | Fusion의 NAT 또는 Host-only + 별도 NAT 구성 검토 |
| 서브넷 | 기존 네트워크와 겹치지 않는 사설 IPv4 대역 |
| 주소 할당 | 노드별 고정 IP 또는 DHCP 예약 |
| DNS | 게이트웨이 또는 접근 가능한 DNS |
| 노드 간 통신 | 모든 노드 상호 통신 허용 |
| SSH | macOS Host에서 각 노드로 접속 |
| Kubernetes API | Control Plane TCP 6443 |
| CNI | Cilium 적용 시 요구 포트와 라우팅을 별도 검토 |

**주소 확정 전 확인:** `ifconfig`, VMware Fusion Virtual Network 설정, 현재 라우팅 테이블, 기존 VM의 IP를 확인해 중복을 피한다.

## 4. 구축 전 사전 점검

### 4.1 macOS 및 VMware Fusion 확인

macOS 버전과 VMware Fusion 버전의 호환성을 먼저 확인한다. 이전 환경 정보에는 macOS 10.15.7이 기록되어 있으므로, 최신 Fusion 설치 가능 여부를 확인해야 한다.

```c
sw_vers
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


```c
system_profiler SPHardwareDataType
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


```c
sysctl -n machdep.cpu.brand_string
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


```c
sysctl hw.memsize
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


```c
df -h /
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


```c
diskutil list
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


### **설치할 VMware Fusion 버전**

설치 가능 환경

**VMware Fusion 26H2**

Broadcom의 호환성 안내에 따르면 macOS 15 Sequoia는 Fusion 13.6.4 이상을 지원하며, 최신 버전인 26H2도 배포되고 있다.

community.broadcom.com+2

- [Broadcom VMware Fusion 다운로드 안내](https://community.broadcom.com/vmware-cloud-foundation/communities/vcfcommunityhomeblogs?CommunityKey=0c3a2021-5113-4ad1-af9e-018f5da40bc0&utm_source=chatgpt.com)
- Broadcom 계정으로 로그인한 뒤 Fusion 26H2를 선택


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


### **4.2 Ubuntu Server ISO 다운로드**

이번에는 **Ubuntu Server 24.04 LTS AMD64**를 사용한다.

[Ubuntu Server – A Reliable Base for Modern Web Infrastructure](https://images.openai.com/static-rsc-4/mwK-sHehE4qPPCUiYgu9JrEC6X3XHFSgGB8jG2ipoBBYtK3sajnwrzOme30Za-W5Ql6HXhMb2kQsOTCxfRRhoefMvMpThqEmOMd5t4LP2TjQhUkkYvH1qA3JQO_HAvt6_KH7JxEkc5YvUqctqxAnf1jOiOSJp7k-pdXiyJYG81Y?purpose=inline)

**Ubuntu Server 24.04 LTS**

Intel x86\_64 · GUI 없는 서버 설치 이미지

[Ubuntu 공식 다운로드](https://releases.ubuntu.com/24.04/?utm_source=chatgpt.com)

다운로드 파일:

`ubuntu-24.04.3-live-server-amd64.iso`


### **4.3 VM 저장 위치 준비**

향후 모든 쿠버네티스 관련 vm들은 \$HOME/Virtual Machines.localized/K8s-Lab/VMs 아래에 저장하도록 한다.

```c
mkdir -p "$HOME/Virtual Machines.localized/K8s-Lab/ISO"
mkdir -p "$HOME/Virtual Machines.localized/K8s-Lab/VMs"

open "$HOME/Virtual Machines.localized/K8s-Lab"
```

### **VMware Fusion 실행 오류 현황**

### **1. 발생 현상**

- VMware Fusion 실행 시 `File not found` 오류 발생.
- `open -na` 명령으로 실행해도 동일한 현상.
- 터미널에서 실행하면 오류 메시지 없이 종료된 것처럼 보이지만 프로세스가 계속 남아 있음.
- Fusion GUI가 정상적으로 표시되지 않음.
- VMware 네트워크 서비스와 백그라운드 서비스는 실행 중.

## **2. 확인한 항목**

| 점검 항목 | 결과 | 해석 |
| --- | --- | --- |
| Fusion 앱 설치 경로 | 정상 | 앱 번들 존재 |
| 실행 파일 | 정상 | VMware Fusion 실행 파일 존재 |
| VMX 실행 파일 | 정상 | 하이퍼바이저 실행 파일 존재 |
| 코드 서명 | 정상 | `codesign` 검증 성공 |
| VMware Services | 정상 | 관련 실행 파일 존재 |
| Privileged Helper | 정상 | DiskHelper, IDHelper, MountHelper 존재 |
| LaunchDaemon | 등록 확인 | VMware 서비스 등록 상태 확인 |
| vmnet 서비스 | 실행 중 | DHCP, NAT, Bridge 프로세스 확인 |
| Crash Report | 발견되지 않음 | 명시적인 충돌 기록 없음 |
| Main Thread | 대기 상태 | AppKit 이벤트 루프에서 대기 |
| GUI 표시 | 실패 | 실제 문제 현상 |

### **3. 발견된 문제: 오래된 Debian VM 등록 정보**

기존 `vmInventory`에서 다음 경로를 발견

```txt
/Users/gimhyeonje/Virtual Machines.localized/
Debian 11.x 64-bit.vmwarevm/
Debian 11.x 64-bit.vmx
```

확인 결과

- 해당 VM 디렉터리와 VMX 파일이 존재하지 않음.
- `State = "broken"`으로 기록되어 있음.
- VMware 라이브러리에 유효하지 않은 Debian VM 등록 정보가 남아 있었음.

### **조치 결과**

`vmInventory`에서 다음 항목을 제거

- `vmlist1.*`: Debian VM 등록 정보
- `index0.*`: Debian 검색 인덱스
- `index.count`: 1에서 0으로 변경

`vmlist2`의 `New Folder` 항목은 보존.

백업 파일 생성

```txt
~/Library/Application Support/VMware Fusion/
vmInventory.backup.20261220-204829

~/Library/Application Support/VMware Fusion/
vmInventory.before-debian-removal.20261220-210427
```

깨진 Debian 등록 정보 정리

관련 경로

```txt
/Library/Preferences/VMware Fusion/
```


### 4.4 부팅 이미지 선택

open -na “/Applications/VMware Fusion.app” → select the installation Method 진입


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


## 5. VMware Fusion 기반 Ubuntu VM 생성

### 5.1 설치 이미지


Ubuntu Server LTS 설치 ISO를 사용한다. 


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


UEFI 부팅 옵션 선택


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


가상 자원 배치

VCPU: 2core

VRAM: 3GB

vmdk: 20GB


스토리지는 thin provisioning으로 진행한다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


| 구분 | Thin Provisioning | Thick Provisioning |
| --- | --- | --- |
| 생성 시 | 최대 용량만 예약 | 전체 용량 할당 |
| 실제 사용 공간 | 데이터 증가에 따라 증가 | 처음부터 크게 차지 |
| 디스크 16GB | 실제 사용량만큼 차지 | 최대 16GB에 가깝게 차지 |

현재 Mac의 여유 공간이 약 63GB이므로 Thin Provisioning을 권장한다.

**설정 화면에서 다음 항목을 확인.**

- `Pre-allocate disk space`가 있다면 체크 해제
- `Allocate all disk space now`가 있다면 체크 해제
- `Split into multiple files`**는 체크해제(**하나의 가상 디스크 파일로 관리. 현재 설정에서는 split을 해도 읽기 성능 향상에 별 효과가 없을것 같다)


### 6. Virtual network adapter (NAT)


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


### vm uefi 화면 진입


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


### 언어 선택 → English


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


### choose the installation type → Ubuntu server 선택


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


Network Configuration 인터페이스 esnn33 , DHCPv4 


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


### mirror site 설정


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


### storage config → use entire storage /dev/sda local disk1


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


### File system → ext4


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


### 계정 설정 및 openssh 자동 다운로드 체크


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


커널 패키지 설치 


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


## **vmnetwork 확인**

NAT 네트워크 확인

| 항목 | 값 |
| --- | --- |
| 네트워크 | `vmnet8` |
| 네트워크 유형 | NAT |
| 서브넷 | `172.16.175.0/24` |
| Mac 호스트 IP | `172.16.175.1` |
| NAT Gateway | `172.16.175.2` |
| DHCP 범위 | `172.16.175.128 ~ 172.16.175.254` |
| DNS | `172.16.175.2` |

```c
echo "===== VMware networking ====="
cat "/Library/Preferences/VMware Fusion/networking"

echo
echo "===== vmnet8 DHCP ====="
cat "/Library/Preferences/VMware Fusion/vmnet8/dhcpd.conf"

echo
echo "===== vmnet8 NAT ====="
cat "/Library/Preferences/VMware Fusion/vmnet8/nat.conf"

===== VMware networking =====
VERSION=1,0
answer VNET_1_DHCP yes
answer VNET_1_DHCP_CFG_HASH 6AB0BBDB396B8EA2F0322399174F0B41570E89F8
answer VNET_1_HOSTONLY_NETMASK 255.255.255.0
answer VNET_1_HOSTONLY_SUBNET 172.16.204.0
answer VNET_1_HOSTONLY_UUID E924313B-9320-430E-9C84-26261A71BBED
answer VNET_1_VIRTUAL_ADAPTER yes
answer VNET_8_DHCP yes
answer VNET_8_DHCP_CFG_HASH A519C1C0C8D6973FCF25355D4E9C2E65790D4972
answer VNET_8_HOSTONLY_NETMASK 255.255.255.0
answer VNET_8_HOSTONLY_SUBNET 172.16.175.0
answer VNET_8_HOSTONLY_UUID 760F331E-2F8C-4A86-A052-16504204F8B5
answer VNET_8_NAT yes
answer VNET_8_VIRTUAL_ADAPTER yes

===== vmnet8 DHCP =====
# Configuration file for ISC 2.0 vmnet-dhcpd operating on vmnet8.
#
# This file was automatically generated by the VMware configuration program.
# See Instructions below if you want to modify it.
#
# We set domain-name-servers to make some DHCP clients happy
# (dhclient as configured in SuSE, TurboLinux, etc.).
# We also supply a domain name to make pump (Red Hat 6.x) happy.
#


###### VMNET DHCP Configuration. Start of "DO NOT MODIFY SECTION" #####
# Modification Instructions: This section of the configuration file contains
# information generated by the configuration program. Do not modify this
# section.
# You are free to modify everything else. Also, this section must start
# on a new line
# This file will get backed up with a different name in the same directory
# if this section is edited and you try to configure DHCP again.

# Written at: 12/20/2026 20:38:42
allow unknown-clients;
default-lease-time 1800;                # default is 30 minutes
max-lease-time 7200;                    # default is 2 hours

subnet 172.16.175.0 netmask 255.255.255.0 {
	range 172.16.175.128 172.16.175.254;
	option broadcast-address 172.16.175.255;
	option domain-name-servers 172.16.175.2;
	option domain-name localdomain;
	default-lease-time 1800;                # default is 30 minutes
	max-lease-time 7200;                    # default is 2 hours
	option netbios-name-servers 172.16.175.2;
	option routers 172.16.175.2;
}
host vmnet8 {
	hardware ethernet 00:50:56:C0:00:08;
	fixed-address 172.16.175.1;
	option domain-name-servers 0.0.0.0;
	option domain-name "";
	option routers 0.0.0.0;
}
####### VMNET DHCP Configuration. End of "DO NOT MODIFY SECTION" #######

===== vmnet8 NAT =====
# VMware NAT configuration file
# Manual editing of this file is not recommended. Using UI is preferred.

[host]

# Use MacOS network virtualization API
useMacosVmnetVirtApi = 1

# NAT gateway address
ip = 172.16.175.2
netmask = 255.255.255.0

# VMnet device if not specified on command line
device = vmnet8

# Allow PORT/EPRT FTP commands (they need incoming TCP stream ...)
activeFTP = 1

# Allows the source to have any OUI.  Turn this on if you change the OUI
# in the MAC address of your virtual machines.
allowAnyOUI = 1

# VMnet host IP address
hostIp = 172.16.175.1

# Controls if (TCP) connections should be reset when the adapter they are
# bound to goes down
resetConnectionOnLinkDown = 1

# Controls if (TCP) connection should be reset when guest packet's destination
# is NAT's IP address
resetConnectionOnDestLocalHost = 1

# Controls if enable nat ipv6
natIp6Enable = 0

# Controls if enable nat ipv6
natIp6Prefix = fd15:4ba5:5a2b:1008::/64

[tcp]

# Value of timeout in TCP TIME_WAIT state, in seconds
timeWaitTimeout = 30

[udp]

# Timeout in seconds. Dynamically-created UDP mappings will purged if
# idle for this duration of time 0 = no timeout, default = 60; real
# value might be up to 100% longer
timeout = 60

[netbios]
# Timeout for NBNS queries.
nbnsTimeout = 2

# Number of retries for each NBNS query.
nbnsRetries = 3

# Timeout for NBDS queries.
nbdsTimeout = 3

[incomingtcp]

# Use these with care - anyone can enter into your VM through these...
# The format and example are as follows:
# = :
#8080 = 172.16.3.128:80

[incomingudp]

# UDP port forwarding example
#6000 = 172.16.3.0:6001
```


현재까지 인프라 구성도


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


패키지 업데이트

```c
sudo apt update
sudo apt upgrade -y
```


xfce desktop 설치

```c
sudo apt install -y xfce4 xfce4-goodies lightdm
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


그래픽 로그인 기본 설정

```c
sudo systemctl set-default graphical.target
sudo systemctl enable lightdm
sudo reboot
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


### 5.3 Ubuntu 초기 설정

각 노드에서 다음을 확인한다.


```bash
hostnamectl
cat /etc/os-release
ip -br address
ip route
free -h
df -h
timedatectl
```

Control-plane


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


각 노드에서 hostname을 고유하게 설정하고, 시간 동기화 및 DNS를 확인한다. 고정 IP 설정은 Fusion 네트워크 대역을 확인한 후 적용한다.


control-plane vm파일을 복사해서 workernode1,2 구성


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


### worker1


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


### worker 2


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


## 6. 노드 간 통신 및 SSH 구성

Kubespray는 Ansible을 통해 Control Plane에서 Worker를 원격 관리하므로 SSH 키 인증과 Python 실행 환경이 필요하다.

### 6.1 네트워크 검증

각 노드에서:

```bash
ip -br address
ip route
getent hosts archive.ubuntu.com
ping -c 3 

Control Plane에서 Worker 간 통신
ping -c 3 
ping -c 3 
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


worker2 132


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


worker3 133


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


### **Worker1 고정 IP 적용 중 DHCP 주소 중복 문제**

**발생 현상**

Worker1의 고정 IP를 `172.16.175.132/24`로 설정하고 `netplan apply`를 실행했으나, DHCP 주소인 `172.16.175.134/24`가 함께 할당되는 현상 발생.

**원인 및 확인 사항**

- 실제 네트워크 인터페이스 이름은 `ens33`이지만 기존 Netplan 설정에는 `ens160`으로 지정되어 있었음.
- NetworkManager와 systemd-networkd가 동시에 실행 중이었음.
- NetworkManager 프로파일(`netplan-ens33`)에는 고정 IP `.132`가 정상 설정되어 있었음.
- 실제 인터페이스에는 고정 IP `.132`와 DHCP IP `.134`가 동시에 존재했음.

**조치 내용**

1. `network-manager` 패키지 설치.
2. Netplan 설정의 인터페이스 이름을 `ens33`으로 수정.
3. `dhcp4: false` 및 고정 IP `172.16.175.132/24` 설정.
4. systemd-networkd 관련 socket 비활성화 시도.
5. NetworkManager 프로파일 `netplan-ens33` 확인.

**확인 명령어**

```txt
ip -4 addr show ens33
nmcli connection show
nmcli connection show netplan-ens33
systemctl is-active NetworkManager
systemctl is-active systemd-networkd
ip route
```

**현재 상태 및 후속 작업**

- 고정 IP `.132` 적용 확인.
- DHCP IP `.134`가 여전히 남아 있는 상태.
- systemd-networkd도 여전히 실행 중인 것을 확인.
- NetworkManager 단독 관리로 전환하고 DHCP 주소 및 중복 기본 경로가 재발하지 않는지 검증 필요.


# **7.Ansible SSH 키 생성 및 배포 **

## **작업 목적**

Kubespray를 이용해 Kubernetes 클러스터를 구성하기 전에 Control Plane에서 Worker 노드로 비밀번호 입력 없이 SSH 접속할 수 있도록 SSH 공개키 인증 환경을 구성한다.

**노드 구성**

| 노드 | IP 주소 | 호스트명 |
| --- | --- | --- |
| Control Plane | `172.16.175.131` | controlplane |
| Worker1 | `172.16.175.132` | worker1 |
| Worker2 | `172.16.175.133` | worker2 |


SSH 사용자: `kim`


SSH 키 알고리즘: ED25519


개인키: `~/.ssh/kubespray_ed25519`


공개키: `~/.ssh/kubespray_ed25519.pub` 


### **SSH 키 생성**

Control Plane에서 SSH 키를 생성한다.

```txt
ssh-keygen -t ed25519 \
  -C "kubespray-lab" \
  -f ~/.ssh/kubespray_ed25519
```

생성된 파일 확인:

```txt
ls -l ~/.ssh/kubespray_ed25519*
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


- `kubespray_ed25519`: 개인키
- `kubespray_ed25519.pub`: 공개키


공개키 지문 확인

```txt
ssh-keygen -lf ~/.ssh/kubespray_ed25519.pub
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


**SSH 공개키 배포**

각 노드의 `kim` 계정에 Control Plane의 공개키를 등록한다.

일반적인 배포 명령은 다음과 같다.


```c
ssh-copy-id \
  -i ~/.ssh/kubespray_ed25519.pub \
  kim@172.16.175.132

ssh-copy-id \
  -i ~/.ssh/kubespray_ed25519.pub \
  kim@172.16.175.133
```


Control Plane 자신에게도 공개키를 등록한다.

```txt
mkdir -p ~/.ssh
chmod 700 ~/.ssh

cat ~/.ssh/kubespray_ed25519.pub >> ~/.ssh/authorized_keys

chmod 600 ~/.ssh/authorized_key
```


**전체 노드 SSH 연결 최종 검증**

Control Plane에서 세 노드의 비밀번호 없는 SSH 접속을 확인한다.

```bash
for host in 172.16.175.131 172.16.175.132 172.16.175.133; do
  echo "===== ${host} ====="
  ssh -i ~/.ssh/kubespray_ed25519 \
    -o IdentitiesOnly=yes \
    -o BatchMode=yes \
    kim@${host} hostname
done
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


ansible iventory가 실행시 참고하는 ssh config 파일 확인

```c
cat ~/.ssh/cofnig
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


ansible ping 모듈로 전체 노드 네트워트 확인

```c
ansible all -i inventory/mycluster/hosts.yaml -m ping
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


## 7. Kubernetes 설치 전 노드 공통 준비

모든 노드에서 다음 항목을 확인한다.

- hostname과 IP가 고유한가?
- DNS와 기본 경로가 정상인가?
- 시간 동기화가 정상인가?
- SSH 접속이 가능한가?
- Swap 메모리가 꺼져 있는가?
- containerd 설치 전 기존 Docker 또는 다른 런타임 설정이 충돌하지 않는가?
- 필요한 커널 모듈과 sysctl 설정이 적용될 수 있는가?


Ansible Ad-hoc 명령으로 세 노드의 정보를 한 번에 조회

```bash
ansible all \
  -i inventory/mycluster/hosts.yaml \
  -f 1 \
  -m shell \
  -a '
echo "===== HOSTNAME ====="
hostnamectl

echo "===== IP ADDRESS ====="
ip -br address

echo "===== IP ROUTE ====="
ip route

echo "===== TIME ====="
timedatectl

echo "===== SWAP STATUS ====="
swapon --show
'
```

Swap과 커널 설정은 선택한 Kubespray 릴리스의 공식 요구사항을 확인한 뒤 적용한다. swap을 끄는 것을 권장하는 이유는 가상메모리가 동작하게 되면 메모리 압박을 정확하게 측정할 수 없어 스케쥴링과 메모리 압박을 쿠버네티스가 판단하기 어렵기 때문이다.


control-plane


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


worker1


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


worker2


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


## 8. Control Plane에 Kubespray 실행 환경 구성

Kubespray는 Control Plane에서 직접 실행한다. 별도의 vm을 두고 진행할수도 있지만 리소스가 넉넉하지 않은 관계로 control plane에서 모두 진행한다.

### 8.1 도구 설치

```bash
sudo apt update
sudo apt install -y \
  python3 \
  python3-venv \
  python3-pip \
  git \
  sshpass \
  curl \
  wget
```

### 8.2 Kubespray 버전 고정

Kubespray는 Kubernetes 버전 및 Ansible 의존성이 릴리스별로 달라질 수 있다. 임의로 최신 Ansible을 설치하지 말고 선택한 Kubespray 태그의 requirements.txt를 기준으로 가상환경을 만든다.

```bash
mkdir -p ~/lab
cd ~/lab

git clone https://github.com/kubernetes-sigs/kubespray.git
cd kubespray

# 검증한 릴리스 태그로 고정한다.
git checkout 

python3 -m venv .venv
source .venv/bin/activate

python -m pip install --upgrade pip
python -m pip install -r requirements.txt

ansible --version
ansible-playbook --version
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


### 8.3 Inventory 작성

`inventory/sample`을 복사해 실습 전용 인벤토리를 만든다.

```bash
cd ~/lab/kubespray

cp -rfp inventory/sample inventory/mycluster
```


**hosts.yaml 생성**

```yaml
(.venv) kim@controlplane:~/lab/kubespray$ cat > inventory/mycluster/hosts.yaml 

—graph 명령으로 hosts.yaml의 의존성 확인

```bash
ansible-inventory -i inventory/mac-lab/hosts.yaml --graph
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


### k8s-cluster.yml 에서 **CNI를 Calico에서 Cilium으로 변경**

```c
nano inventory/mycluster/group_vars/k8s_cluster/k8s-cluster.yml
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


cilium 설정 확인

```c
grep -nE '^[# ]*cilium_.*(hubble|version|routing|kube_proxy)' \
  inventory/mycluster/group_vars/k8s_cluster/k8s-net-cilium.yml
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


```c
nano inventory/mycluster/group_vars/k8s_cluster/k8s-net-cilium.yml
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


**Hubble 설정 확인**


```c
grep -nE '^(cilium_enable_hubble|cilium_enable_hubble_ui|cilium_enable_hubble_metrics|cilium_hubble_install):' \
  inventory/mycluster/group_vars/k8s_cluster/k8s-net-cilium.yml
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


cillium 네트워크 변수 관련 확인


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


**Cilium 커널 지원 확인**


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


eBPF 기본 지원 확인

| 항목 | 결과 | 의미 |
| --- | --- | --- |
| `CONFIG_BPF` | `y` | BPF 활성화 |
| `CONFIG_BPF_SYSCALL` | `y` | BPF 시스템 호출 지원 |
| `CONFIG_HAVE_EBPF_JIT` | `y` | eBPF JIT 지원 |
| `CONFIG_BPF_JIT` | `y` | JIT 컴파일 활성화 |
| Large program size | Available | 대형 eBPF 프로그램 지원 |
| Bounded loop | Available | 제한된 반복문 지원 |

## 9. Kubernetes 클러스터 배포전 설정 확인

배포 전에 다음 값을 확정한다.

- Kubespray 태그 (v2.32.0)
- Kubernetes 버전
- kube\_service CIDR (10.233.0.0/18)
- containerd 사용 여부 (yes)
- Pod CIDR (10.233.64.0/18)
- API Server 접근 주소
- 노드별 IP 및 인터페이스

첫 배포는 한 가지 CNI만 선택해 정상 클러스터를 먼저 만든다. Cilium을 목표로 한다면 선택한 Kubespray 릴리스의 Cilium 지원 변수와 요구사항을 확인하고, Calico와 Cilium을 동시에 설치하지 않는다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


ip calc로 kube service CIDR(10.233.0.0/18) 계산 


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


ip calc로 kube pods CIDR(10.233.64.0/18) 계산 


네트워크는 서비스 대역 안에 존재하지만 host 시작 Iprk 10.233.64.1 이다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


추가적으로 배포 전에 clusetr.yaml 파일을 확인한다.

Cilium 에이전트가 비특권 모드로 동작할 때 호스트의 CNI 관련 경로에 접근하는 과정에서 권한 문제가 발생하지 않도록 하기 위한 설정이다. kube → root로 변경


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


배포


**Kubelet Graceful Shutdown**

VM 종료나 재부팅 시 Pod가 비정상적으로 종료되는 것을 줄이기 위한 Graceful shutdown 설정

이 기능은 Linux에서 systemd와 연동된다. 배포 후 테스트를 진행해본다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


- 일반 Pod 종료에 최대 40초 사용
- Critical Pod 종료에 최대 20초 사용
- 전체 종료 유예 시간은 60초


Eviction Thresold to avoid system OOMS


메모리나 디스크 공간이 부족해지면 kubelet이 Pod를 종료해 자원을 회수한다. Hard eviction은 Pod의 정상 종료 유예 시간을 보장하지 않으므로 주의해야 한다다. 


**현재는 **기본값을 우선 유지하고, 실제 부하 테스트에서 MemoryPressure와 DiskPressure가 발생하는지 확인한다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


### 보안 관련 옵션들 수정

```c
# API Server 익명 인증 비활성화
kube_api_anonymous_auth: false

# etcd에 저장되는 Secret 암호화
kube_encrypt_secret_data: true

# Kubernetes Audit 활성화
kubernetes_audit: true

# 익명 사용자 RoleBinding 제거
remove_anonymous_access: true
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


그리고 etcd를 각 노드에 하나씩 배치하여 고가용성을 달성한다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


### **전체 인벤토리 검사**

```txt
ansible-inventory \
  -i inventory/mycluster/hosts.yaml \
  --list > /tmp/inventory-check.json

echo "Exit code: $?"
```


### **etcd 3개 노드 연결 확인**

```txt
ansible etcd \
  -i inventory/mycluster/hosts.yaml \
  -m ping \
  -u kim \
  --private-key /home/kim/.ssh/kubespray_ed25519 \
  -f 1
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


**Ansible 전용 NOPASSWD sudo 설정**으로 진행한다

control-plane,worker1,2 에서 모두 적용

```c
echo 'kim ALL=(ALL:ALL) NOPASSWD: ALL' | sudo tee /etc/sudoers.d/90-kubespray

sudo chmod 440 /etc/sudoers.d/90-kubespray

sudo visudo -cf /etc/sudoers.d/90-kubespray
```


### **Kubespray 배포 전 최종 사전 점검**

```c
ansible-playbook \
  -i inventory/mycluster/hosts.yaml \
  --syntax-check \
  cluster.yml
```


source .venv/bin/activate
ansible-playbook \\
-i inventory/mac-lab/hosts.yaml \\
-b \\
cluster.yml


### **9.3 Cilium 렌더링 태스크 확인**

**렌더링은 템플릿에 변수 값을 넣어 실제 설정 파일을 완성하는 과정**을 의미한다.

Kubespray의 Cilium 설정을 예로 들어보면


**템플릿 파일은 jinja2 문법으로 구성되어 있다. **현재 확인한 파일은 다음과 같다.

`roles/network_plugin/cilium/templates/values.yaml.j2`

이 파일에는 일반 YAML과 Ansible 변수가 함께 들어 있다

```txt
hubble:
  enabled: {{ cilium_enable_hubble | to_json }}
  relay:
    enabled: {{ cilium_enable_hubble | to_json }}
  metrics:
    enabled: {{ cilium_hubble_metrics | to_json }}
```

여기서 `{{ ... }}` 부분은 아직 실제 값이 들어가지 않은 변수이다.


### **9.4 Ansible 변수 적용**

앞에서 확인한 인벤토리 변수는 다음과 같다.

```txt
cilium_enable_hubble: true
cilium_enable_hubble_ui: true

cilium_hubble_metrics:
  - dns
  - drop
  - tcp
  - flow
```

Ansible이 이 변수들을 템플릿에 적용하면 다음과 같은 실제 YAML이 만들어진다.


### 9.4 렌더링 결과

**입력: values.yaml.j2**

템플릿

```txt
metrics:
  enabled: {{ cilium_hubble_metrics | to_json }}
```

**Ansible 변수 적용**

**출력: cilium-values.yaml **렌더링 결과

```txt
metrics:
  enabled:
    - dns
    - drop
    - tcp
    - flow
```


### 9.5 **Cilium 렌더링 태스크 확인**

현재 확인된 태스크는 다음과 같다

```txt
- name: Cilium | Render values
  template:
    src: values.yaml.j2
    dest: "{{ kube_config_dir }}/cilium-values.yaml"
    mode: "0644"
  when:
    - inventory_hostname == groups['kube_control_plane'][0]
```

즉, 실제 배포 시 Control Plane 첫 번째 노드에서 템플릿을 렌더링한다


현재 kubespray의 실행흐름은 다음과 같다.

```c
roles/network_plugin/tasks/main.yml
          |
          v
roles/network_plugin/cilium/tasks/main.yml
          |
          v
roles/network_plugin/cilium/tasks/install.yml
          |
          v
values.yaml.j2 + Ansible 변수
          |
          v
/etc/kubernetes/cilium-values.yaml
```


```c
Cilium check
    |
    v
Cilium install
    |
    +-- 인증서 디렉터리 및 링크
    |
    +-- values.yaml.j2 렌더링
    |
    +-- 추가 values 복사
    |
    v
Cilium apply
    |
    v
Helm을 통한 Cilium 배포
```


### 9.6 실제 클러스터 배포 전에 **Kubespray 설정과 Cilium 템플릿을 자동 점검하는 사전 검증 스크립트 제작**

기존 설정을 변경하지 않고 다음 항목을 검사하도록 구성하겠다.

1. Inventory YAML 문법 및 노드 그룹 구조
2. 필수 노드 IP와 etcd 3개 멤버 구성
3. Kubernetes 네트워크 설정(Pod CIDR, Service CIDR, Cilium, VXLAN)
4. Hubble·Relay·UI·Metrics 설정
5. Kubespray 플레이북 문법 검사
6. Cilium Helm values 템플릿 렌더링 및 YAML 파싱
7. 검증 결과를 항목별 PASS/FAIL로 출력


```py
cd ~/lab/kubespray
mkdir -p scripts

cat > scripts/preflight-kubespray.sh /dev/null || fail "ansible-playbook을 찾을 수 없음"
command -v ansible-inventory >/dev/null || fail "ansible-inventory를 찾을 수 없음"

python -c 'import yaml' >/dev/null 2>&1 \
    || fail "현재 Python 환경에 PyYAML이 설치되어 있지 않음"
pass "Ansible 및 PyYAML 실행 환경"

# 3. Inventory YAML 및 노드 구조
python - "$INVENTORY"  "$EFFECTIVE_VARS"

python - "$EFFECTIVE_VARS"  "$RENDER_FILE"  "$PLAYBOOK" 

## 10. ansible playbook으로 쿠버네티스 클러스터 프로비져닝

```py
ansible-playbook -i inventory/mycluster/hosts.yaml cluster.yml -b -v
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


### 10.1 프로비져닝 도중 playbook 중단

프로비져닝 도중에 control-plane에서 디스크 용량이 부족해 ansible playbook이 중단됐었다. ansbile은 멱등성이 있기 때문에


동일한 Playbook을 다시 실행하면 현재 시스템 상태와 선언된 목표 상태를 비교하고 변경사항이 없다면 패스하고 그 다음부터 실행한다.따라서 이 부분에 대한 걱정은 없다. 문제는 vmdk파일을 확장했으나 guest os에서 정상적으로 파티션을 인식하지 못하는 문제가 발생하였다. 하이퍼바이저나 클라우드 콘솔에서 디스크를 50GB로 늘렸다 한들, 파티션 테이블 → LVM PV → VG → LV → ext4 파일시스템 순으로 확장을 반영하지 않으면 df -hT에는 기존 디스크 9.8GB가 그대로 보인다. 


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


### 10.3 재부팅 후 recovery mode로 진입


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


`/dev/mapper/ubuntu--vg-ubuntu--lv`가 `9.8G`에 `100%` 차 있는 상태이므로 게스트 OS 쪽 확장이 아직 안 된 상황이다.

**1.디스크가 50GB로 인식되는지 확인:**

root 셸.

커널과 LVM이 늘어난 `sda` 크기를 보고 있는지 먼저 확인한다.

Bash

```shell
lsblk /dev/sda
pvs; vgs; lvs
```

Verification: `sda` 크기가 약 `50G`로 표시된다. (안 보이면 하이퍼바이저 설정 저장 여부 확인 또는 `echo 1 > /sys/class/block/sda/device/rescan` 후 재확인)

**2.sda3 파티션 확장:**

root 셸.

`sda`의 LVM 파티션인 `sda3`를 디스크 끝까지 늘린다.

Bash

```shell
growpart /dev/sda 3
```

Verification: `CHANGED: partition=3 ...`가 출력되고 `lsblk /dev/sda`에서 `sda3` 크기가 커집니다.

**3.LVM PV·LV 및 ext4 파일시스템 확장:**


root 


물리 볼륨을 늘린 뒤, `ubuntu--vg`의 여유 공간을 `ubuntu--lv`에 합치고 파일시스템까지 한 번에 확장한다.

Bash

```shell
pvresize /dev/sda3
lvextend -l +100%FREE -r /dev/mapper/ubuntu--vg-ubuntu--lv
```

Verification: `resize2fs` 완료 메시지와 함께 `df -hT /`의 `Size`가 약 `47~48G`대로 늘어나고 `Use%`가 크게 낮아집


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


## 10. 클러스터 구축 후 검증

Control Plane에서 kubeconfig와 kubectl을 확인한다.

```bash
kubectl get nodes -o wide
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


```py
kubectl get pods -A
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


cilium relay와 hubble-ui가 pending 상태이다.

```py
 kubectl describe pod -n kube-system hubble-relay-59cc868d4d-xvbt4
```

```py
Name:             hubble-relay-59cc868d4d-xvbt4
Namespace:        kube-system
Priority:         0
Service Account:  hubble-relay
Node:             
Labels:           app.kubernetes.io/name=hubble-relay
                  app.kubernetes.io/part-of=cilium
                  helm.sh/chart=cilium-1.20.2
                  k8s-app=hubble-relay
                  pod-template-hash=59cc868d4d
Annotations:      
Status:           Pending
SeccompProfile:   RuntimeDefault
IP:
IPs:              
Controlled By:    ReplicaSet/hubble-relay-59cc868d4d
Containers:
  hubble-relay:
    Image:           quay.io/cilium/hubble-relay:v1.20.2@sha256:d309c977870e9dbede7122a10eee09a4c9d66685e8d52af62d9c3c113f815b0f
    Port:            4245/TCP (grpc)
    Host Port:       0/TCP (grpc)
    SeccompProfile:  RuntimeDefault
    Command:
      hubble-relay
    Args:
      serve
    Liveness:     grpc :4222  delay=10s timeout=10s period=10s #success=1 #failure=12
    Readiness:    grpc :4222  delay=0s timeout=3s period=10s #success=1 #failure=3
    Startup:      grpc :4222  delay=10s timeout=1s period=3s #success=1 #failure=20
    Environment:  
    Mounts:
      /etc/hubble-relay from config (ro)
      /tmp from tmp-volume (rw)
      /var/lib/hubble-relay/tls from tls (ro)
Conditions:
  Type           Status
  PodScheduled   False
Volumes:
  tmp-volume:
    Type:       EmptyDir (a temporary directory that shares a pod's lifetime)
    Medium:
    SizeLimit:  
  config:
    Type:      ConfigMap (a volume populated by a ConfigMap)
    Name:      hubble-relay-config
    Optional:  false
  tls:
    Type:        Projected (a volume that contains injected data from multiple sources)
    SecretName:  hubble-relay-client-certs
    Optional:    false
QoS Class:       BestEffort
Node-Selectors:  kubernetes.io/os=linux
Tolerations:     node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                 node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type     Reason            Age                    From               Message
  ----     ------            ----                   ----               -------
  Warning  FailedScheduling  2m56s (x2 over 8m26s)  default-scheduler  0/3 nodes are available: 3 node(s) had untolerated taint(s). no new claims to deallocate, preemption: 0/3 nodes are available: 3 Preemption is not helpful for scheduling.
  Warning  FailedScheduling  16m (x5 over 37m)      default-scheduler  0/1 nodes are available: 1 node(s) had untolerated taint(s). no new claims to deallocate, preemption: 0/1 nodes are available: 1 Preemption is not helpful for scheduling.
  Warning  FailedScheduling  11m                    default-scheduler  0/3 nodes are available: 3 node(s) had untolerated taint(s). no new claims to deallocate, preemption: 0/3 nodes are available: 3 Preemption is not helpful for scheduling.
```


```py
kubectl describe pod -n kube-system   hubble-ui-5d55f5dcbf-7m66f
```

```py
(.venv313) kim@controlplane:~/lab/kubespray$ kubectl describe pod -n kube-system   hubble-ui-5d55f5dcbf-7m66f
Name:             hubble-ui-5d55f5dcbf-7m66f
Namespace:        kube-system
Priority:         0
Service Account:  hubble-ui
Node:             
Labels:           app.kubernetes.io/name=hubble-ui
                  app.kubernetes.io/part-of=cilium
                  helm.sh/chart=cilium-1.20.2
                  k8s-app=hubble-ui
                  pod-template-hash=5d55f5dcbf
Annotations:      
Status:           Pending
SeccompProfile:   RuntimeDefault
IP:
IPs:              
Controlled By:    ReplicaSet/hubble-ui-5d55f5dcbf
Containers:
  frontend:
    Image:        quay.io/cilium/hubble-ui:v0.13.6@sha256:049a80a03585c043d0c3121bdc518c72b0fd42bae07e4bcce0fdb8f1e88041d0
    Port:         8081/TCP (http)
    Host Port:    0/TCP (http)
    Liveness:     http-get http://:http/healthz delay=0s timeout=1s period=10s #success=1 #failure=3
    Readiness:    http-get http://:http/ delay=0s timeout=1s period=10s #success=1 #failure=3
    Environment:  
    Mounts:
      /etc/nginx/conf.d/default.conf from hubble-ui-nginx-conf (rw,path="nginx.conf")
      /tmp from tmp-dir (rw)
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-jp9m7 (ro)
  backend:
    Image:      quay.io/cilium/hubble-ui-backend:v0.13.6@sha256:83b3fc763f3d49948c306bf49b08277383e195904b9ca5c0c0022b2112628787
    Port:       8090/TCP (grpc)
    Host Port:  0/TCP (grpc)
    Environment:
      EVENTS_SERVER_PORT:  8090
      FLOWS_API_ADDR:      hubble-relay:80
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-jp9m7 (ro)
Conditions:
  Type           Status
  PodScheduled   False
Volumes:
  hubble-ui-nginx-conf:
    Type:      ConfigMap (a volume populated by a ConfigMap)
    Name:      hubble-ui-nginx
    Optional:  false
  tmp-dir:
    Type:       EmptyDir (a temporary directory that shares a pod's lifetime)
    Medium:
    SizeLimit:  256Mi
  kube-api-access-jp9m7:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    Optional:                false
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              kubernetes.io/os=linux
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type     Reason            Age                  From               Message
  ----     ------            ----                 ----               -------
  Warning  FailedScheduling  5m52s (x2 over 11m)  default-scheduler  0/3 nodes are available: 3 node(s) had untolerated taint(s). no new claims to deallocate, preemption: 0/3 nodes are available: 3 Preemption is not helpful for scheduling.
  Warning  FailedScheduling  19m (x5 over 40m)    default-scheduler  0/1 nodes are available: 1 node(s) had untolerated taint(s). no new claims to deallocate, preemption: 0/1 nodes are available: 1 Preemption is not helpful for scheduling.
  Warning  FailedScheduling  13m                  default-scheduler  0/3 nodes are available: 3 node(s) had untolerated taint(s). no new claims to deallocate, preemption: 0/3 nodes are available: 3 Preemption is not helpful for scheduling.
```


```txt
echo "===== Node 상태 및 Taint ====="

kubectl get nodes -o json | jq -r '
.items[] |
"NODE: \(.metadata.name)",
"READY: \([.status.conditions[] | select(.type == "Ready")][0].status)",
"TAINTS:",
((.spec.taints // [])[]? |
  "  \(.key)=\(.value // ""):\(.effect)"),
""
'
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


| 노드 | Taint | 의미 |
| --- | --- | --- |
| controlplane | `control-plane:NoSchedule` | 일반 Pod의 Control Plane 배치 제한 |
| worker1 | `disk-pressure:NoSchedule` | 디스크 압박 상태로 일반 Pod 배치 제한 |
| worker2 | `disk-pressure:NoSchedule` | 디스크 압박 상태로 일반 Pod 배치 제한 |

Hubble Pod들은 이 Taint들을 허용하는 Toleration이 없어 세 노드 모두에서 스케쥴이 거부된것이다. 중요한 점은 Worker1과 2가 모두 Disk Pressure를 받기 때문에 이 Taint가 붙은것이다.

```py
(.venv313) kim@controlplane:~/lab/kubespray$ echo "===== Worker DiskPressure Condition ====="

for NODE in worker1 worker2; do
  echo "===== $NODE ====="
  kubectl get node "$NODE" -o json | jq '{
    conditions: [
      .status.conditions[]
      | select(.type == "DiskPressure" or .type == "Ready")
      | {type, status, reason, message}
    ],
    taints: .spec.taints,
    ephemeral_storage_capacity: .status.capacity["ephemeral-storage"],
    ephemeral_storage_allocatable: .status.allocatable["ephemeral-storage"]
  }'
done
===== Worker DiskPressure Condition =====
===== worker1 =====
{
  "conditions": [
    {
      "type": "DiskPressure",
      "status": "True",
      "reason": "KubeletHasDiskPressure",
      "message": "kubelet has disk pressure"
    },
    {
      "type": "Ready",
      "status": "True",
      "reason": "KubeletReady",
      "message": "kubelet is posting ready status"
    }
  ],
  "taints": [
    {
      "effect": "NoSchedule",
      "key": "node.kubernetes.io/disk-pressure",
      "timeAdded": "2026-12-27T12:44:46Z"
    }
  ],
  "ephemeral_storage_capacity": "10218772Ki",
  "ephemeral_storage_allocatable": "8369044260"
}
===== worker2 =====
{
  "conditions": [
    {
      "type": "DiskPressure",
      "status": "True",
      "reason": "KubeletHasDiskPressure",
      "message": "kubelet has disk pressure"
    },
    {
      "type": "Ready",
      "status": "True",
      "reason": "KubeletReady",
      "message": "kubelet is posting ready status"
    }
  ],
  "taints": [
    {
      "effect": "NoSchedule",
      "key": "node.kubernetes.io/disk-pressure",
      "timeAdded": "2026-12-27T12:44:45Z"
    }
  ],
  "ephemeral_storage_capacity": "10218772Ki",
  "ephemeral_storage_allocatable": "8369044260"
}
```


ansible로 각 노드 디스크 상태 수집

```py
ANSIBLE_INVENTORY=./inventory/mycluster/hosts.yaml \
ansible kube_node -b -m shell -a '
echo "====== NODE: $(hostname) ======="

echo
echo "====== FileSystem ======="
df -hT / /var/lib/containerdd /var/lib/kubelet /var/log 2>/dev/null
'/

===== 1. Filesystem =====
Filesystem                        Type  Size  Used Avail Use% Mounted on
/dev/mapper/ubuntu--vg-ubuntu--lv ext4  9.8G  8.2G  1.2G  88% /
/dev/mapper/ubuntu--vg-ubuntu--lv ext4  9.8G  8.2G  1.2G  88% /
/dev/mapper/ubuntu--vg-ubuntu--lv ext4  9.8G  8.2G  1.2G  88% /
/dev/mapper/ubuntu--vg-ubuntu--lv ext4  9.8G  8.2G  1.2G  88% /

```


현재 Mac OS의 디스크 용량은 넉넉치 않다. 하지만 thin provisioning을 활용하면 어떻게든 해결할 수 있지 않을까?

각 노드에서 vmdk 디스크 사용량을 확장한다음 다시 부팅해보자.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


worker들만 껏다켰는데 kubectl이 안된다. etcd접근에 실패하면서 API Server가 죽어버렸다.

```txt
etcdserver: request timed out

172.16.175.132:2379
connect: no route to host

172.16.175.133:2379
connect: no route to host

FATAL:
PostStartHook "start-service-ip-repair-controllers" failed:
unable to perform initial IP and Port allocation check
```

현재 etcd는 `controlplane`, `worker1`, `worker2` 세 노드에 구성되어 있다. 3멤버 etcd는 정상적인 쓰기 처리를 위해 최소 2멤버의 과반수 합의가 필요하기 때문에 하나 이상의 워커의 etcd가 복구되어야 한다


 `6443 connection refused`는 그 결과로 API Server가 종료된 뒤 나타난 증상이다.


```py
kim@controlplane:~/lab/kubespray$ ansible -i /home/kim/lab/kubespray/inventory/mycluster/hosts.yaml \
  worker1,worker2 -b -m shell -a '
echo "===== NODE ====="
hostname

echo
echo "===== BLOCK DEVICES ====="
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS

echo
echo "===== PHYSICAL VOLUMES ====="
pvs

echo
echo "===== VOLUME GROUPS ====="
vgs

echo
echo "===== LOGICAL VOLUMES ====="
lvs -o lv_name,vg_name,lv_size,devices

echo
echo "===== ROOT FILESYSTEM ====="
df -hT /
df -ih /
'
worker1 | CHANGED | rc=0 >>
===== NODE =====
worker1

===== BLOCK DEVICES =====
NAME                       SIZE TYPE FSTYPE      MOUNTPOINTS
loop0                     66.8M loop squashfs    /snap/core24/1643
loop1                      1.5M loop squashfs    /snap/hwctl/123
loop2                      1.5M loop squashfs    /snap/hwctl/146
loop3                     50.1M loop squashfs    /snap/snapd/27710
sda                         60G disk
├─sda1                     953M part vfat        /boot/efi
├─sda2                     1.8G part ext4        /boot
└─sda3                    17.3G part LVM2_member
  └─ubuntu--vg-ubuntu--lv   10G lvm  ext4        /
sr0                        2.7G rom  iso9660

===== PHYSICAL VOLUMES =====
  PV         VG        Fmt  Attr PSize   PFree
  /dev/sda3  ubuntu-vg lvm2 a--  >
===== NODE =====
worker2

===== BLOCK DEVICES =====
NAME                       SIZE TYPE FSTYPE      MOUNTPOINTS
loop0                      1.5M loop squashfs    /snap/hwctl/146
loop1                     66.8M loop squashfs    /snap/core24/1643
loop2                     50.1M loop squashfs    /snap/snapd/27710
loop3                      1.5M loop squashfs    /snap/hwctl/123
sda                         60G disk
├─sda1                     953M part vfat        /boot/efi
├─sda2                     1.8G part ext4        /boot
└─sda3                    17.3G part LVM2_member
  └─ubuntu--vg-ubuntu--lv   10G lvm  ext4        /
sr0                        2.7G rom  iso9660

===== PHYSICAL VOLUMES =====
  PV         VG        Fmt  Attr PSize   PFree
  /dev/sda3  ubuntu-vg lvm2 a--  

**Ubuntu 게스트 운영체제가 인식하는 가상 디스크**

```py
===== BLOCK DEVICES =====
NAME                       SIZE TYPE FSTYPE      MOUNTPOINTS
loop0                     66.8M loop squashfs    /snap/core24/1643
loop1                      1.5M loop squashfs    /snap/hwctl/123
loop2                      1.5M loop squashfs    /snap/hwctl/146
loop3                     50.1M loop squashfs    /snap/snapd/27710
sda                         60G disk
├─sda1                     953M part vfat        /boot/efi
├─sda2                     1.8G part ext4        /boot
└─sda3                    17.3G part LVM2_member
  └─ubuntu--vg-ubuntu--lv   10G lvm  ext4        / 
sr0                        2.7G rom  iso9660
```

```py
ansible -i /home/kim/lab/kubespray/inventory/mycluster/hosts.yaml \
  worker1 -b -m shell -a '
set -e

echo "===== 1. growpart 확인 ====="
command -v growpart

echo
echo "===== 2. 파티션 확장 ====="
growpart /dev/sda 3

echo
echo "===== 3. LVM PV 확장 ====="
pvresize /dev/sda3

echo
echo "===== 4. Root LV 및 파일시스템 확장 ====="
lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv

echo
echo "===== 5. 결과 확인 ====="
lsblk
pvs
vgs
lvs
df -hT /
'

===== 5. 결과 확인 =====
NAME                      MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
loop0                       7:0    0 66.8M  1 loop /snap/core24/1643
loop1                       7:1    0  1.5M  1 loop /snap/hwctl/123
loop2                       7:2    0  1.5M  1 loop /snap/hwctl/146
loop3                       7:3    0 50.1M  1 loop /snap/snapd/27710
sda                         8:0    0   60G  0 disk
├─sda1                      8:1    0  953M  0 part /boot/efi
├─sda2                      8:2    0  1.8G  0 part /boot
└─sda3                      8:3    0 57.3G  0 part
  └─ubuntu--vg-ubuntu--lv 252:0    0 57.3G  0 lvm  /
sr0                        11:0    1  2.7G  0 rom
  PV         VG        Fmt  Attr PSize   PFree
  /dev/sda3  ubuntu-vg lvm2 a--  

```py
===== 5. 결과 확인 =====
NAME                      MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
loop0                       7:0    0  1.5M  1 loop /snap/hwctl/146
loop1                       7:1    0 66.8M  1 loop /snap/core24/1643
loop2                       7:2    0 50.1M  1 loop /snap/snapd/27710
loop3                       7:3    0  1.5M  1 loop /snap/hwctl/123
sda                         8:0    0   60G  0 disk
├─sda1                      8:1    0  953M  0 part /boot/efi
├─sda2                      8:2    0  1.8G  0 part /boot
└─sda3                      8:3    0 57.3G  0 part
  └─ubuntu--vg-ubuntu--lv 252:0    0 57.3G  0 lvm  /
sr0                        11:0    1  2.7G  0 rom
  PV         VG        Fmt  Attr PSize   PFree
  /dev/sda3  ubuntu-vg lvm2 a--  

1. etcd 상태를 확인한다.
2. worker1을 정상 종료하고 Fusion에서 가상 디스크 용량을 확장한다.
3. Ubuntu에서 파티션 → LVM PV → LV → 파일시스템 순서로 확장한다.
4. worker1의 Ready 상태와 etcd 정상 여부를 확인한다.
5. 같은 절차로 worker2를 확장한다.

노드가 모두 Ready인지 확인한다.


```py
kubectl get nodes -o wide 
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


```py
kubectl describe nodes worker1
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


```py
kubectl describe nodes worker2
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


```py
kubectl get events -A --sort-by=.lastTimestamp
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


## 11. Cilium 적용 및 네트워크 검증

클러스터 기본 상태를 확인한 뒤 Cilium을 구성한다. 설치 방식은 Kubespray의 Cilium 통합 설정 또는 공식 Cilium CLI 중 하나로 일관되게 선택한다. Kubespray가 관리하는 CNI 설정과 별도 CLI 설치 설정이 충돌하지 않도록 설치 경로를 먼저 결정한다.

검증 항목:

- Cilium agent가 모든 노드에서 정상 실행되는가?
- Cilium operator가 정상인가?
- Pod 간 통신이 되는가?
- 서로 다른 노드에 배치된 Pod 간 통신이 되는가?
- Service ClusterIP 통신이 되는가?
- DNS 조회가 되는가?
- NetworkPolicy가 기대한 대로 허용/차단하는가?


```py
k -n kube-system get ds,pods -o wide | grep -i cilium
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


```py
k -n kube-system get ds
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


```py
k -n kube-system get podss -l k8s-app=cilium -o wide
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


\[캡처 플레이스홀더 24 — Cilium status 및 agent 상태\]


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


Cilium Agent가 정상인지 확인했으니 데이터 플레인이 정상적으로 통신된는지 확인한다.

1. 테스트용 pod 생성

```py
k create ns cilium-test
```


서로 다른 노드에 Pod를 배치하기 위해 다음 Yaml을 작성한다.

```py
apiVersion: v1
kind: Pod
metadata:
  name: net-test-1
  namespace: cilium-test
  labels:
    app: net-test-1
spec:
  nodeSelector:
    kubernetes.io/hostname: controlplane
  containers:
  - name: test
    image: busybox:1.36
    command: ["sh", "-c", "sleep 36000"]
---
apiVersion: v1
kind: Pod
metadata:
  name: net-test-2
  namespace: cilium-test
  labels:
    app: net-test-2
spec:
  nodeSelector:
    kubernetes.io/hostname: worker1
  containers:
  - name: test
    image: busybox:1.36
    command: ["sh", "-c", "sleep 36000"]
```


```py
k apply -f cilium-test.yaml
```

2. pod 배치 확인


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


net-test1 pod가 pending 상태이다. 이유는 control-plane으로 node-selector를 지정했으나 control-plane은 no-schedule 라벨이 붙어있어 스케쥴링이 안되기 때문이다. 따라서 Pod에 toleration이 있어야 한다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


아래 yaml을 추가하자.

```py
spec:
  tolerations:
  - key: node-role.kubernetes.io/control-plane
    operator: Exists
    effect: NoSchedule
```


다시 k apply -f cilium-tesy.yaml

```py
kim@controlplane:/cilium-test$ k apply -f cilium-tesy.yaml
pod/net-test-1 configured
pod/net-test-2 unchanged
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


3. 서로 다른 노드에 배치된 pod끼리 ping 테스트

```py
k exec -n cilium-test net-test-1 -- ping -c 4 
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


```py
 k exec -n cilium-test net-test-2 -- \
ping -c 4 
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


\[서로 다른 Worker node에 배치된 테스트 Pod 간 통신\]


4. ClusterIP 통신

현재 컨테이너는 http 서버가 아니기 때문에 curl을 하면 테스트하면 실패한다. nginx 이미지를 통해 웹서버를 먼저 구축한다.

```py
k run web-server \
  -n cilium-test \
  --image=nginx:alpine \
  --labels=app=web-server
```


```py
kim@controlplane:/cilium-test$ k get pods -n cilium-test -o wide
NAME         READY   STATUS    RESTARTS   AGE   IP              NODE           NOMINATED NODE   READINESS GATES
net-test-1   1/1     Running   0          23m   10.233.64.118   controlplane              
net-test-2   1/1     Running   0          23m   10.233.65.246   worker1                   
web-server   1/1     Running   0          13s   10.233.66.181   worker2                   
```


```py
kim@controlplane:/cilium-test$ k expose pod web-server \
> -n cilium-test \
> --name=web-svc \
> --port=80 \
> --target-port=80
service/web-svc exposed

kim@controlplane:/cilium-test$ kubectl get svc -n cilium-test
NAME           TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
net-test-svc   ClusterIP   10.233.21.98           80/TCP    6m34s
web-svc        ClusterIP   10.233.26.4            80/TCP    13s
```


net-test1로 wget 테스트

```py
kubectl exec -n cilium-test net-test-1 -- \
  wget -qO- http://web-svc


Welcome to nginx!

html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }


Welcome to nginx!

If you see this page, nginx is successfully installed and working.
Further configuration is required for the web server, reverse proxy,
API gateway, load balancer, content cache, or other features.


For online documentation and support please refer to
nginx.org.

To engage with the community please visit
community.nginx.org.

For enterprise grade support, professional services, additional
security features and capabilities please refer to
f5.com/nginx.


Thank you for using nginx.


kim@controlplane:/cilium-test$
```

```py
net-test-1
    |
    | wget http://web-svc
    |
    v
CoreDNS
    |
    | web-svc → ClusterIP
    |
    v
Service (ClusterIP)
    |
    | Service Routing
    |
    v
Nginx Pod
    |
    v
HTTP Response
```


DNS 조회 검증

```py
kubectl exec -n cilium-test net-test-1 -- cat /etc/resolv.conf
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


Nginx  Service FQDN 조회

```py
kubectl exec -n cilium-test net-test-1 -- \
  nslookup web-svc.cilium-test.svc.cluster.local
```


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


5. NetworkPolicy Test

web-server pod로 들어오는 모든 Ingress 트래픽을 차단


`nano deny-web-ingress.yaml`

```py
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-web-ingress
  namespace: cilium-test
spec:
  podSelector:
    matchLabels:
      app: web-server
  policyTypes:
  - Ingress
  ingress: []
```

1. `app=web-server` 라벨을 가진 Pod를 선택한다.
2. 해당 Pod에 Ingress 정책을 적용한다.
3. 허용 규칙이 비어 있으므로 모든 Ingress 트래픽을 차단한다.
4. Egress 트래픽은 이 정책의 영향을 받지 않는다.


> 이미지 캡처는 [원본 Notion 문서](https://app.notion.com/p/43caa16a5aa48113bbc6e14400316e34)에서 확인할 수 있습니다.


```py
kim@controlplane:/cilium-test$ kubectl get networkpolicy -n cilium-test
NAME               POD-SELECTOR     AGE
deny-web-ingress   app=web-server   24s
```


```py
kim@controlplane:/cilium-test$ kubectl describe networkpolicy deny-web-ingress -n cilium-test
Name:         deny-web-ingress
Namespace:    cilium-test
Created on:   2026-12-30 21:04:09 +0900 KST
Labels:       
Annotations:  
Spec:
  PodSelector:     app=web-server
  Allowing ingress traffic:
     (Selected pods are isolated for ingress connectivity)
  Not affecting egress traffic
  Policy Types: Ingress
```

timeout이 발생한것으로 보아 정상적용이 된것 같다.

```py
kim@controlplane:/cilium-test$ kubectl exec -n cilium-test net-test-1 -- \
  wget -T 3 -qO- http://web-svc
wget: download timed out
command terminated with exit code 1
```

이후 테스트를 위해 network-policy yaml 파일에서 net-test1 pod만 허용해보자

```py
kim@controlplane:/cilium-test$ cat deny-web-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-web-ingress
  namespace: cilium-test
spec:
  podSelector:
    matchLabels:
      app: web-server
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: net-test-1
    ports:
    - protocol: TCP
      port: 80
kim@controlplane:/cilium-test$
```

```py
kim@controlplane:/cilium-test$ kubectl exec -n cilium-test net-test-1 -- \
  wget -T 3 -qO- http://web-svc


Welcome to nginx!

html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }


Welcome to nginx!

If you see this page, nginx is successfully installed and working.
Further configuration is required for the web server, reverse proxy,
API gateway, load balancer, content cache, or other features.


For online documentation and support please refer to
nginx.org.

To engage with the community please visit
community.nginx.org.

For enterprise grade support, professional services, additional
security features and capabilities please refer to
f5.com/nginx.


Thank you for using nginx.


kim@controlplane:/cilium-test$ kubectl exec -n cilium-test net-test-2 -- \
  wget -T 3 -qO- http://web-svc
wget: download timed out
command terminated with exit code 1
kim@controlplane:/cilium-
```


```py
kim@controlplane:/cilium-test$ kubectl exec -n cilium-test net-test-2 -- \
  wget -T 3 -qO- http://web-svc
wget: download timed out
command terminated with exit code 1
kim@controlplane:/cilium-test$
```

net1에서 html 을 받고, net2에서 차단되면 Networkpolicy 적용이 되고 있는것이다.

\[Cilium NetworkPolicy 허용/차단 검증\]


[Kubespray 설치 의존관계 및 오류 분석 — Control Plane 401 / CNI 미도달 (2026-12-26)](https://app.notion.com/p/442aa16a5aa48157bb12dfc11b06db4c)

[Kubespray API Server 401 복구 및 Static Pod 백업 파일 원인 분석 (2026-12-27)](https://app.notion.com/p/443aa16a5aa481b89d7ac326d6938a99)

[Thin Provisioning vs Thick Provisioning: VMware와 Kubernetes 디스크 운영](https://app.notion.com/p/443aa16a5aa481a38aa7cb69de638265)
