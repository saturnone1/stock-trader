# StockTrader

**한국어** · [English](README.md)

> 전략 연구·백테스트·자동매매 앱: .NET 10 JSON API와 백그라운드 워커, Svelte 데스크톱/웹 UI로 구성됩니다.

![.NET](https://img.shields.io/badge/.NET-10-512BD4)
![Svelte](https://img.shields.io/badge/UI-Svelte%205-FF3E00)
![Tauri](https://img.shields.io/badge/desktop-Tauri%202-24C8DB)
![Storage](https://img.shields.io/badge/storage-SQLite-003B57)
![Deploy](https://img.shields.io/badge/deploy-Docker%20%7C%20k3s-2496ED)

## 핵심 기능

- **단일 전략 의미론** — 미리보기·백테스트·실거래가 같은 `StrategyDocument`를 컴파일해(`Application/Strategies`) 결과를 비교할 수 있습니다.
- **보수적 시뮬레이션** — 완성된 봉 전략은 미래 봉을 읽지 못하고, 봉 내부 순서를 알 수 없으면 보수적 체결을 택하며, 비용은 체결 시점에 자산에 반영됩니다(`AGENTS.md`).
- **패턴·지표 카탈로그** — 돌파, 갭상승 눌림, 누적 RSI2, 지수 레짐 필터 등 내장 감지기와 사용자 정의 전략 감지기.
- **다중 어댑터** — Alpaca, 키움, 한국투자, LS증권 브로커 서비스와 Alpaca·Yahoo 등 시세 어댑터.
- **ML 보조** — ML.NET 기반 서비스(`Services/ML`, `regime_labels.json`)로 시장 레짐 분석.
- **API 중심 UI** — `desktop-app/`의 Svelte 앱이 유일한 UI이며 공용 카탈로그는 API 메타데이터에서 가져옵니다.

## 구조

```mermaid
flowchart LR
  UI[desktop-app<br/>Svelte + Tauri] -->|JSON API| API[Api / BackgroundServices]
  API --> APP[Application<br/>미리보기 · 백테스트 · 최적화 · 스캔 · 주문]
  APP --> ENG[Domain + Engine<br/>지표 · 규칙 · 체결 · 지표계산]
  INF[Infrastructure<br/>SQLite · 브로커 · 시세 · 알림] --> ENG
  APP --> INF
```

의존성은 안쪽으로만 향합니다(`Api/BackgroundServices → Application → Engine/Domain ← Infrastructure`). 자세한 결정 사항은 [`docs/architecture/`](docs/architecture/README.md)를 참고하십시오.

## 빠른 시작

```bash
# 백엔드 + 테스트
dotnet build StockTrader.csproj
dotnet test tests/StockTrader.Tests/StockTrader.Tests.csproj

# UI
cd desktop-app && npm ci && npm test && npm run build

# 로컬 컨테이너
docker compose up --build
```

상태 확인은 `/api/health`입니다. 브로커 자격 증명은 .NET user secrets, 환경 변수, Kubernetes Secret으로만 주입하고 절대 커밋하지 마십시오([`SECURITY.md`](SECURITY.md)).

k3s 운영 배포: 데이터 디렉터리와 호스트 이름을 환경 변수로 넘겨 `scripts/deploy-k3s.sh [release-tag]`를 실행합니다. [`DEPLOYMENT_GUIDE.md`](DEPLOYMENT_GUIDE.md)와 `k8s/secret.example.yaml`을 참고하십시오. 데스크톱 안내: [`DESKTOP_APP_README.md`](DESKTOP_APP_README.md).

## 요구 환경

- .NET SDK 10(`net10.0`), `desktop-app/`용 Node.js와 npm
- Docker(선택) / k3s(운영)
- 실시간 시세·거래에만 브로커 또는 시세 제공자 계정이 필요합니다.

## 디렉터리

| 경로 | 설명 |
|---|---|
| `Api/`, `BackgroundServices/` | HTTP 계약과 워커(어댑터) |
| `Application/`, `Domain/` | 유스케이스, 전략 컴파일러, 카탈로그 |
| `Services/` | 브로커, 시세, 패턴, 백테스트, ML, 알림 |
| `Data/` | EF Core 저장소와 마이그레이션 |
| `desktop-app/` | Svelte UI(Tauri) |
| `k8s/`, `scripts/` | Kubernetes 매니페스트, 배포 스크립트 |
| `docs/` | 아키텍처, ADR, 릴리스 노트 |

## 면책

이 소프트웨어는 실제 주문을 낼 수 있습니다. 백테스트 결과는 미래 성과를 보장하지 않으며 사용에 따른 책임은 사용자에게 있습니다.

## 라이선스

저장소에 라이선스 파일이 없어 기본적으로 모든 권리가 소유자에게 있습니다. 서드파티 의존성은 각자의 라이선스를 따릅니다.
