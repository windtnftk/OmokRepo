# Multiplayer Omok

Unity 클라이언트와 C#/.NET TCP 서버로 구현한 2인 온라인 오목 게임입니다.

네트워크 게임을 만들면서 서버와 클라이언트의 역할을 구분하고, 두 클라이언트가 동일한 게임 상태를 공유하도록 통신 구조를 설계하는 것을 목표로 진행한 개인 프로젝트입니다.

- [포트폴리오 및 시연 영상](https://windtnftk.github.io/#featured)
- [시연 영상 직접 보기 (MP4)](https://windtnftk.github.io/assets/videos/Multiplayer%20Omok%20videos.mp4)

## 사용 기술

| 구분 | 기술 |
| --- | --- |
| Client | Unity 6000.5.2f1, C# |
| Server | C#, .NET 10, TCP Socket |
| Communication | 사용자 정의 패킷, Big-endian 헤더, ConcurrentQueue |
| Development | Git, GitHub, Visual Studio / Unity |

## 주요 기능

- 실행 시 서버 IPv4 주소를 입력하여 접속 (TCP 9000)
- 2인 매칭, 흑·백 배정 및 턴 관리
- 19×19 보드에서 서버가 착수 좌표, 차례, 중복 착수를 검증
- 승인된 착수 결과를 두 클라이언트에 전달
- 가로·세로·대각선 4축의 연속된 돌을 검사하여 5개 이상이면 승리 처리
- 게임 종료, 매칭 복귀, 대기 시간 제한 및 연결 종료에 따른 룸 정리
- Ping/Pong을 이용한 연결 상태 확인

현재 서버는 최대 두 명의 동시 접속을 허용하는 학습용 구현입니다.

## 시스템 구조

```mermaid
flowchart LR
    A["Unity Client A"] -->|"TCP 요청"| S["C# / .NET Server"]
    B["Unity Client B"] -->|"TCP 요청"| S
    S --> R["Room: 보드 · 턴 · 승리 판정"]
    R --> S
    S -->|"승인된 착수 · 게임 종료"| A
    S -->|"승인된 착수 · 게임 종료"| B
```

클라이언트는 사용자 입력을 요청으로 전달하고, 서버는 권한 있는 게임 상태(Authoritative State)를 관리합니다. 클라이언트가 승리나 착수 결과를 임의로 확정하지 않고 서버의 승인 결과에 맞춰 화면을 갱신하도록 역할을 분리했습니다.

### 서버의 처리 흐름

1. `AcceptLoop`가 소켓 연결을 수락하고 클라이언트별 수신 스레드를 시작합니다.
2. `ClientWorker`는 최초 Hello 패킷을 확인하고 이후 수신 패킷을 동시성 큐에 적재합니다.
3. `LogicLoop`가 수신 이벤트를 순차 처리하며 매칭, 룸, 착수 및 연결 상태를 관리합니다.
4. `Room.TryPlace()`에서 좌표 범위, 차례, 빈 자리 여부를 검사하고 승리 조건을 판단합니다.
5. 승인된 좌표와 돌 색을 `S2C_PlaceStoneAck`로 룸의 양쪽 클라이언트에 전달합니다. 승리 시 게임 종료 패킷을 전송하고 룸을 정리합니다.

게임 상태의 변경을 로직 스레드 중심으로 처리해, 소켓 수신과 게임 판정의 책임을 구분했습니다. 연결 수락 및 세션 관리는 별도의 동시성 처리를 사용합니다.

### TCP 패킷 구조

TCP는 메시지 경계를 보존하지 않으므로, 패킷 타입과 데이터 길이를 8바이트 헤더로 정의했습니다.

```text
+----------------+----------------+-------------------+
| Type (4 bytes) | Length (4 B)   | Payload (Length B)|
+----------------+----------------+-------------------+
```

헤더에는 네트워크 바이트 순서(Big-endian)를 사용합니다. `ProtocolIO.ReceiveExact()`가 필요한 바이트 수만큼 반복하여 수신하고, `SendAll()`이 전체 데이터의 전송을 처리합니다. 최대 페이로드 크기는 1MiB입니다.

| Packet | 역할 |
| --- | --- |
| `C2S_Hello` / `S2C_Welcome` | 접속 핸드셰이크 |
| `C2S_MatchRequest` / `S2C_MatchFound` | 매칭 요청 및 결과 |
| `C2S_PlaceStoneRequest` / `S2C_PlaceStoneAck` | 착수 요청 및 승인 |
| `S2C_GameOver` | 게임 종료 결과 |
| `S2C_Ping` / `C2S_Pong` | 연결 상태 확인 |

## 개발 중 확인한 문제와 개선

### 클라이언트 수신과 Unity 화면 갱신의 분리

네트워크 수신 스레드에서 직접 Unity의 UI와 게임 오브젝트를 조작하지 않도록, 수신 패킷을 `ConcurrentQueue`에 저장하고 `NetworkManager.Update()`에서 처리하는 구조로 구성했습니다.

초기 시연에서는 비활성 창의 화면이 포커스를 되찾을 때까지 갱신되지 않는 현상이 있었습니다. 원격 저장소의 `ProjectSettings.asset`에 `runInBackground: 0`이 설정되어 있었으며, 화면 갱신이 `Update()` 호출에 의존한다는 점에서 Unity의 백그라운드 실행 설정을 원인 후보로 확인했습니다.

재현 및 수정 확인 방법은 `Player Settings → Resolution and Presentation → Run In Background`를 활성화하여 다시 빌드한 뒤, 한 창에서 착수할 때 포커스가 없는 다른 창도 동일한 결과를 표시하는지 비교하는 것입니다.

2026년 12월 6일 새로 촬영한 시연 영상에서는 두 클라이언트의 보드, 턴 표시, 승리 결과가 일치하고 매칭 화면으로 복귀하는 모습을 확인했습니다. 새 영상의 공개 및 원격 저장소의 설정 변경 커밋은 별도 확인이 필요합니다.

### AI 도구 활용

AI 도구를 코드 구조 확인, 화면 갱신 문제의 원인 분석, 문서 정리에 활용했습니다. 기능의 동작 여부는 코드의 처리 흐름과 실제 실행 결과를 비교하여 확인하고, 확인하지 않은 사항은 검증 항목으로 구분했습니다.

## 프로젝트 구조

```text
OmokRepo/
├── Omok_Game_client/         # Unity 클라이언트
│   └── Assets/
│       ├── Script/           # 게임 상태, UI, 화면 반영
│       ├── Network_Script/   # 네트워크 클라이언트
│       └── MainScene.unity
├── server/
│   ├── NetworkTest.csproj    # .NET 서버 프로젝트
│   ├── Server.cs            # 접속, 이벤트 루프, 매칭, 룸 관리
│   ├── Room.cs              # 게임 판정
│   ├── ClientSession.cs
│   ├── UserManager.cs
│   └── ServerSend.cs
├── shared/ClassLibrary456/   # 공유 패킷 정의, 직렬화, TCP 송수신
└── setup_links.ps1           # Windows에서 Unity 공유 소스 연결
```

## 실행 방법 (Windows)

### 1. 저장소 준비

```powershell
git clone https://github.com/windtnftk/OmokRepo.git
cd OmokRepo
```

Unity의 `Assets/Shared` 연결이 누락되었거나 깨져 있는 경우, Unity를 열기 전에 저장소 루트에서 아래 스크립트를 실행합니다. 기존 일반 폴더가 존재할 경우 스크립트가 백업 폴더로 이동하므로 실행 전 내용을 확인합니다.

```powershell
.\setup_links.ps1
```

### 2. 서버 실행

.NET 10 SDK가 필요합니다.

```powershell
dotnet run --project .\server\NetworkTest.csproj
```

### 3. Unity 클라이언트 실행

1. Unity Hub에서 `Omok_Game_client` 프로젝트를 엽니다.
2. `Assets/MainScene.unity`를 엽니다.
3. Windows 빌드를 생성하고 두 개의 클라이언트를 실행합니다. 필요하면 `Run In Background`를 활성화하고 창 모드로 빌드합니다.
4. 같은 PC에서 실행하면 `127.0.0.1`, 같은 내부 네트워크의 다른 PC라면 서버 PC의 사설 IPv4 주소를 입력합니다.
5. 양쪽에서 서버에 연결하고 매칭 버튼을 누른 뒤 게임을 진행합니다.

별도 PC에서 접속할 때는 서버 PC 방화벽에서 TCP 9000에 대한 내부 네트워크 접근이 허용되어 있어야 합니다. 이 프로젝트를 공개 인터넷에 운영하기 위한 보안 및 배포 구성은 포함하지 않습니다.

## 검증 및 향후 개선

시연 영상으로 접속, 2인 매칭, 착수 및 턴 표시, 승리 판정, 매칭 화면 복귀를 확인했습니다. 포커스가 없는 창의 갱신, 연결 종료, 잘못된 착수 및 매칭 시간 초과 등은 재현 조건을 정리하고 추가로 검증할 항목입니다.

향후에는 서버의 다중 룸 수용, 재접속 시 상태 재동기화, 패킷 및 게임 판정에 대한 자동화 테스트를 보완하고자 합니다. 현재 기능과 향후 계획을 구분해 기록합니다.
