# ✈️ Virtual Airport Network Infrastructure
### 가상 공항 사내 네트워크 인프라 설계 및 구축

복합 공항 환경을 모델링하여 **망 분리 · 고가용성 · 접근 제어 · 인프라 모니터링**을 구현한 Cisco Packet Tracer 기반 엔터프라이즈 네트워크 프로젝트입니다.

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Cisco IOS](https://img.shields.io/badge/Cisco-IOS-049FD9?style=flat-square&logo=cisco&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-000000?style=flat-square&logo=markdown&logoColor=white)

---

## 📌 Project Overview

공항은 사내 부서뿐 아니라 관제 시설, 정부부처, 유관기관, 외부 서비스망이 함께 연결되는 복합 네트워크 환경입니다.

본 프로젝트에서는 이러한 특성을 반영하여 각 구역을 논리적으로 분리하고, 허가된 트래픽만 통신하도록 제어하면서도 주요 서비스의 연속성을 확보하는 네트워크를 설계했습니다.

초기 토폴로지 설계부터 단계별 구조 개선, 장비 설정, 기능 검증 및 트러블슈팅까지 수행하며 네트워크 인프라 구축 전반의 과정을 경험했습니다.

| 항목 | 내용 |
| :--- | :--- |
| 프로젝트명 | 가상 공항 사내 네트워크 인프라 설계 및 구축 |
| 진행 기간 | 2026.06.15 ~ 2026.07.08 |
| 수행 과정 | NIPA-CISCO 네트워크 엔터프라이즈 자동화 과정 |
| 구현 환경 | Cisco Packet Tracer, Cisco IOS |
| 핵심 목표 | 다기관 망 분리, 게이트웨이 이중화, 동적 라우팅, 접근 통제, 중앙 모니터링 |
| 담당 범위 | 요구사항 분석, 토폴로지 설계, 장비 설정, 검증 시나리오 작성, 트러블슈팅, 기술 문서화 |

> 본 프로젝트는 네트워크 핵심 기술의 학습 및 기능 검증을 목적으로 하는 독립된 시뮬레이션 환경으로, 일부 IP 주소 체계와 보안 정책은 실습 및 테스트의 용이성을 고려하여 구성했습니다.

---

## 🎯 Design Goals

| 목표 | 구현 내용 |
| :--- | :--- |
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

`OSPF` `HSRP` `VLAN` `802.1Q` `Router-on-a-Stick` `Extended ACL`

### Network Services

`DHCP` `DNS` `HTTP` `FTP` `SMTP` `POP3` `NAT` `PAT` `Port Forwarding`

### Security & Management

`SSH` `SNMP` `Syslog` `NTP` `Port Security` `BPDU Guard` `Root Guard` `DHCP Snooping` `Parking VLAN`

---

## 🏗️ Network Architecture

### Logical Architecture

```mermaid
flowchart TB

    subgraph A0["Area 0 · 공항 사내망"]
        direction TB

        PC["업무 PC VLAN<br/>운영 · 운항 · 네트워크 관리<br/>VLAN 10 / 20 / 30"]

        APP["업무 서버 VLAN<br/>HTTP · FTP<br/>VLAN 40 / 50"]

        MGMT["네트워크 관리 서버<br/>SNMP · Syslog · NTP<br/>VLAN 60"]

        MAIL["DNS / Mail 서버<br/>DNS · SMTP · POP3<br/>VLAN 70"]

        DHCP["DHCP Router"]

        SW["L2 Switching / 802.1Q Trunk"]

        PC --- SW
        APP --- SW
        MGMT --- SW
        MAIL --- SW
        DHCP --- SW

        SW --- R1["R1 · Standby"]
        SW --- R2["R2 · Active"]

        R1 -.-|"HSRP"| R2
    end

    subgraph A4["Area 4 · 외부 서비스망"]
        direction TB

        R8["R8"]
        WR["Wireless Router<br/>NAT/PAT · Port Forwarding"]
        WEB["Internet Server<br/>DNS · HTTP"]
        MOBILE["Mobile Client"]

        R8 --- WR
        WR --- WEB
        WR --- MOBILE
    end

    subgraph A2["Area 2 · 정부부처 / 유관기관망"]
        direction TB

        R4["R4 · Standby"]
        R3["R3 · Active"]

        R3 -.-|"HSRP"| R4

        CUSTOMS["관세 VLAN 10"]
        QUARANTINE["검역 VLAN 20"]

        R3 --- CUSTOMS
        R3 --- QUARANTINE
        R4 --- CUSTOMS
        R4 --- QUARANTINE

        CUSTOMS --- CPC["관세 PC"]
        QUARANTINE --- QPC["검역 PC"]
    end

    subgraph A3["Area 3 · 관제탑망"]
        direction TB

        R5["R5"]
        R6["R6"]
        R7["R7"]

        R5 --- R6
        R5 --- R7
        R6 --- R7

        R6 --- CS["관제 / DNS 서버<br/>DNS · HTTP · FTP"]
        R7 --- CP["관제 PC"]
    end

    R1 ---|"OSPF · ACL"| R8
    R1 ---|"OSPF · ACL"| R4
    R2 ---|"OSPF · ACL"| R3
    R2 ---|"OSPF · ACL"| R5

    classDef core fill:#1d4ed8,stroke:#60a5fa,color:#fff
    classDef service fill:#334155,stroke:#94a3b8,color:#fff
    classDef network fill:#0f766e,stroke:#5eead4,color:#fff

    class R1,R2,R3,R4,R5,R6,R7,R8 core
    class APP,MGMT,MAIL,DHCP,WEB,CS service
    class SW,WR,CUSTOMS,QUARANTINE network
```

> 위 아키텍처는 최종 토폴로지의 주요 네트워크 구역, 서비스 구성 및 연결 관계를 표현한 논리적 구성도입니다. 가독성을 위해 세부 스위치, 물리 인터페이스 및 일부 연결을 생략했으며, HSRP 점선은 논리적인 이중화 관계를 의미합니다.

### Final Network Topology

<p align="center">
<img width="603" height="348" alt="full_topology" src="https://github.com/user-attachments/assets/e1fb3177-058d-4b31-b02b-8b76132ef2ea" />
</p>

<p align="center">
  <em>Cisco Packet Tracer 기반 최종 네트워크 토폴로지</em>
</p>

### Network Zones

| 구역 | 주요 역할 | 핵심 구성 |
| :--- | :--- | :--- |
| **공항 사내망 (Area 0)** | 업무·서버·관리 트래픽 처리 | VLAN 10, 20, 30, 40, 50, 60, 70, HSRP, DHCP, DNS/Mail, 관리 서버 |
| **정부부처·유관기관망 (Area 2)** | 관세·검역 업무 분리 | 독립 서브넷, VLAN, HSRP, ACL |
| **관제탑망 (Area 3)** | 관제 서비스 및 지정 서버 접근 | 독립 주소 대역, OSPF, 서비스별 ACL |
| **외부 서비스망 (Area 4)** | 외부 웹 서비스 및 모바일 단말 연계 | NAT/PAT, HTTP Port Forwarding, 무선 DHCP |

### Network Address Plan

| 구역 | 주요 네트워크 대역 | 서브넷 구성 |
| :--- | :--- | :--- |
| 공항 사내망 | `10.0.0.0/24` | /27 단위 VLAN 분할 |
| 정부부처·유관기관망 | `30.0.0.0/24` | /25 단위 VLAN 분할 |
| 관제탑망 | `50.0.0.0/24` | /28 단위 서브넷 분할 |
| 외부 서비스망 | `192.168.0.0/24` | 무선 및 유선 종단 장비 |

### Airport Internal VLAN

| VLAN | 용도 | 네트워크 대역 | HSRP Virtual IP |
| :---: | :--- | :--- | :--- |
| 10 | 운영 PC | `10.0.0.0/27` | `10.0.0.1` |
| 20 | 운항 PC | `10.0.0.32/27` | `10.0.0.33` |
| 30 | 네트워크 관리 PC | `10.0.0.64/27` | `10.0.0.65` |
| 40 | 운영 서버 | `10.0.0.96/27` | `10.0.0.97` |
| 50 | 운항 서버 | `10.0.0.128/27` | `10.0.0.129` |
| 60 | 네트워크 관리 서버 | `10.0.0.160/27` | `10.0.0.161` |
| 70 | DNS/Mail 서버 | `10.0.0.192/27` | `10.0.0.193` |

---

## ✨ Key Features

### 1. VLAN 기반 업무망 분리

- 운영, 운항, 네트워크 관리 및 서버 영역을 용도별 VLAN으로 분리
- 802.1Q Trunking을 통한 장비 간 VLAN 트래픽 전달
- Router-on-a-Stick을 이용한 Inter-VLAN Routing 구성
- 비인가 VLAN 간 통신은 ACL로 차단하고 필요한 업무 서비스만 허용

### 2. HSRP 기반 게이트웨이 이중화

- 공항 사내망의 R1/R2 및 정부부처·유관기관망의 R3/R4에 가상 게이트웨이 구성
- Active 장비의 게이트웨이 인터페이스 장애 시 Standby 장비로 역할 전환
- 공항 사내망에서 장애 전후 가상 게이트웨이 Ping 및 HSRP 상태 변화를 통해 Failover 검증

### 3. OSPF 기반 동적 라우팅

- Area 0을 중심으로 각 네트워크 구역을 OSPF로 연계
- 동적 경로 학습을 통해 네트워크 경로 관리 및 확장성 확보
- ACL 적용 시 OSPF 패킷을 우선 허용하여 라우팅 인접 관계 유지

### 4. 서비스 단위 접근 제어

- 출발지·목적지·프로토콜·포트 기준 Extended ACL 구성
- 업무 사용자별 HTTP/FTP 접근 대상 제한
- 네트워크 관리 PC를 중심으로 라우터 SSH 접근 통제
- 관세·검역 PC 간 직접 통신을 차단하면서 승인된 서버 접근은 허용
- 관제탑망의 업무 특성을 반영한 서비스별 접근 정책 구성
- ACL Match Count를 통한 허용 및 차단 정책 검증

### 5. 중앙 관리 및 모니터링

- **Syslog:** 인터페이스 Down/Up 이벤트 중앙 수집
- **SNMP:** MIB Browser를 통한 네트워크 장비 정보 조회
- **NTP:** 네트워크 관리 서버를 기준으로 장비 시스템 시간 동기화
- **SSH:** Telnet 대신 암호화된 원격 관리 방식 적용

### 6. L2 보안 강화

- Port Security를 통한 비인가 단말 접속 제한
- BPDU Guard를 통한 비인가 스위치의 BPDU 수신 시 포트 차단
- Root Guard를 통한 의도하지 않은 STP Root Bridge 변경 방지
- DHCP Snooping을 통한 비인가 DHCP 서버 응답 차단
- 미사용 포트 Shutdown 및 Parking VLAN(VLAN 99) 격리

### 7. 네트워크 서비스 및 외부망 연계

- DHCP 기반 VLAN별 IP 주소 자동 할당
- DNS 기반 도메인 이름 해석 및 웹 서비스 접근
- HTTP/FTP 기반 업무 서버 접근
- SMTP/POP3 기반 구역 간 이메일 송수신
- 무선 공유기 기반 NAT/PAT 및 모바일 단말 연결
- HTTP Port Forwarding을 통한 외부 서비스망 웹 서버 접근

---

## 🧪 Validation Scenarios

최종 토폴로지에서 총 **11개의 검증 시나리오**를 작성하고, 기대 결과와 실제 결과를 비교하여 네트워크 기능 및 접근 제어 정책을 검증했습니다.

<details>
<summary><b>검증 시나리오 전체 보기 (11 Scenarios)</b></summary>

<br>

| No. | 검증 시나리오 | 주요 검증 내용 | 결과 |
| :---: | :--- | :--- | :---: |
| 01 | DHCP 자동 할당 검증 | 업무 PC 및 서버의 VLAN별 IP 자동 할당 | PASS |
| 02 | HSRP 게이트웨이 이중화 | Active 인터페이스 장애 후 Standby 장비의 역할 전환 및 가상 IP 응답 확인 | PASS |
| 03 | 업무 서버 HTTP/FTP 접근 | 허가된 업무 PC의 지정 서버 접속 성공 | PASS |
| 04 | 내부 VLAN 간 비인가 통신 차단 | 비인가 업무 서버 접근 실패 및 deny IP Match Count 증가 | PASS |
| 05 | 네트워크 관리 PC 전용 SSH | 관리 PC의 SSH 접속 성공 및 관제 PC의 접속 차단 | PASS |
| 06 | Syslog 로그 수집 | 라우터 인터페이스 Down/Up 이벤트 수신 | PASS |
| 07 | SNMP/NTP 관리 기능 | MIB Browser 장비 정보 조회, NTP 설정 및 시스템 시간 확인 | PASS |
| 08 | SMTP/POP3 메일 송수신 | 관세 PC에서 검역 PC로 이메일 발송 및 수신 | PASS |
| 09 | 정부부처·유관기관망 분리 | 관세·검역 PC 간 직접 Ping 차단 및 허가된 서버 접근 성공 | PASS |
| 10 | 관제탑망 접근 통제 및 외부 서비스망 연계 | 허가된 관제 서비스 접근, 비인가 접근 차단 및 외부 웹 서버 접속 | PASS |
| 11 | BPDU Guard 기반 비인가 스위치 연결 차단 | BPDU 수신 후 대상 포트의 err-disabled 상태 전환 | PASS |

</details>

### Validation Summary

- 정상 트래픽에 대한 서비스 접근 성공 확인
- 비인가 트래픽에 대한 접근 차단 확인
- HSRP 상태 전환 및 가상 게이트웨이 응답 확인
- 중앙 관리 서버의 로그 수집 및 장비 정보 조회 확인
- ACL Match Count를 통한 정책 동작 확인
- BPDU Guard에 의한 비인가 스위치 연결 포트 차단 확인

세부 검증 과정과 Cisco IOS CLI 출력, 서비스 접속 결과는 프로젝트 구축 보고서에 수록했습니다.

---

## 🔧 Troubleshooting

프로젝트 수행 과정에서 발생한 문제를 패킷 흐름, 라우팅 경로, 인터페이스 설정 및 서비스 정책 관점에서 분석하고 해결했습니다.

| 문제 | 원인 | 해결 및 개선 |
| :--- | :--- | :--- |
| ACL 적용 후 OSPF 인접 관계 단절 | ACL의 암묵적 거부로 OSPF 패킷 차단 | ACL 최상단에 `permit ospf any any` 배치 |
| Extended ACL 포트 필터링 오류 | 출발지·목적지 포트 문법 위치 오류 | Cisco IOS ACL 문법에 맞게 포트 위치 수정 |
| ACL 적용 후 정상 트래픽까지 차단 | 필요한 허용 규칙 누락 및 암묵적 거부 | 서비스별 Permit을 명시하고 최종 정책을 의도에 맞게 구성 |
| 초기 토폴로지 복잡도 증가 | 불필요한 AS·라우터·보안 장비 중복 | 검증 가능한 구역 중심으로 토폴로지 단순화 |
| 라우터의 DNS 기능 구성 문제 | 실습 환경에서 라우터의 DNS 기능 구성에 어려움 발생 | DNS/Mail 전용 서버를 별도로 구성 |
| 초기 원격 관리 방식의 보안성 개선 | Telnet 기반의 평문 원격 관리 방식 | SSH 기반 원격 접속으로 변경 |
| 초기 NAT/PAT 적용 후 통신 장애 | 부적절한 NAT/PAT 정책 적용 | 주소 변환 정책 및 네트워크 연결 구조 재검토 |
| OSPF Area 구성 문제 | 백본 영역과 비백본 영역 간 연결 구조의 설계 오류 | Area 0 중심의 OSPF 구조로 재구성 |
| 초기 관제탑망 IP 주소 중복 | 관제/DNS 서버2와 R7에 동일한 IP 주소 할당 | 이후 관제탑망 재설계 과정에서 IP 주소 중복 해소 |

### Troubleshooting Process

```mermaid
flowchart TD
    A["문제 현상 확인"]
    B["패킷 경로 및 인터페이스 방향 분석"]
    C["Routing Table / ACL / Service 설정 확인"]
    D["원인 가설 수립 및 설정 수정"]
    E["Ping · 서비스 접속 · Match Count로 재검증"]
    F{"기대 결과 충족 여부"}
    G["해결 결과 기록 및 문서화"]

    A --> B --> C --> D --> E --> F
    F -->|"충족"| G
    F -->|"미충족"| B
```

---

## 📈 What I Learned

이번 프로젝트를 통해 단순히 명령어를 입력하는 것보다, 패킷이 어떤 경로로 이동하고 각 장비의 설정이 서로 어떻게 영향을 주는지 이해하는 과정이 더 중요하다는 점을 배웠습니다.

특히 OSPF, HSRP, ACL, NAT/PAT 및 애플리케이션 계층 서비스가 동시에 적용된 환경에서 장애 원인을 한 계층씩 분리하여 확인하면서 다음 역량을 강화했습니다.

- 요구사항을 네트워크 구조와 보안 정책으로 변환하는 설계 능력
- 토폴로지 복잡도를 줄이면서 핵심 기능을 유지하는 구조 개선 능력
- 패킷 흐름과 ACL 방향을 기반으로 문제를 추적하는 트러블슈팅 능력
- 네트워크 구역별 특성에 적합한 접근 제어 정책을 구성하는 능력
- 기대 결과와 실제 결과를 비교하는 시나리오 기반 검증 능력
- 설정 내용과 설계 의도를 연결하여 설명하는 기술 문서 작성 능력

초기 설계에서 발생한 문제를 분석하고 단계적으로 토폴로지를 개선하면서 개별 네트워크 기술뿐만 아니라, 여러 기술이 하나의 인프라에서 상호작용하는 방식에 대한 이해도를 높일 수 있었습니다.

> **“트러블슈팅을 거치며 깊어진 네트워크 메커니즘의 이해”**

---

## 📂 Project Deliverables

본 저장소에는 프로젝트의 구현 과정 및 최종 결과물을 수록합니다.

| 결과물 | 설명 |
| :--- | :--- |
| **Project Report (.pdf)** | 프로젝트 기획, 단계별 토폴로지, 장비 구성, 기술 분석, 기능 검증 및 트러블슈팅 보고서 |
| **Packet Tracer File (.pkt)** | Cisco Packet Tracer 기반 네트워크 구성 및 실습 파일 |
| **Final Network Topology** | 최종 네트워크 전체 구성도 |
| **Demonstration Video** | 주요 네트워크 기능 및 검증 시나리오 시연 영상 |

---

## 🎬 Project Demonstration

[![Google Drive](https://img.shields.io/badge/Google%20Drive-프로젝트%20보고서%20및%20시연%20영상-4285F4?logo=googledrive&logoColor=white)](https://drive.google.com/drive/folders/1U2XArdSWpiOovLFuXFlbTL6Dgmje_J0g?usp=drive_link)

---

## 👤 Author

**남유진 (Nam Yujin)**

- NIPA-CISCO 네트워크 엔터프라이즈 자동화 과정
- GitHub: [eugineee123](https://github.com/eugineee123)
- Email: 2171030namyujin@gmail.com


---
