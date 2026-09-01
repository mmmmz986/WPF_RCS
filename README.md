# RCS · Remote Car Control System

.NET 8 WPF로 구현한 차량 원격 제어 프로토타입입니다. RCS 데스크톱 클라이언트가 C# TCP 서버를 통해 차량 상태와 제어 요청을 교환하고, 서버는 DOBOT Python 클라이언트에 주행·주차·배터리 명령을 라우팅합니다.

## 주요 기능

- 회원가입과 SHA-256 기반 로그인
- 시동, 도어, 트렁크 원격 제어
- 에어컨, 온도, 열선, 라이트 제어 UI
- 주차·출차 제어와 상태 표시
- 배터리 조회, 충전 화면과 충전 중지 요청
- 접속 클라이언트를 `RCS`, `DOBOT` 타입으로 식별해 메시지 라우팅
- 서버 GUI의 시작·종료, 접속 및 송수신 로그
- DobotEDU 로봇 주행 시퀀스와 모듈 미설치 시 배터리 값 시뮬레이션

## 시스템 구조

```text
WPF RCS Client ─────┐
                    ├── TCP :7000 ── WPF Server ── MySQL(rcs)
DOBOT Python Client ┘                     │
                                         └── 타입별 메시지 라우팅
```

서버는 클라이언트의 최초 `CLIENT_IDENTIFY_REQ`로 장치 유형을 구분합니다. 로그인에 성공한 데스크톱 앱은 `RCS`로 식별되고 Python 클라이언트는 `DOBOT`으로 자신을 등록합니다.

## 프로젝트 구조

```text
WPF_RCS/
├─ Client/                         # RCS WPF 앱
│  ├─ Views/                       # 로그인·가입·상태·제어·충전 페이지
│  ├─ Network/NetworkClient.cs     # TCP 송수신
│  ├─ Protocol/                    # 메시지 모델과 JSON 프레이밍
│  └─ DotBotCarClient.csproj
├─ Server/WPFSEVER/SERVER/         # WPF 관리 서버
│  ├─ Network/                     # TcpServer와 ClientHandler
│  ├─ Protocol/ControlMessage.cs   # 서버 메시지 모델·직렬화
│  ├─ DatabaseManager.cs           # 회원가입·로그인 쿼리
│  └─ SERVER.csproj
└─ DOBOT/dobot_client.py           # DobotEDU 연동 Python 클라이언트
```

## 프로토콜

패킷은 4바이트 little-endian 바디 길이와 UTF-8 JSON으로 구성됩니다. 최대 JSON 바디 크기는 100KiB입니다.

```text
[BodyLength:int32][UTF-8 JSON Body]
```

JSON의 `msg`는 문자열 enum이며 속성은 camelCase/snake_case 호환 형태로 사용됩니다.

| 범주 | 메시지 |
|---|---|
| 식별·계정 | `CLIENT_IDENTIFY`, `ENROLL`, `LOGIN` 요청/응답 |
| 기본 제어 | `START`, `DOOR`, `TRUNK` 요청/응답 |
| 실내 제어 | `AIR`, `CLI`, `HEAT`, `LIGHT` 요청/응답 |
| 이동·상태 | `CONTROL`, `STATUS`, `STOP_CHARGING` 요청/응답 |

시동·주차·출차·배터리 요청은 서버가 DOBOT으로 전달하고 응답을 RCS로 다시 라우팅합니다. 도어·트렁크·에어컨·열선·라이트는 현재 서버가 요청값을 응답 상태로 되돌려주는 시뮬레이션 방식입니다.

## 요구 사항

### C# 클라이언트·서버

- Windows 10/11
- .NET 8 SDK
- WPF 실행 환경
- 서버: MySQL/MariaDB와 `MySql.Data` 9.5.0
- 클라이언트: `Newtonsoft.Json` 13.0.4

### DOBOT 클라이언트

- Python 3
- 실제 장치 제어 시 DobotEDU 런타임과 초기화된 전역 `go` 객체

Python 코드는 나머지 기능에 표준 라이브러리만 사용합니다. DobotEDU를 가져오지 못하면 로봇 이동은 실행하지 않고 배터리 조회에는 70~100% 범위의 임의 값을 사용합니다.

## 데이터베이스 준비

서버는 기본적으로 다음 연결 문자열을 사용합니다.

```text
Server=localhost;Port=3306;Database=rcs;User=root;Password=1234;
```

`Server/WPFSEVER/SERVER/MainWindow.xaml.cs`에서 실제 환경에 맞게 변경하세요. 코드가 사용하는 최소 테이블 예시는 다음과 같습니다.

```sql
CREATE DATABASE rcs CHARACTER SET utf8mb4;
USE rcs;

CREATE TABLE users (
  id VARCHAR(100) PRIMARY KEY,
  password CHAR(64) NOT NULL,
  userName VARCHAR(100),
  carModel VARCHAR(100)
);

CREATE TABLE car_status (
  id VARCHAR(100) PRIMARY KEY,
  status VARCHAR(30) NOT NULL,
  start VARCHAR(10) NOT NULL,
  control VARCHAR(30) NOT NULL,
  CONSTRAINT fk_car_status_user FOREIGN KEY (id) REFERENCES users(id)
);
```

회원가입 시 `users`와 초기 `car_status` 행을 함께 생성합니다. 클라이언트는 비밀번호를 SHA-256으로 해시한 뒤 전송하며 서버는 해당 값을 비교합니다. 운영 환경에서는 DB 계정과 연결 문자열을 소스 밖으로 분리하고 TLS도 적용하세요.

## 네트워크 설정

- 서버: 모든 인터페이스의 TCP `7000` 포트
- WPF 클라이언트: `Client/App.xaml.cs`의 `127.0.0.1:7000`
- DOBOT 클라이언트: `DOBOT/dobot_client.py`의 `localhost:7000`

각 구성 요소를 다른 PC에서 실행하면 `127.0.0.1`/`localhost`를 서버 PC의 LAN 주소로 바꾸고 방화벽에서 TCP 7000을 허용하세요.

## 빌드 및 실행

서버와 클라이언트를 각각 복원·빌드합니다.

```powershell
dotnet restore .\Server\WPFSEVER\SERVER\SERVER.csproj
dotnet restore .\Client\DotBotCarClient.csproj
dotnet build .\Server\WPFSEVER\SERVER\SERVER.csproj
dotnet build .\Client\DotBotCarClient.csproj
```

권장 실행 순서는 다음과 같습니다.

1. MySQL을 시작하고 `rcs` 스키마를 준비합니다.
2. WPF 서버를 실행한 뒤 **Server Start** 버튼을 누릅니다.

   ```powershell
   dotnet run --project .\Server\WPFSEVER\SERVER\SERVER.csproj
   ```

3. DOBOT Python 클라이언트를 실행합니다.

   ```powershell
   python .\DOBOT\dobot_client.py
   ```

4. RCS WPF 클라이언트를 실행합니다.

   ```powershell
   dotnet run --project .\Client\DotBotCarClient.csproj
   ```

5. 계정을 만들거나 로그인한 뒤 상태·제어·충전 페이지를 사용합니다.

## DOBOT 제어 흐름

- `START_REQ`: 오도미터 초기화 → 전진 → 90도 회전 → 위치 재설정 → 목적지 이동
- `CONTROL_REQ(control=true)`: 주차 상태 알림 → 이동 → -90도 회전 → 역방향 주차 → 완료 응답
- `CONTROL_REQ(control=false)`: 출차 상태 알림 → 이동 → 90도 회전 → 자동 라인 추적
- `STATUS_REQ`: 전원 전압을 11.4~12.6V 범위의 0~100% 값으로 변환해 응답

로봇 명령은 수신 스레드와 분리된 큐에서 순차 실행합니다.

## 참고 및 제한 사항

- `CLI_REQ` 서버 분기에는 온도 전용 응답 구현을 점검할 필요가 있습니다. 현재 `CLI_REQ`와 `HEAT_REQ`가 같은 분기에 있고 실제 타입 검사상 온도 요청이 응답되지 않을 수 있습니다.
- `STOP_CHARGING_REQ`는 DOBOT으로 전달되지만 현재 Python 클라이언트에는 전용 처리 분기가 없습니다.
- 도어·트렁크·공조 제어는 실제 차량 하드웨어가 아니라 서버 echo 응답으로 상태를 모의합니다.
- DB 비밀번호와 일부 개발 IP가 소스에 포함되어 있으므로 공개 배포 전에 설정 분리가 필요합니다.
- 현재 인증·장치 제어 트래픽은 암호화되지 않습니다.

## 협업 규칙

- `main`은 병합용으로 두고 기능 또는 담당자별 브랜치에서 작업합니다.
- 커밋 메시지 형식: `{날짜}, {작성자}, {변경 내용}`
- Pull Request 전에 팀원에게 공유하고 검토 후 병합합니다.
