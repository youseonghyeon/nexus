# Nexus

[![release](https://img.shields.io/github/v/release/youseonghyeon/nexus)](https://github.com/youseonghyeon/nexus/releases/latest)
![macOS](https://img.shields.io/badge/macOS-27%2B-black)
![arch](https://img.shields.io/badge/Apple%20silicon-arm64-black)

[English](README.md) | 한국어

집 · 회사 · VPN 망에 흩어진 서버의 상태 확인, SSH, 터널, 파일 전송, 망 진단을 한 창에서 하는 macOS 앱입니다.

![서버 화면 — 상태, 접속 버튼, 원격 정보](docs/images/server.png)

- **서버마다 망을 압니다.** 서버마다 Direct · Intranet · VPN · Tailscale 중 하나를 지정합니다. 그 망이 꺼져 있으면 접속 버튼이 꺼지고, 켜져 있으면 그 망으로만 연결합니다.
- **내부망을 따로 씁니다.** 회사 Ethernet 어댑터를 꽂아도 그쪽으로 나가는 건 Nexus 의 연결뿐입니다. 다른 앱과 인터넷은 기본 경로를 그대로 쓰고, 시스템 경로는 바꾸지 않습니다.
- **서버에 설치할 것이 없습니다.** 사양 · 서비스 · 포트 · 예약 작업 · 실시간 부하를 SSH 로 읽습니다.

![Intranet 화면 — 게이트웨이, 링크, 그 망의 서버](docs/images/network.png)

## 설치

macOS 27 이상, Apple silicon 이 필요합니다.

```zsh
brew tap youseonghyeon/nexus
brew trust youseonghyeon/nexus    # 공식 저장소가 아닌 tap 은 한 번 신뢰 등록이 필요합니다
brew install --cask nexus
```

Homebrew 없이 설치하려면 [Releases](https://github.com/youseonghyeon/nexus/releases/latest) 에서 `Nexus-<버전>.zip` 을 받아 `Nexus.app` 을 응용 프로그램 폴더로 옮깁니다. 공증된 앱입니다.

업데이트는 앱 안에서 합니다. 새 버전이 나오면 사이드바 아래에 띠가 뜨고, **업데이트**를 누르면 설치 후 다시 시작합니다. 직접 확인하려면 **Nexus ▸ 업데이트 확인…** 을 고릅니다.

## 기능

**서버**
- 그룹별 서버 목록, 상태(응답 · 켜졌지만 SSH 안 됨 · 꺼짐), 운영 · 스테이징 태그
- [libghostty](https://github.com/ghostty-org/ghostty) 기반 SSH 터미널 탭, 로컬 셸 탭, 명령 모음
- 원격 정보(Spec · Network · Services · Ports · Schedule · Live)와 지난번 대비 변경 이력(열린 포트 · 설치된 업데이트 · 실패한 서비스 · 컨테이너 · Kernel)
- 서버 시점 진단: 터미널을 열지 않고 그 서버에서 ping · TCP · HTTP · DNS
- Linux · Windows · OpenWrt 공유기(방화벽 존 매트릭스, 접속 기기, WireGuard 피어)
- 켜짐 · 꺼짐 알림, Wake-on-LAN, 종료
- 서버당 여러 계정, 서버별 비밀번호 · 키 파일, 암호화된 메모 · 로그인 보관

**터널 · 전송 · 브라우저**
- 포트 · DB 터널 — 루프백 별칭과 hosts 이름으로 `db.work:5432` 그대로 접속
- 업로드 · 다운로드(진행률, 폴더, Finder 에서 끌어 놓기) — 멈춤과 이어받기, 이미 있는 파일은 건너뛰기, 보내기 전 미리보기
- 서버를 거치는 앱 안 브라우저 탭 — `127.0.0.1` 은 그 서버 자신. 서버별 즐겨찾기(끌어서 순서 바꾸기)와 페이지 확대 · 축소
- 웹 페이지 · 로그 줄의 기기 안 번역 — 글이 Mac 밖으로 나가지 않음

**이 Mac**
- Wi-Fi · Ethernet · VPN · Tailscale · Intranet 상태와 켜기 · 끄기
- Ping · 경로 추적 · TCP · DNS · HTTP 단계별 시간 · ARP 스캔 — 고른 어댑터로만
- 라우팅 테이블과 경로 그림, 패킷 캡처(대화 · TCP 문제 · DNS · WireGuard 요약, `.pcap` 저장)
- System · Disk · Bluetooth 화면
- 창을 닫아도 쓰는 메뉴바 패널: 망 스위치 · 서버 상태 · 터널

![System 화면 — CPU, 메모리, 프로세스, 전원](docs/images/system.png)

## 시작하기

1. 사이드바의 **서버 추가**를 누릅니다.
2. 이름 · IP · 사용자 · 종류(Linux / Windows / OpenWrt)를 넣고 망을 고릅니다.

   | 망 | 언제 |
   | --- | --- |
   | Direct | 같은 대역이거나 공인 IP — 이 Mac 의 기본 경로로 |
   | Intranet | 별도 Ethernet 어댑터로만 연결되는 내부망 |
   | VPN | 시스템 VPN(WireGuard 등)이 연결돼 있을 때 |
   | Tailscale | Tailscale 피어 |

3. 서버를 고르면 상태가 나옵니다. **SSH** 를 누르면 터미널 탭이 열립니다.

접속 카드에 비밀번호를 저장하면 SSH · 터널 · 전송에서 다시 묻지 않습니다. 키 파일도 서버마다 지정할 수 있습니다.

### 단축키

| 키 | 동작 |
| --- | --- |
| ⌘K | 서버 · 터널 검색 |
| ⌘1 – ⌘9 | 그 번호의 서버 고르기 (⌘ 를 누르고 있으면 번호가 보입니다) |
| ⌘T / ⌘⇧T | 새 SSH 탭 / 로컬 셸 탭 |
| ⌘W | 보이는 탭 닫기 |
| ⌘⇧[ / ⌘⇧] | 이전 / 다음 탭 |
| ⌘P | 명령 모음 |
| ⌘F | 터미널에서 찾기 (⌘G 다음 · ⌘⇧G 이전) |
| ⌘+ / ⌘− / ⌘0 | 브라우저 탭: 확대 / 축소 / 원래 크기 (터미널 탭에서는 글자 크기) |
| ⌘[ / ⌘] | 브라우저 탭: 뒤로 / 앞으로 |
| ⌘R | 지금 상태 확인 |
| ⌥⌘P | 패킷 캡처 |
| ⌘, | 설정 |

## 서버 목록

서버 목록은 텍스트 파일 하나입니다: `~/Library/Application Support/Servers/servers.conf`. 앱에서 바꾸면 이 파일에 쓰이고, 직접 고친 뒤에는 ⌘⇧R 로 다시 읽습니다.

```ini
[homelab]
group=home
network=tailscale
type=linux
ip=100.101.0.1
user=alice
port=22
role=Home server
env=HOST, K3S
```

모든 키의 설명은 파일 머리 주석에 있습니다. 더 많은 예시는 [`servers.conf`](servers.conf) 에 있습니다. 목록은 **서버 ▸ 서버 내보내기… / 가져오기…** 로 주고받습니다. 비밀번호는 들어가지 않습니다.

## 권한과 개인 정보

| 권한 | 용도 |
| --- | --- |
| 위치 | Wi-Fi 이름(SSID)을 읽을 때 macOS 가 요구합니다 |
| Bluetooth | Bluetooth 화면의 기기 배터리 · 연결 |
| 알림 | 서버 켜짐 · 꺼짐, 전송 완료 · 실패 |
| 관리자 인증 | 네트워크 서비스 켜기 · 끄기, hosts 이름, 패킷 캡처 — 그때마다 Touch ID 또는 암호 |

- **비밀번호**는 `passwords.bin` 에 AES-GCM 으로 암호화합니다. 키는 로그인 키체인에 있어 파일만으로는 풀 수 없습니다.
- **메모 · 로그인**은 같은 키로 `notes.bin` 에 암호화합니다.
- **사용 통계를 보내지 않습니다.** 등록한 서버 말고 접속하는 곳은 다음뿐입니다.
  - GitHub — 업데이트 확인, 켤 때와 하루 한 번
  - ip-api.com, 실패하면 ipify — 공인 IP · 위치, 망 화면을 볼 때
  - 누를 때만: 속도 측정(Apple `networkQuality`), 경로 추적의 주소 검색(ip-api.com), 진단에 직접 넣은 대상
- Mac 관리자 암호는 저장하지 않습니다.

관리자 인증에 Touch ID 를 쓰려면 한 번 실행합니다.

```zsh
sudo sh -c 'printf "auth       sufficient     pam_tid.so\n" > /etc/pam.d/sudo_local'
```

## 그 밖

- 버전별 변경: [CHANGELOG.md](CHANGELOG.md)
- 함께 쓰는 프로젝트: [libghostty-spm](https://github.com/Lakr233/libghostty-spm)(터미널), [Sparkle](https://github.com/sparkle-project/Sparkle)(업데이트)
- 무료로 받아 쓸 수 있습니다. 소스 코드는 공개하지 않습니다 — [LICENSE](LICENSE).
