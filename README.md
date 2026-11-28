# 🐾 Nyang Moji (냥모지)

> **회원가입 없이 브라우저에서 바로 만드는 고양이 짤방 · 움직이는 GIF · 200×200 스티커 제작 웹 서비스**

[![Live Service](https://img.shields.io/badge/Live-nyangmoji.com-ff7a45?style=for-the-badge&logo=googlechrome&logoColor=white)](https://nyangmoji.com)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PyTorch](https://img.shields.io/badge/PyTorch-MobileNetV3-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

- **배포 주소**: [https://nyangmoji.com](https://nyangmoji.com) ([한국어](https://nyangmoji.com/ko) / [English](https://nyangmoji.com/en))
- **개발 형태**: 1인 풀스택 프로젝트 (기획 · UI/UX · 백엔드 · ML 추론 · 이미지/GIF 파이프라인 · 보안 · SEO · Docker 운영)
- **비고**: 본 레포지토리는 서비스 아키텍처와 주요 기술적 문제 해결 과정을 정리한 **포트폴리오 전용 공개 저장소**입니다.

---

## 1. 프로젝트 소개

**Nyang Moji**는 고양이 사진, 움직이는 GIF, 고양이 밈, 애니 그림체 일러스트를 탐색하거나 직접 찍은 반려묘 사진을 업로드해 **자막 · 색상 · 필터 · 200×200 스티커 규격**으로 즉시 편집·공유할 수 있는 웹 서비스입니다.

단순한 이미지 오버레이 도구를 넘어 **실제 공개 서비스 운영**을 목표로, 다음 영역까지 직접 설계하고 구현했습니다.

- **로컬 경량 AI 이미지 판별**: 별도 외부 추론 비용 없이 서버 내 PyTorch `MobileNetV3-Small`로 업로드 이미지의 집고양이 여부를 판별
- **고속 움직이는 GIF 자막/필터 엔진**: Pillow 기반 프레임 합성, 캐싱, 200×200 정사각형 크롭 및 **2MB 이하 자동 최적화**
- **운영 보안 및 비용 통제**: Rate Limiting, Decompression Bomb 방어, SSRF 차단 프록시, AI 할당량 영속 관리 및 자동 잠금
- **다국어(KO/EN) SEO & 모바일 최적화**: 서버사이드 메타/JSON-LD 주입, `hreflang` 라우팅, 반응형 모바일 UX

---

## 2. 주요 기능

| 카테고리 | 세부 기능 |
|---|---|
| **4가지 탐색 모드** | `사진` / `GIF` / `밈` / `애니` 4개 탭별 독립 이미지 상태 관리 및 중복 방지 랜덤 추출 |
| **내 고양이 사진 업로드** | 최대 5MB(JPG/PNG/WEBP) 업로드 → 로컬 AI 모델로 집고양이 여부 검증 후 브라우저 캔버스에서 즉시 편집 (원본 서버 미저장) |
| **실시간 캔버스 편집** | 상·하단 자동 줄바꿈 자막, 안쪽/외곽선 자유 색상 피커, 6종 실시간 필터 (`없음`, `흑백`, `색반전`, `블러`, `레트로`, `흑백 레트로`) |
| **스티커 (200×200) 규격** | 1:1 중앙 정사각형 크롭 실시간 미리보기, 200×200px PNG 및 **2MB 이하 자동 압축 GIF** 다운로드 |
| **디스코드 GIF 링크 공유** | 자막·필터가 합성된 움직이는 GIF를 해시 기반 단축 경로(`/g/gif_<hash>.gif`)로 생성해 원클릭 링크 복사 |
| **AI 배경 변경** | Gemini Image 기반 배경만 교체하는 리믹스 기능 (일일 IP/전역 쿼터 제어, 과금 오류 시 당일 자동 잠금, 점검 모드 토글 지원) |
| **다국어 & 반응형 UI** | 한국어(`/ko`) · 영어(`/en`) 지원, 모바일 캔버스 우선 레이아웃, 발바닥 스텝 로딩 애니메이션 |

---

## 3. 시스템 아키텍처

```mermaid
flowchart LR
    User["Browser (PC / Mobile)<br/>HTML5 Canvas 2D + Live GIF Overlay"] -->|HTTPS| Edge["Cloudflare / Reverse Proxy"]
    Edge -->|127.0.0.1:8085| App["FastAPI + Uvicorn<br/>(Docker Non-Root Container)"]

    subgraph Backend["Application Core (Python 3.11)"]
        SEO["SSR Meta / hreflang / Sitemap"]
        Verify["MobileNetV3-Small (CPU)<br/>Cat Classifier"]
        GifEng["Pillow GIF Engine<br/>Semaphore + LRU Cache"]
        Proxy["Allowlisted Media Proxy<br/>SSRF Guard + Normalize"]
        AI["Gemini Image Client<br/>Atomic Daily Quota"]
    end

    App --> SEO
    App --> Verify
    App --> GifEng
    App --> Proxy
    App --> AI

    GifEng --> Storage["Bounded Local Storage<br/>Shared GIFs (<=100 / 150MB)<br/>AI Usage JSON"]
    Proxy --> External["External Public Media Pools"]
    AI --> Gemini["Google Gemini API"]
```

---

## 4. 기술 스택

| 영역 | 기술 |
|---|---|
| **Backend** | Python 3.11, FastAPI, Uvicorn, httpx (Async HTTP), Pillow (PIL) |
| **AI / ML** | PyTorch (`MobileNetV3-Small`, CPU Inference), Google GenAI SDK (`gemini-2.5-flash-image`) |
| **Frontend** | Vanilla HTML5 / CSS3 / JavaScript, HTML5 Canvas 2D API, Web Clipboard API |
| **Infrastructure** | Docker, Docker Compose, Cloudflare Proxy |
| **SEO & Ops** | `hreflang`, Open Graph, Twitter Card, Schema.org `WebSite` JSON-LD, `sitemap.xml`, `robots.txt` |

---

## 5. 핵심 엔지니어링 & 트러블슈팅

### 5-1. 움직이는 GIF 자막 합성 성능 최적화 & 2MB 자동 압축
- **문제**
  - 외부에서 가져온 대용량 GIF(최대 15MB, 수십~수백 프레임)에 매 프레임 자막·필터를 합성해 재인코딩하면 이벤트 루프 지연과 응답 시간 증가가 발생했습니다.
  - 메신저·커뮤니티 스티커 규격(`200×200px`, `2MB 이하`)을 맞추려면 프레임 수가 많은 GIF에서 용량 초과 문제가 발생했습니다.
- **해결**
  - **동시성·비동기 제어**: `asyncio.to_thread`로 Pillow 연산을 워커 스레드에 위임하고 `asyncio.Semaphore(2)`로 CPU 과부하를 방지했습니다.
  - **다중 캐시 & 프리워밍**: 랜덤 GIF 발급 시 백그라운드 태스크로 원본을 선행 캐싱하고, 동일 URL 중복 요청은 `asyncio.shield`로 단일 네트워크 요청으로 합쳤습니다. 소스/렌더 결과는 LRU(`OrderedDict`) 캐시로 관리했습니다.
  - **렌더링 고속화**: 자막 RGBA 오버레이를 프레임마다 다시 그리지 않고 **1회 사전 생성**해 합성하며, 첫 프레임 기반 `FASTOCTREE` 256색 팔레트를 공유했습니다. 자막·필터·크롭이 없는 경우 원본 바이트를 그대로 반환하는 Zero-Copy 경로를 두었습니다.
  - **단계별 2MB 이하 보장**: `200×200` 스티커 모드에서는 중앙 정사각형 크롭(`ImageOps.fit`) 후 2MB를 초과하면 `(256색) → (128색 optimize) → (2프레임 간격 + duration 합산 보정) → (64색) → (32색)` 순으로 자동 압축해 항상 2MB 이하를 보장합니다. *(실측 예: 74프레임 자막 GIF → `200×200px`, `1.57MB`)*

### 5-2. Canvas CORS 오류 해결 및 SSRF 방지 미디어 프록시
- **문제**
  - 일부 외부 일러스트 서버는 `Access-Control-Allow-Origin` 헤더를 제공하지 않아, 브라우저 HTML5 Canvas에서 이미지 저장(`toDataURL`)이나 클립보드 복사(`toBlob`) 시 Tainted Canvas 보안 오류가 발생했습니다.
  - 그렇다고 클라이언트가 넘긴 임의 URL을 프록시하면 SSRF(Server-Side Request Forgery) 보안 취약점이 생깁니다.
- **해결**
  - 서버가 백그라운드에서 안전 등급 및 차단 태그 필터링이 끝난 미디어 풀을 병렬 수집해 내부 `post_id → allowlisted URL` 맵으로만 관리하도록 설계했습니다.
  - 클라이언트는 숫자 ID(`/api/anime-image/{post_id}`)만 요청하고, 서버가 허용된 도메인 정규식 검증 후 이미지를 받아 `512~640px` JPEG로 정규화·LRU 캐싱해 **동일 출처(Same-Origin)**로 제공합니다.
  - 이를 통해 **CORS 문제 해결, SSRF 원천 차단, 원본 PNG(수 MB) → ~60KB 경량화**를 동시에 달성했습니다.

### 5-3. 로컬 ML 기반 고양이 판별 및 운영 보안/비용 방어
- **문제**
  - 로그인 없는 공개 서비스 특성상 비고양이 스팸 업로드, 악성 대용량 이미지, API 무차별 호출, AI 이미지 생성 과금 폭탄 위험을 사전에 차단해야 했습니다.
- **해결**
  - **서버 미저장 고양이 판별**: `MobileNetV3-Small`로 업로드 이미지를 메모리에서 즉시 추론해 집고양이 클래스(ImageNet `281~285`)만 통과시키고 대형 맹수(`286~293`) 및 일반 이미지는 422로 거절한 뒤 즉시 폐기합니다.
  - **리소스 및 스토리지 상한**: `Image.MAX_IMAGE_PIXELS = 20_000_000` 설정, 스트리밍 방식의 엄격한 바이트 상한(5MB/12MB/15MB), 공유 GIF 저장소 개수·용량 상한(최대 100개 / 150MB, 오래된 파일 자동 삭제)을 적용했습니다.
  - **인프라·HTTP 보안**: Docker 비루트(`appuser`) 실행, 호스트 `127.0.0.1:8085` 로컬 바인딩, 엔드포인트별 슬라이딩 윈도우 IP Rate Limit, 보안 응답 헤더(`X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`)를 적용했습니다.
  - **AI 비용 안전장치**: `threading.Lock` 기반 원자적 일일 할당량(IP/전역) 예약·실패 시 자동 환불, JSON 영속화, 쿼터/과금 오류(`402`/`429`) 감지 시 당일 전체 자동 잠금, 환경 변수 기반 점검 모드(`AI_MAINTENANCE`)를 구현했습니다.

### 5-4. 다국어(KO/EN) SEO 구조 및 모바일 UX 고도화
- **문제**
  - 단일 페이지 클라이언트 렌더링 구조에서는 검색엔진 크롤러가 한국어·영어 검색 스니펫을 분리 색인하기 어렵고, 초기 이미지 로딩 중 빈 `<canvas>`가 큰 여백으로 노출되는 UX 문제가 있었습니다.
- **해결**
  - **서버사이드 다국어 SEO**: `/`, `/ko`, `/en` 라우트별로 `<html lang>`, `<title>`, `<meta description>`, `canonical`, 양방향 `hreflang`(`ko`/`en`/`x-default`), Open Graph, Twitter Card, `WebSite` JSON-LD를 서버에서 직접 주입했습니다.
  - **표준 크롤링 대응**: 기준 도메인(`https://nyangmoji.com`) 고정, `/sitemap.xml` 및 `/robots.txt` 제공, KO/EN 전환 버튼을 표준 `<a href="/ko">`/`<a href="/en">` 링크로 구성하되 브라우저에서는 `history.replaceState`로 무새로고침 전환을 유지했습니다.
  - **모바일 UX 개선**: 초기 빈 캔버스 대신 발바닥 걷기 로딩 애니메이션으로 대체하고, 모바일에서 캔버스 우선 배치, 3×2 필터 그리드, iOS 자동 확대 방지(`16px` 입력 폰트), 한 줄 맞춤 카드 및 아코디언 FAQ를 적용했습니다.

---

## 6. 주요 API 엔드포인트 요약

| Method | Endpoint | 설명 |
|---|---|---|
| `GET` | `/`, `/ko`, `/en` | 언어별 SEO 메타가 주입된 메인 앱 렌더링 |
| `GET` | `/about`, `/privacy`, `/terms` | 서비스 소개 · 개인정보처리방침 · 이용약관 (KO/EN) |
| `GET` | `/robots.txt`, `/sitemap.xml` | 검색엔진 크롤링 규칙 및 다국어 사이트맵 |
| `GET` | `/api/status` | 누적 카운트, AI 활성/점검/잔여 횟수, 감지 언어 반환 |
| `GET` | `/api/random-cat` | 랜덤 고양이 사진 URL 반환 |
| `GET` | `/api/random-gif` | 랜덤 고양이 GIF URL 반환 + 백그라운드 소스 프리워밍 |
| `GET` | `/api/random-meme` | 고양이 밈 전용 풀에서 중복 제외 랜덤 반환 |
| `GET` | `/api/random-anime` | 안전 필터링된 애니 그림체 고양이 ID 경로 반환 |
| `GET` | `/api/anime-image/{post_id}` | Allowlist 검증 + JPEG 정규화 + LRU 캐시 이미지 응답 |
| `POST` | `/api/verify-cat` | `MobileNetV3-Small` 기반 집고양이 이미지 판별 |
| `POST` | `/api/render-gif` | 자막·필터·`200×200` 스티커(≤2MB) GIF 렌더링 다운로드 |
| `POST` | `/api/share-gif` | 합성 GIF 저장 후 공유 경로(`/g/gif_<hash>.gif`) 반환 |
| `POST` | `/api/ai-edit` | Gemini Image 기반 고양이 배경 변경 (할당량·점검 모드 제어) |

---

## 7. 개발 히스토리 요약

1. **Phase 1 — MVP & 로컬 AI 판별**: Canvas 2D 자막/필터 6종, `MobileNetV3-Small` 고양이 판별, Docker 컨테이너 배포
2. **Phase 2 — 보안 강화 & AI 배경 리믹스**: 로컬 바인딩, Rate Limit, 보안 헤더, Gemini 배경 변경 및 원자적 일일 할당량/자동 잠금 구현
3. **Phase 3 — GIF 엔진 & 다중 모드 확장**: Pillow GIF 자막·필터 고속 파이프라인, 디스코드 링크 공유, `밈` · `애니` 탭 및 `200×200` 스티커(≤2MB) 모드 추가
4. **Phase 4 — SEO & 모바일 완성도 개선**: `/ko`·`/en` `hreflang` 다국어 SEO, 사이트맵, 검색엔진 등록 및 정책 페이지 구축, 모바일 레이아웃·로딩 UX 다듬기

---

## 8. Contact

- **Service**: [https://nyangmoji.com](https://nyangmoji.com)
- **Email**: wglol242@gmail.com
