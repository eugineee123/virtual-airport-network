# 🔗 프로젝트 PDF 보고서

<div align="center">

[![Canva PDF](https://img.shields.io/badge/Canva-가상%20공항%20네트워크%20인프라%20구축%20및%20설계%20보고서-00C4CC)](캔바_링크)

# ✈️ Virtual Airport Network Infrastructure

### 가상 공항 사내 네트워크 인프라 설계 및 구축

복합 공항 환경을 모델링하여 **망 분리 · 고가용성 · 접근 제어 · 인프라 모니터링**을 구현한  
Cisco Packet Tracer 기반 엔터프라이즈 네트워크 프로젝트입니다.

<br/>

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Cisco IOS](https://img.shields.io/badge/Cisco_IOS-049FD9?style=for-the-badge&logo=cisco&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white)

</div>

---

## 📌 Project Overview

공항은 사내 부서뿐 아니라 관제 시설, 정부부처, 유관기관, 외부 서비스망이 함께 연결되는 복합 네트워크 환경입니다.  
본 프로젝트에서는 이러한 특성을 반영하여 각 구역을 논리적으로 분리하고, 허가된 트래픽만 통신하도록 제어하면서도 주요 서비스의 연속성을 확보하는 네트워크를 설계했습니다.

| 항목 | 내용 |
|---|---|
| **프로젝트명** | 가상 공항 사내 네트워크 인프라 설계 및 구축 |
| **진행 기간** | 2026.06.15 ~ 2026.07.08 |
| **수행 과정** | NIPA-CISCO 네트워크 엔터프라이즈 자동화 과정 |
| **구현 환경** | Cisco Packet Tracer, Cisco IOS |
| **핵심 목표** | 다기관 망 분리, 게이트웨이 이중화, 동적 라우팅, 접근 통제, 중앙 모니터링 |
| **담당 범위** | 요구사항 분석, 토폴로지 설계, 장비 설정, 검증 시나리오 작성, 트러블슈팅, 기술 문서화 |

---

## 🎯 Design Goals

| 목표 | 구현 내용 |
|---|---|
| **Network Segmentation** | 공항 사내망, 정부부처·유관기관망, 관제탑망, 외부 서비스망 분리 |
| **High Availability** | HSRP 기반 기본 게이트웨이 이중화 및 장애 전환 |
| **Dynamic Routing** | OSPF 기반 구역 간 경로 학습 및 라우팅 관리 |
| **Access Control** | Extended ACL을 통한 사용자·대역·서비스별 통신 제어 |
| **Infrastructure Security** | Port Security, BPDU Guard, Root Guard, DHCP Snooping 적용 |
| **Centralized Management** | SSH, SNMP, Syslog, NTP 기반 원격 관리 및 모니터링 |
| **Service Integration** | DHCP, DNS, HTTP, FTP, SMTP/POP3, NAT/PAT, Port Forwarding 구현 |

---

## 🛠️ Tech Stack

### Network & Routing

![OSPF](https://img.shields.io/badge/OSPF-Dynamic_Routing-005571?style=flat-square)
![HSRP](https://img.shields.io/badge/HSRP-Gateway_Redundancy-005571?style=flat-square)
![VLAN](https://img.shields.io/badge/VLAN-Network_Segmentation-005571?style=flat-square)
![802.1Q](https://img.shields.io/badge/802.1Q-Trunking-005571?style=flat-square)
![Router on a Stick](https://img.shields.io/badge/Router--on--a--Stick-Inter_VLAN_Routing-005571?style=flat-square)
![ACL](https://img.shields.io/badge/Extended_ACL-Traffic_Control-005571?style=flat-square)

### Network Services

![DHCP](https://img.shields.io/badge/DHCP-IP_Automation-6f42c1?style=flat-square)
![DNS](https://img.shields.io/badge/DNS-Name_Resolution-6f42c1?style=flat-square)
![HTTP](https://img.shields.io/badge/HTTP-Web_Service-6f42c1?style=flat-square)
![FTP](https://img.shields.io/badge/FTP-File_Transfer-6f42c1?style=flat-square)
![SMTP POP3](https://img.shields.io/badge/SMTP%2FPOP3-Mail_Service-6f42c1?style=flat-square)
![NAT PAT](https://img.shields.io/badge/NAT%2FPAT-Address_Translation-6f42c1?style=flat-square)

### Security & Management

![SSH](https://img.shields.io/badge/SSH-Secure_Remote_Access-2ea44f?style=flat-square)
![SNMP](https://img.shields.io/badge/SNMP-Network_Monitoring-2ea44f?style=flat-square)
![Syslog](https://img.shields.io/badge/Syslog-Log_Collection-2ea44f?style=flat-square)
![NTP](https://img.shields.io/badge/NTP-Time_Synchronization-2ea44f?style=flat-square)
![Port Security](https://img.shields.io/badge/Port_Security-Endpoint_Control-2ea44f?style=flat-square)
![BPDU Guard](https://img.shields.io/badge/BPDU_Guard-L2_Protection-2ea44f?style=flat-square)
![DHCP Snooping](https://img.shields.io/badge/DHCP_Snooping-Rogue_DHCP_Blocking-2ea44f?style=flat-square)

---

## 🏗️ Network Architecture

```mermaid
flowchart TB
    subgraph A0["Area 0 · 공항 사내망"]
        USERS["업무 PC VLAN<br/>운영 · 운항 · 네트워크 관리"]
        SERVERS["업무 서버 VLAN<br/>HTTP · FTP"]
        MGMT["관리 서버<br/>SNMP · Syslog · NTP"]
        DNSMAIL["DNS / Mail 서버<br/>DNS · SMTP · POP3"]
        R1["R1"]
        R2["R2"]
        DHCP["DHCP Router"]

        USERS --> R1
        USERS --> R2
        SERVERS --> R1
        SERVERS --> R2
        MGMT --> R1
        DNSMAIL --> R2
        DHCP --> USERS
        R1 <-->|"HSRP"| R2
    end

    subgraph A2["정부부처 · 유관기관망"]
        R3["R3"]
        R4["R4"]
        GOV["관세 · 검역 네트워크"]
        R3 --> GOV
        R4 --> GOV
    end

    subgraph A3["관제탑망"]
        R5["R5"]
        R6["R6"]
        R7["R7"]
        ATC["관제 PC / 관제·DNS 서버"]
        R5 --> R6
        R5 --> R7
        R6 --> ATC
        R7 --> ATC
    end

    subgraph A4["외부 서비스망"]
        R8["R8"]
        WR["Wireless Router<br/>NAT/PAT · Port Forwarding"]
        INTERNET["Internet Server / Mobile Client"]
        R8 --> WR --> INTERNET
    end

    R1 <-->|"OSPF · ACL"| R4
    R2 <-->|"OSPF · ACL"| R3
    R2 <-->|"OSPF · ACL"| R5
    R1 <-->|"OSPF · ACL"| R8
```

### Network Zones

| 구역 | 주요 역할 | 핵심 구성 |
|---|---|---|
| **공항 사내망** | 업무·서버·관리 트래픽 처리 | VLAN 10~70, HSRP, DHCP, DNS/Mail, 관리 서버 |
| **정부부처·유관기관망** | 관세·검역 업무 분리 | 독립 서브넷, VLAN, HSRP, ACL |
| **관제탑망** | 관제 서비스 및 지정 서버 접근 | 독립 주소 대역, OSPF, 서비스별 ACL |
| **외부 서비스망** | 인터넷·모바일 단말 연계 | NAT/PAT, HTTP Port Forwarding, 무선 DHCP |

---

## ✨ Key Features

### 1. VLAN 기반 업무망 분리
- 운영, 운항, 네트워크 관리, 서버, 관리 인프라를 용도별 VLAN으로 분리
- Router-on-a-Stick을 이용한 Inter-VLAN Routing 구성
- 비인가 VLAN 간 통신은 ACL로 차단하고 필요한 업무 서비스만 허용

### 2. HSRP 기반 게이트웨이 이중화
- R1/R2 및 주요 구간에 가상 게이트웨이 구성
- Active 장비 또는 인터페이스 장애 시 Standby 장비로 게이트웨이 역할 전환
- 장애 전후 Ping 및 HSRP 상태 변화를 통해 Failover 검증

### 3. OSPF 기반 동적 라우팅
- 각 네트워크 구역을 OSPF로 연계
- 경로 변경 및 네트워크 확장에 유연하게 대응
- ACL 적용 시 OSPF 패킷을 우선 허용하여 라우팅 인접 관계 유지

### 4. 서비스 단위 접근 제어
- 출발지·목적지·프로토콜·포트 기준 Extended ACL 구성
- 업무 사용자별 HTTP/FTP 접근 대상 제한
- 네트워크 관리 PC만 라우터 SSH 접속 허용
- 기관·부서 간 직접 통신은 차단하면서 승인된 서버 접근은 허용

### 5. 중앙 관리 및 모니터링
- **Syslog**: 인터페이스 Down/Up 이벤트 중앙 수집
- **SNMP**: MIB Browser를 통한 장비 상태 조회
- **NTP**: 네트워크 장비 시간 동기화
- **SSH**: Telnet 대신 암호화된 원격 관리 적용

### 6. L2 보안 강화
- Port Security를 통한 비인가 단말 제한
- BPDU Guard를 통한 비인가 스위치 연결 차단
- Root Guard를 통한 STP Root 변경 방지
- DHCP Snooping을 통한 Rogue DHCP Server 차단
- 미사용 포트 Shutdown 및 Parking VLAN 격리

---

## 🧪 Validation Scenarios

총 **11개의 시나리오**를 작성하고, 기대 결과와 실제 결과를 비교하여 네트워크 기능을 검증했습니다.

<details>
<summary><b>검증 시나리오 전체 보기</b></summary>

<br/>

| No. | 검증 항목 | 결과 |
|---:|---|:---:|
| 1 | VLAN별 DHCP 자동 할당 | ✅ |
| 2 | HSRP 게이트웨이 장애 전환 | ✅ |
| 3 | 지정 업무 서버 HTTP/FTP 접근 | ✅ |
| 4 | 내부 VLAN 간 비인가 통신 차단 | ✅ |
| 5 | 네트워크 관리 PC 전용 SSH 접속 | ✅ |
| 6 | Syslog 로그 중앙 수집 | ✅ |
| 7 | SNMP 조회 및 NTP 시간 동기화 | ✅ |
| 8 | SMTP/POP3 메일 송수신 | ✅ |
| 9 | 정부부처·유관기관망 상호 격리 | ✅ |
| 10 | 관제탑망 접근 통제 및 외부 서비스 연계 | ✅ |
| 11 | BPDU Guard 기반 비인가 스위치 차단 | ✅ |

</details>

---

## 🔧 Troubleshooting

| 문제 | 원인 | 해결 |
|---|---|---|
| ACL 적용 후 OSPF 인접 관계 단절 | ACL의 암묵적 거부로 OSPF 패킷 차단 | ACL 최상단에 `permit ospf any any` 배치 |
| Extended ACL 포트 필터링 오류 | 출발지·목적지 포트 문법 위치 오류 | Cisco IOS ACL 문법에 맞게 포트 위치 수정 |
| ACL 적용 후 정상 트래픽까지 차단 | 필요한 허용 규칙 누락 및 암묵적 거부 | 서비스별 Permit을 명시하고 최종 정책을 의도에 맞게 구성 |
| 초기 토폴로지 복잡도 증가 | 불필요한 AS·라우터·보안 장비 중복 | 검증 가능한 구역 중심으로 토폴로지 단순화 |
| 라우터의 DNS 기능 구성 문제 | 장비 기능과 실습 환경의 제약 | DNS/Mail 전용 서버를 별도로 구성 |
| 원격 관리 보안 취약성 | 초기 Telnet 기반 관리 | SSH 기반 원격 접속으로 변경 |

```text
문제 현상 확인
    ↓
패킷 경로 및 인터페이스 방향 분석
    ↓
Routing Table / ACL / Service 설정 확인
    ↓
원인 가설 수립 및 설정 수정
    ↓
Ping · 서비스 접속 · Match Count로 재검증
```

---

## 📈 What I Learned

이번 프로젝트를 통해 단순히 명령어를 입력하는 것보다, **패킷이 어떤 경로로 이동하고 각 장비의 설정이 서로 어떻게 영향을 주는지 이해하는 과정이 더 중요하다**는 점을 배웠습니다.

특히 OSPF, HSRP, ACL, NAT/PAT, L7 서비스가 동시에 적용된 환경에서 장애 원인을 한 계층씩 분리하여 확인하면서 다음 역량을 강화했습니다.

- 요구사항을 네트워크 구조와 보안 정책으로 변환하는 설계 능력
- 토폴로지 복잡도를 줄이면서 핵심 기능을 유지하는 구조 개선 능력
- 패킷 흐름과 ACL 방향을 기반으로 문제를 추적하는 트러블슈팅 능력
- 기대 결과와 실제 결과를 비교하는 시나리오 기반 검증 능력
- 설정 내용과 설계 의도를 연결하여 설명하는 기술 문서 작성 능력

> **“트러블슈팅을 거치며 깊어진 네트워크 메커니즘의 이해”**

---

## 🔗 프로젝트 시연 영상 

[![Google Drive](https://img.shields.io/badge/Google%20Drive-프로젝트%20시연%20영상-4285F4?logo=googledrive&logoColor=white)](https://drive.google.com/drive/folders/1U2XArdSWpiOovLFuXFlbTL6Dgmje_J0g?usp=drive_link)

<div align="center">

### Network Engineering Portfolio Project

**Designed · Configured · Validated · Documented by 남유진**

</div>
