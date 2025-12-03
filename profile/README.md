# 🏙️ Finance-City Organization

> **Next-Gen Web Graphics meets Real-time Financial Data.**
>
> WebGPU와 C++20 기반의 고성능 자체 엔진과 AWS Cloud Native 기반의 대규모 실시간 금융 데이터 파이프라인이 결합된 메타버스 프로젝트입니다.

<!-- Client Badges -->
[![Client Tech](https://img.shields.io/badge/Client-C++20-00599C?style=flat-square&logo=c%2B%2B)]()
[![Graphics](https://img.shields.io/badge/Graphics-WebGPU-412991?style=flat-square&logo=googlechrome)]()
[![Platform](https://img.shields.io/badge/Platform-WebAssembly-654FF0?style=flat-square&logo=webassembly)]()
<!-- Backend Badges based on Diagram -->
[![Infrastructure](https://img.shields.io/badge/Infra-AWS_ECS-FF9900?style=flat-square&logo=amazonaws)]()
[![Database](https://img.shields.io/badge/DB-Redis_&_PostgreSQL-D82C20?style=flat-square&logo=redis)]()
[![Protocol](https://img.shields.io/badge/Network-WebSocket-010101?style=flat-square&logo=socketdotio)]()

---

## 📖 Introduction

**Finance-City**는 웹 그래픽스의 패러다임이 WebGL에서 **WebGPU**로 전환되는 시점에 맞춰, 데스크톱 네이티브 수준의 시각적 경험을 웹 브라우저에서 제공하는 것을 목표로 합니다.

**한국투자증권(KIS) API**를 통해 수집된 실시간 주식 틱 데이터를 3D 오픈월드 환경에 투영하여, 사용자는 주가의 등락을 시각적인 높낮이와 이펙트로 경험할 수 있습니다. 수천 개의 동적 객체가 실시간으로 상호작용하는 이 메타버스는 **고성능 클라이언트 렌더링 엔진**과 **이벤트 기반의 분산 백엔드 시스템**의 결합으로 완성됩니다.

---

## 🏗️ System Architecture

이 프로젝트는 **Client(Engine)** 와 **Server(Backend)** 가 AWS 클라우드 환경에서 유기적으로 결합된 **Cloud-Native Architecture**를 따릅니다.

### 🔹 Client: High-Performance WebGPU Engine
상용 엔진을 사용하지 않고, **C++ RHI(Render Hardware Interface)** 기반의 자체 엔진을 설계하여 구현되었습니다.

*   **Hybrid Engine (Native/WASM):** C++ 20 단일 코드베이스로 Windows 네이티브 앱과 WebAssembly(Emscripten) 웹 앱 동시 빌드 지원.
*   **Hosting Strategy:** AWS S3(Static Hosting)와 CloudFront(CDN)를 통해 전 세계 어디서든 빠른 로딩 속도와 캐싱 제공.
*   **GPU-Driven Rendering:** CPU 병목을 최소화하기 위해 Compute Shader가 드로우 명령을 직접 생성.
*   **Memory Optimization:** Ring Buffer 구조의 데이터 스트리밍으로 GC 오버헤드 제거.

### 🔹 Backend: Event-Driven Microservices
실시간 금융 데이터 처리와 확장성을 고려하여 **AWS ECS(Elastic Container Service)** 기반의 마이크로서비스로 설계되었습니다.

*   **Data Ingestion Layer (Worker):**
    *   한국투자증권(KIS) API와 WebSocket으로 연결하여 실시간 호가 및 체결 데이터를 수집.
    *   Raw Data를 **Redis Cluster**로 발행(Publish)하여 데이터 처리 지연 최소화.
*   **Streaming Service (Socket Server):**
    *   **Node.js** 기반의 고성능 소켓 서버.
    *   Redis Pub/Sub을 통해 데이터를 구독하고, **Data Throttling Logic**을 적용하여 클라이언트 렌더링 주기에 맞춰 최적화된 패킷 전송.
*   **Core API Service:**
    *   사용자 인증(JWT Auth), 포트폴리오 관리, 맵 메타 데이터를 처리하는 REST API.
    *   **RDBMS** 를 통해 데이터 무결성 보장.
*   **Infrastructure & CI/CD:**
    *   **GitHub Actions**를 통해 이미지를 빌드하고 **AWS ECR**에 푸시.

---

## 🔄 Protocol & Data Flow

클라이언트와 서버 간의 고성능 데이터 통신을 위해 최적화된 프로토콜을 사용합니다.

1.  **Collection:** KIS API ➔ Data Collector ➔ Redis Pub/Sub
2.  **Processing:** Redis ➔ Streaming Service (Throttling & Conflation)
3.  **Delivery:** WebSocket (Secure) ➔ AWS ALB ➔ Client (WebGPU)
4.  **Rendering:** FlatBuffers Decoding ➔ GPU Storage Buffer Update
---

## 🛠️ Technology Stack

### Client Side
<div align="left">
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white"/>
  <img src="https://img.shields.io/badge/WebGPU-DAWN-412991?style=for-the-badge&logo=googlechrome&logoColor=white"/>
  <img src="https://img.shields.io/badge/Emscripten-WASM-654FF0?style=for-the-badge&logo=webassembly&logoColor=white"/>
  <img src="https://img.shields.io/badge/FlatBuffers-HV-FFA500?style=for-the-badge&logo=google&logoColor=white"/>
</div>

### Backend & Infrastructure
<div align="left">
  <!-- Languages -->
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <br/>
  <!-- Cloud & DevOps -->
  <img src="https://img.shields.io/badge/AWS-ECS_Fargate-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Github_Actions-CI/CD-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/>
  <br/>
  <!-- Databases -->
  <img src="https://img.shields.io/badge/Redis-Cluster-DC382D?style=for-the-badge&logo=redis&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL-User_DB-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/>
</div>

---

## 📬 Contact

**Client Team**
- 민대원 (dwm9510@naver.com)

**Backend Team**
- 박세현 (hyuniverse12@gmail.com)
