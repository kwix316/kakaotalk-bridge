<h1 align="center">KakaoTalk Bridge</h1>

<p align="center">
  <strong>별도의 Loco 클라이언트 없이, 기존 PC KakaoTalk 세션의 원본 전송 경로를 재사용하는 네이티브 브리지 연구</strong>
</p>

<p align="center">
  <sub>Unofficial research project · Documentation only · Source code not published</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-research-orange" alt="Status: research">
  <img src="https://img.shields.io/badge/source-not%20published-lightgrey" alt="Source: not published">
  <img src="https://img.shields.io/badge/platform-Windows-0078D4" alt="Platform: Windows">
</p>

---

> **“메시지 한 건을 보내기 위해 로그인, 토큰, 암호화와 재접속까지 다시 구현해야 할까? 이미 로그인한 PC KakaoTalk의 원본 전송 경로를 더 좁고 통제 가능한 경계로 사용할 수는 없을까?”**

---

## 현재 공개 범위 — 문서만 공개합니다

`kakaotalk-bridge`는 설치 가능한 프로그램이나 배포 준비가 끝난 오픈소스 라이브러리가 아닙니다. 현재 저장소는 프로젝트가 왜 시작됐고, 어떤 방식으로 위험을 줄이려 했으며, 어디까지 검증했는지를 기록하기 위한 **연구 문서 저장소**입니다.

소스 코드와 실행 바이너리는 공개하지 않습니다. 따라서 지금은 내려받아 실행하거나 다른 프로젝트의 의존성으로 사용할 수 없습니다.

| 항목 | 현재 상태 |
| --- | --- |
| **프로젝트 단계** | 연구용 프로토타입 |
| **공개 콘텐츠** | 설계와 검증 문서 |
| **소스 코드** | 비공개 |
| **실행 바이너리** | 배포하지 않음 |
| **설치 방법** | 제공하지 않음 |
| **지원 범위** | 분석한 특정 Windows 빌드 |

---

## 왜 kakaotalk-bridge인가요?

PC KakaoTalk 자동화를 조사할 때 처음 검토한 방향은 `Loco` 프로토콜을 외부에서 직접 구현하는 것이었습니다. 하지만 외부 클라이언트가 실제 세션을 만들려면 메시지 형식만 맞추는 것으로 끝나지 않습니다. 로그인 상태, 토큰, 암호화 컨텍스트, 연결 수명, 재접속 정책과 서버 변화까지 애플리케이션 바깥에서 다시 책임져야 합니다.

문제는 “프로토콜을 구현할 수 있는가”가 아니라 **새로운 인증·세션 경계를 만드는 것이 정말 필요한가**였습니다.

이 프로젝트는 질문의 방향을 바꿨습니다. 사용자가 이미 로그인한 PC KakaoTalk이 있고, 그 프로세스 안에 검증된 방 객체와 원본 메시지 전송 경로가 살아 있다면, 별도의 Loco 세션을 만들지 않고 그 경로를 제한적으로 재사용할 수 있는지 확인하기로 했습니다.

### 더 안전하다는 말의 범위

네이티브 브리지가 모든 면에서 더 안전하다는 뜻은 아닙니다. 줄어드는 위험과 새로 생기는 위험이 분명히 다릅니다.

- 줄어드는 범위: 별도 로그인, 토큰 저장, 암호화 상태와 네트워크 세션 재구현
- 새로 생기는 범위: 대상 프로세스 내부 DLL 로드, 비공개 ABI 호출과 버전 호환성

그래서 이 프로젝트에서 안전성은 “위험이 없다”는 뜻이 아닙니다. **다루는 권한과 입력을 최소화하고, 검증할 수 없는 상태에서는 아무것도 하지 않는 것**을 뜻합니다.

### 무엇이 다른가

| 관점 | 외부 Loco 구현 | 네이티브 브리지 방식 |
| --- | --- | --- |
| **로그인 세션** | 별도 세션 구현 | 기존 데스크톱 세션 재사용 |
| **인증 정보** | 외부 코드가 취급할 수 있음 | 별도로 추출하지 않음 |
| **네트워크 연결** | 프로토콜과 연결 정책 재구현 | 원본 KakaoTalk 전송 계층 사용 |
| **호환성 위험** | 서버 프로토콜 변경 | 클라이언트 바이너리 변경 |
| **실행 위치** | KakaoTalk 외부 | KakaoTalk 프로세스 내부 |
| **핵심 방어선** | 자격 증명 보호 | 버전 고정과 fail-closed 검증 |

이 방식은 Loco를 더 잘 흉내 내는 프로젝트가 아닙니다. **Loco를 별도로 구현해야 하는 범위 자체를 줄이는 실험**입니다.

---

## 어떻게 돌아가나요?

외부 도우미는 KakaoTalk 서버에 직접 접속하지 않습니다. 명시적인 시작 절차를 거쳐 버전 고정형 브리지 DLL을 실행 중인 KakaoTalk에 로드하고, 현재 Windows 사용자만 접근할 수 있는 로컬 named pipe를 엽니다.

전송 요청이 들어오면 브리지는 입력을 검증하고 KakaoTalk UI 스레드에 작업을 전달합니다. UI 스레드에서는 실행 중인 manager에서 `chat_id`로 실제 방 객체를 다시 찾고, 요청의 방 유형과 현재 객체가 일치하는지 확인한 뒤 원본 메시지 객체와 전송 함수를 사용합니다.

```mermaid
sequenceDiagram
    accTitle: KakaoTalk Bridge Message Flow
    accDescr: 외부 도우미가 Windows thread hook으로 브리지를 시작하고 로컬 pipe 요청을 KakaoTalk UI 스레드의 원본 전송 경로로 전달하는 과정을 보여줍니다.

    participant helper as 🖥️ 외부 도우미
    participant ui_thread as 👤 KakaoTalk UI 스레드
    participant bridge as 🔌 프로세스 내부 브리지
    participant send_path as 📤 원본 전송 경로

    helper->>ui_thread: Bootstrap hook과 시작 메시지
    ui_thread->>bridge: Lifecycle worker 생성
    bridge->>bridge: 빌드와 UI 스레드 검증
    bridge-->>helper: 로컬 pipe 준비

    Note over helper,bridge: 별도 Loco 세션을 만들지 않음

    helper->>bridge: 길이 지정 JSON 요청
    bridge->>ui_thread: 전송 작업 dispatch
    ui_thread->>send_path: 원본 메시지 전송 호출
    send_path-->>ui_thread: 수락 또는 거부
    ui_thread-->>bridge: 실행 결과
    bridge-->>helper: 길이 지정 JSON 응답
```

### 두 개의 hook, 서로 다른 역할

브리지 시작과 실제 메시지 dispatch는 같은 hook에 맡기지 않습니다.

1. 외부 lifecycle hook은 브리지의 시작 또는 종료 명령만 전달합니다. Callback 안에서 무거운 검증과 시작 작업을 실행하지 않고 별도 worker를 만든 뒤 반환합니다.
2. 프로세스 내부 dispatch hook은 시작 후 유지되며, 로컬 pipe가 받은 작업을 검증된 KakaoTalk UI 스레드에서 실행합니다.

시작 worker는 브리지가 종료될 때까지 살아 있으면서 dispatch hook과 DLL의 수명을 보유합니다. 종료 시에는 pipe 서버를 멈추고 진행 중인 작업이 없는지 확인한 뒤 hook과 DLL을 순서대로 해제합니다.

### 검증할 수 없으면 보내지 않는다

| 경계 | 확인하는 것 | 실패 시 동작 |
| --- | --- | --- |
| **빌드** | 버전, 실행 파일 해시와 PE 구조 | 시작 거부 |
| **함수** | 사용 함수의 prologue와 manager | 시작 거부 |
| **스레드** | visible window와 단일 UI 스레드 | 시작 거부 |
| **IPC** | 로컬 사용자, frame 크기와 JSON 형식 | 요청 거부 |
| **채팅방** | `chat_id`와 실제 room type | 전송 거부 |
| **메시지** | UTF-8, 길이와 지원 옵션 | 전송 거부 |
| **종료** | 진행 중인 UI 작업 | DLL unload 보류 |

---

## 현재까지 확인한 것

현재 검증은 하나의 분석 대상 빌드와 제한된 메시지 경로를 기준으로 합니다. 범용 호환성을 주장하지 않습니다.

### 확인한 범위

- DLL load, callback, unhook과 unload 수명주기
- Worker bootstrap과 UI 스레드 ping
- 현재 사용자 전용 로컬 named pipe 요청·응답
- Pipe worker에서 KakaoTalk UI 스레드로 전달되는 dispatch
- 실행 중인 방 객체를 다시 조회하고 room type을 대조하는 과정
- 원본 일반 텍스트 전송 경로를 통한 단일 메시지 수신 확인
- 전송 후 정상 Stop, pipe 제거, hook 해제와 DLL unload
- 종료 후 KakaoTalk 정상 응답과 신규 crash 부재 확인

### 아직 일반 사용을 위해 확인하지 않은 범위

- KakaoTalk 업데이트에 대한 자동 호환
- 다양한 Windows 버전과 설치 환경
- 모든 채팅방 유형과 메시지 옵션
- 장시간 실행과 높은 요청 빈도
- 장애 후 자동 복구와 운영 모니터링
- 공개 배포에 필요한 재현 가능한 빌드와 독립 보안 검토

한 번의 성공적인 전송은 구조가 성립한다는 증거일 뿐, 제품 수준의 안정성을 의미하지 않습니다.
