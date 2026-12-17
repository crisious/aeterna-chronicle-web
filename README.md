# 에테르나 크로니클

**Aeterna Chronicle · PC 웹 브라우저용 실시간 반자동(ATB) 전투 RPG**

대망각이 세계를 덮친 지 212년 뒤, 마지막 기억술사 **에리언**이 네 개의 신성 기억 파편을 찾아 대륙을 횡단하며 세계의 운명을 결정하는 16-bit 다크 판타지 RPG입니다. 파이널 판타지 6 스타일의 ATB(Active Time Battle) 게이지 전투와 전술 일시정지, 선택에 따라 갈리는 멀티 엔딩을 브라우저에서 구현했습니다.

[세계관과 핵심 시스템](#세계관과-핵심-시스템) · [기술 스택](#기술-스택) · [로컬 실행](#로컬-실행) · [프로젝트 구조 및 검증](#프로젝트-구조-및-검증)

![에레보스 폐허의 돌계단 위에 선 기억술사 에리언과 공중에 떠 있는 푸른 에테르 결정](docs/images/aeterna-banner.jpg)

## 세계관과 핵심 시스템

1. **6종 클래스와 3단계 전직으로 파티를 편성합니다.** 기본 해금 클래스(에테르 기사 · 기억술사 · 그림자 직조사)와 후반·시즌 해금 클래스(기억 파괴자 · 시간 수호자 · 허공의 방랑자)가 각각 Lv.30 / 50 / 80 전직과 고유 스킬 트리(총 180종 스킬)를 갖습니다. 12개 장비 슬롯과 에테르 소켓으로 빌드를 조합합니다.
2. **실시간 ATB 게이지와 Active Pause로 전술 전투를 지휘합니다.** 속도 능력치에 따라 캐릭터별 행동 게이지가 차오르며, 실시간 스킬 8슬롯·소비 아이템 4슬롯 운용 중 언제든 `Space`(Active Pause)로 전장을 멈추고 동료에게 정밀 명령을 내릴 수 있습니다. 8종 상태이상과 에테르 결정 기반 **기억 공명** 궁극기가 전투의 변수를 만듭니다.
3. **10개 지역을 탐험하며 4+1 멀티 엔딩에 도달합니다.** 망각의 폐허 에레보스부터 실반헤임, 솔라리스 사막, 망각의 고원, 시간의 균열까지 8개 챕터를 지나며 모은 기억 파편 수·동료 생존 여부·배신도·성유물 수집에 따라 결말이 달라집니다.

| 구분 | 구성 요약 |
| --- | --- |
| **클래스 (6종)** | 에테르 기사(탱커/딜러) · 기억술사(원거리 마법) · 그림자 직조사(암살/서포터) · 기억 파괴자(디버퍼, Ch.6) · 시간 수호자(컨트롤러, 시즌3) · 허공의 방랑자(하이브리드, 시즌4) |
| **멀티 엔딩** | 기억의 수호자(파편 4개 + 전원 생존) · 마지막 증인의 선택(파편 3개 이상) · 망각의 선택(`betrayal_score ≥ 70`) · 신들의 귀환(`sacred_artifacts = 12`) |
| **콘텐츠 규모** | 4개 시즌 · 8개 챕터 · 10개 지역 · 던전 69종(3난이도) · 몬스터 197종 · Prisma DB 모델 110개 · REST 44종 + Socket 이벤트 8종 |

<details>
<summary>10개 탐험 지역 목록 보기</summary>

| 지역 | 테마 | 등장 챕터 |
| --- | --- | --- |
| 에레보스 | 망각의 폐허 | Ch.1 |
| 실반헤임 | 기억의 숲 | Ch.2 |
| 솔라리스 사막 | 불꽃의 땅 | Ch.3 |
| 아르겐티움 | 제국의 심장 | Ch.4 |
| 북방 영원빙원 | 얼어붙은 기억 | Ch.4 |
| 브리탈리아 | 자유항 | Ch.3~4 |
| 망각의 고원 | 최종 결전 | Ch.5 |
| 무한 안개해 | 봉인의 바다 | Ch.6 |
| 기억의 심연 | 심해 심연 | Ch.7 |
| 시간의 균열 | 왜곡된 시공간 | Ch.8 |

</details>

## 기술 스택

| 영역 | 사용 기술 |
| --- | --- |
| **클라이언트** | TypeScript · Phaser.js (`client/`) · Vite (`unity-client/`, `ue5_project/` 멀티 클라이언트 실험 포함) |
| **서버 · 실시간 통신** | Node.js 22+ · Fastify · Socket.IO · Protobuf 바이너리 프로토콜 (`server/`, `shared/`) |
| **데이터베이스** | PostgreSQL 16 · Prisma ORM (110개 모델) · Redis |
| **인프라 · 자동화** | npm Workspaces (`server` · `client` · `admin-dashboard`) · Docker Compose · Kubernetes 매니페스트(`k8s/`) · GitHub Actions |

## 로컬 실행

Node.js 22 이상, PostgreSQL 16, Redis가 준비된 환경에서 루트 워크스페이스를 설치한 뒤 서버와 클라이언트를 실행합니다.

```bash
cp .env.example .env          # DATABASE_URL, REDIS_URL 등 환경 변수 설정
npm ci                        # server / client / admin-dashboard 일괄 설치

# 1) 서버 초기화 및 기동 (http://localhost:3000)
cd server
npm run prisma:generate
npx prisma migrate deploy     # 개발용 빠른 스키마 반영 시: npx prisma db push
npm run seed
npm run build
cp ../shared/proto/game.proto dist/shared/proto/
node dist/server/src/server.js

# 2) 웹 클라이언트 기동 (새 터미널, http://localhost:5173)
cd client
npm run dev
```

> **Windows 환경 참고**: 저장소의 Git 심볼릭 링크를 Vite가 읽을 수 있도록 최초 1회 `scripts\setup-windows-symlinks.cmd`를 실행해 NTFS 정션으로 변환하세요(관리자 권한 불필요). 변환 후 `npx vitest run tests/integration/asset-integrity.test.ts`로 에셋 경로 정합성을 확인할 수 있습니다.

## 프로젝트 구조 및 검증

- [`client/`](client/) · [`server/`](server/) · [`shared/`](shared/) · [`admin-dashboard/`](admin-dashboard/): Phaser 웹 클라이언트, Fastify/Prisma 게임 서버, 공용 타입·Protobuf 스키마, 운영 대시보드
- [`00_인덱스/`](00_인덱스/) · [`01_코어기획/`](01_코어기획/) · [`02_UI_UX/`](02_UI_UX/) · [`03_데이터테이블/`](03_데이터테이블/) · [`시나리오/`](시나리오/): 세계관·전투·밸런스·시나리오 기획 문서
- [`docs/release/atb-battle-system-guide.md`](docs/release/atb-battle-system-guide.md) · [`docs/API_FINAL.md`](docs/API_FINAL.md): ATB 전투 시스템 통합 명세 및 서버 API 문서

<details>
<summary>개발·QA 빠른 검증 명령 및 세부 가이드</summary>

콘텐츠(시나리오·스킬·맵) 변경 후 핵심 3대 시나리오(전투 1턴 · 세이브 라운드트립 · 씬 전환)와 타입·단위 테스트를 아래 명령으로 검증합니다.

```bash
npm run typecheck    # server / client / admin-dashboard 전체 타입 검사
npm run test:unit    # Vitest 단위 테스트
npm run dev:verify   # battle / save / map 핵심 시나리오 60초 검증 게이트
npm run dev:measure  # 개발 서버 부팅 시간 측정
```

- 빌드·검증 루프: [`docs/release/verify-core-scenarios-user-guide.md`](docs/release/verify-core-scenarios-user-guide.md) · [`docs/release/devloop-user-guide.md`](docs/release/devloop-user-guide.md)
- 사운드·세이브·튜토리얼·성능 가이드: [`docs/release/sound-system-user-guide.md`](docs/release/sound-system-user-guide.md) · [`docs/performance/`](docs/performance/) · [`docs/qa-reports/`](docs/qa-reports/)
- 프레스킷 및 브랜드 가이드: [`docs/press-kit/`](docs/press-kit/)

</details>
