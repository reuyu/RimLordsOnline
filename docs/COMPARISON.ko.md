# RimLords Online, Multiplayer, RimWorld Together 비교

[English](COMPARISON.md) · **한국어**

RimLords Online은 전용 서버가 있는 림월드 1.7 멀티플레이 모드입니다. 여러 플레이어가 계속 이어지는 행성 하나를 함께 쓰고, 정착지마다 따로 배속이 흐릅니다. 다른 정착지를 찾아가 같은 맵에서 실시간으로 함께 놀고, 사람과 거래하고, 영주나 봉신이 되고, 주인이 접속해 있지 않은 정착지도 습격할 수 있습니다.

이 문서는 가장 많이 알려진 두 림월드 멀티 모드인 **Multiplayer**(Zetrith와 rwmt 팀)와 **RimWorld Together**를 우리 모드와 비교합니다. 둘 다 오래된 커뮤니티 프로젝트이고, 잘하는 것이 서로 다릅니다. 두 모드에 대한 사실은 각 모드의 공식 자료에서 가져왔고, [출처](#출처)에 모아 두었습니다.

> **확인한 날짜: 2026-12-29.** 모드는 빨리 바뀝니다. 지금과 다른 내용이 있으면 [디스코드](https://discord.gg/dM9a7JYZWg)나 이슈로 알려 주세요.

## 짧은 답

- **친구들이 서로 다른 시간에 들어왔다 나가는, 계속 이어지는 월드를 원한다면:** RimLords Online이나 RimWorld Together. 둘 다 전용 서버가 있고 정착지가 따로입니다.
- **접속하지 않은 사람에게 한 습격도 그 정착지에 실제로 남고, 영주·봉신·세금·국경까지 원한다면:** RimLords Online.
- **여러 사람이 한 정착지를 동시에 함께 운영하고, 시험된 모드 목록이 많아야 한다면:** Multiplayer.

## 비교표

| | **RimLords Online** | **Multiplayer** (Zetrith, rwmt) | **RimWorld Together** |
|---|---|---|---|
| 림월드 버전 | 1.7 [O2] | 최신 정식 배포 v0.11.5는 "for RW 1.6.4633"입니다. 창작마당 태그는 1.5, 1.6입니다. 1.7 지원은 열려 있는 풀 리퀘스트에 있고, 그중 하나는 초안입니다. [M1][M2][M5] | 1.7(배포 26.10.20.1부터 1.6은 지난 버전). 창작마당 태그는 1.6, 1.7. [R1][R2] |
| 게임이 돌아가는 곳 | 전용 서버가 월드를 보관합니다. 각자의 게임이 자기 정착지를 돌립니다. 서버는 림월드를 띄우지 않습니다. [O1][O4] | 보통 호스트가 게임을 시작하고 "Host a server"를 누르면 다른 사람이 그 게임에 들어갑니다. 독립 서버 프로그램도 있는데, 프로젝트는 "for testing"(시험용)으로 제공합니다. 모두가 같은 게임 하나를 돌립니다. [M4][M6] | 따로 받아서 돌리는 전용 서버 프로그램이 있습니다. [R2] |
| 함께 접속해 있어야 하나 | 아니요. 원할 때 내 정착지를 합니다. | 대체로 그렇습니다. FAQ는 "more for 'live' play"라고 하고, "everyone plays when they want"를 원하면 RimWorld Together를 권합니다. [M3] | 아니요. 정착지와 속도가 각자 따로입니다. [R1] |
| 배속 | 정착지마다 시계와 배속이 따로입니다. 함께 쓰는 맵에서는 아무도 멈출 수 없고, 적대 플레이어가 있으면 1배속으로 고정됩니다. [O1][O4] | "Async time"을 켜면 맵마다 시간이 따로 흐릅니다. 시간 조작은 모두, 가장 느린 값, 호스트만 중에서 고릅니다. [M2][M4] | 정착지마다 속도가 따로입니다. [R1] |
| 같은 맵에서 실시간으로 놀기 | 됩니다. 상단, 수송 포드, 셔틀, 그래브십으로 찾아갑니다. 주인의 게임이 맵을 돌리고, 손님은 그 맵을 실시간으로 봅니다. [O1][O2] | 됩니다. 모두가 한 게임에서 노는 것이 핵심입니다. [M2] | 온라인 방문과 온라인 습격이 2026년에 들어왔습니다(26.3.6.2, 26.2.7.1). 위키는 실시간 습격에 미리보기 기능이 필요하고 "highly experimental"이라고 적고 있습니다. [R2][R3] |
| 접속하지 않은 사람 습격 | 습격하는 사람이 주인의 실제 저장된 정착지와 싸웁니다. 결과는 다시 저장되고, 주인은 다음 접속 때 그 결과에서 습격 편지와 함께 시작합니다. 주인의 정착민은 스스로 지킵니다. [O2][O4] | 한 게임을 함께 쓰므로 게임에 들어와 있는 사람이 상대입니다. [M3] | 습격은 "a copy of the target player's last saved state"를 불러오고, 그 안에서 한 일은 "do not affect the target player's actual game"입니다. [R3] |
| 거래 | 거래 탁자에 올려놓고 채팅으로 흥정하다가, 둘 다 수락하면 끝납니다. 오프라인 판매로 접속하지 않은 동안에도 물건을 팝니다. [O1] | 같은 게임이므로 물건을 그냥 옮기면 됩니다. 멀티팩션에서 정착민을 넘길 때는 개발자 모드를 씁니다. [M3] | 거래, 선물, 수송 포드 전달, 지원이 있습니다. "Both players must be online for gifting and trading." [R4] |
| 세력과 정치 | 내 세력이 따로 있습니다. 남작부터 공작까지의 작위, 봉신, 세금, 월드맵의 국경, 성벽과 성문, 도로가 있습니다. [O1][O2] | 기본은 한 세력입니다. 플레이어마다 세력을 따로 두는 멀티팩션(협동이나 PvP)은 베타 옵션입니다. [M2][M3] | 플레이어 "길드"에 소유자·운영자·구성원 역할이 있습니다. 도로, 사이트, 다른 플레이어에게 보내는 이벤트가 있습니다. [R1][R5] |
| 모드 | 모두 서버의 모드 목록을 써야 합니다. 목록이 다르면 창에서 없는 모드를 구독하고, 순서를 맞추고, 게임을 다시 켤 수 있습니다. 대부분의 모드는 시험해 보지 못했습니다. [O1][O2] | 모드와 모드 설정이 같아야 합니다. 모든 모드가 되지는 않습니다. 점수가 매겨진 호환 목록이 있습니다. [M2][M3] | 모드를 필수, 선택, 금지로 나눌 수 있습니다. 창작마당 설명은 "over 90%"의 모드가 바로 된다고 합니다. [R1][R6] |
| DLC | 없어도 됩니다. 공개 서버는 DLC를 모두 끄고 돌아갑니다. 내 서버에서는 모든 플레이어가 가진 DLC를 필수로 할 수 있습니다. [O1][O3] | 모두 같은 DLC가 있어야 합니다. Anomaly는 "some parts of it work"입니다. [M3] | 창작마당 설명은 "regardless of mods or DLCs"라고 합니다. 위키에 서버에서 DLC를 설정하는 법이 있습니다. [R1][R6] |
| 접속 | 스팀 계정으로 로그인하고 비밀번호는 없습니다. 누구나 들어오는 공개 서버가 있습니다. [O1] | 포트포워딩 없이 스팀으로 들어가거나, LAN이나 직접 연결을 씁니다. [M2][M4] | 직접 연결이나 서버 목록에서 들어갑니다. [R2][R7] |
| 역사 | 새 프로젝트입니다. 1.0이 2026년 12월에 나왔습니다. | 2018년부터. 창작마당 구독자 약 46만 5천 명. [M1][M2] | 2023년부터. 창작마당 구독자 약 11만 8천 명. [R1] |

## 자주 겪는 문제와 RimLords Online의 방법

다른 프로젝트가 자기 문서에 직접 적어 둔 문제입니다. 항목마다 우리 방법을 함께 적었습니다. 우리 방법에도 한계가 있습니다([한계](#rimlords-online의-한계) 참고).

### Multiplayer

1. **함께 접속해서 노는 데 맞춰져 있습니다.** 보통 한 사람이 호스트를 하고 나머지가 그 게임에 들어갑니다. 2026년부터 독립 서버가 있지만 프로젝트는 "for testing"(시험용)으로 제공하고, 거기서도 모두가 게임 하나를 함께 씁니다. 서로 다른 시간에 놀고 싶은 사람에게는 FAQ가 직접 다른 모드를 권합니다. [M3][M4][M6]
   **RimLords Online:** 월드는 전용 서버에 있습니다. 누구나 언제든 들어와 자기 정착지를 합니다. 주인이 접속해 있는 정착지를 찾아가면 주인의 게임이 그 맵을 돌립니다. 주인이 없으면 내 게임이 주인의 저장된 정착지를 돌리고, 결과는 주인에게 돌아갑니다.
2. **동기화 깨짐(desync).** FAQ는 나쁜 연결, 호환되지 않는 모드, 맞지 않는 설정 파일, 다른 게임 파일을 원인으로 듭니다. [M3]
   **RimLords Online:** 손님은 같은 시뮬레이션을 동시에(lockstep) 돌리지 않습니다. 호스트 맵의 미러를 보면서 명령을 보냅니다. 월드는 함께 쓰지만, 정착지 하나는 한 게임이 돌립니다.
3. **림월드 1.7.** 확인한 날 기준으로 최신 Multiplayer 배포는 1.6용이고, 1.7 지원은 열려 있는 풀 리퀘스트에 있습니다. [M1][M5]
   **RimLords Online:** 1.7 전용으로 만들었습니다.
4. **정착지를 따로 두는 것이 주 모드가 아닙니다.** 멀티팩션은 베타 옵션입니다. FAQ는 정착지가 많으면 성능이 떨어지고, 한 칸에 여러 세력을 두면 "likely going to be unstable"이라고 적고 있습니다. [M2][M3]
   **RimLords Online:** 플레이어마다 세력을 따로 두는 것이 기본입니다. 각자의 게임은 자기 정착지와 찾아간 맵만 돌립니다.

### RimWorld Together

1. **접속하지 않은 사람에게 한 습격이 그 정착지를 바꾸지 않습니다.** 습격은 마지막 저장본의 사본을 불러오고, 거기서 한 일은 상대의 실제 게임에 영향을 주지 않습니다. [R3]
   **RimLords Online:** 접속하지 않은 사람을 습격하면 그 사람의 실제 저장된 정착지에서 싸우고, 결과가 남습니다. 정착지를 점령하거나 폐허로 만들 수 있습니다. 주인이 없는 동안 주인의 정착민은 스스로 지킵니다.
2. **실시간 습격은 시험 기능입니다.** 위키는 미리보기 기능이 필요하고 "could cause major issues with your save"라고 적고 있습니다. [R3]
   **RimLords Online:** 같은 맵에서 실시간으로 놀기, 방문, 습격이 모드의 핵심입니다. 접속해 있는 사람을 습격하면 주인의 맵에서 실시간으로 싸웁니다.
3. **거래와 이벤트는 상대가 접속해 있어야 합니다.** [R4][R5]
   **RimLords Online:** 거래 탁자도 두 사람이 모두 있어야 합니다. 대신 오프라인 판매를 쓰면 내가 없는 동안에도 다른 사람이 내 물건을 살 수 있습니다.

## 어떤 모드를 고를까

**RimLords Online이 맞는 경우**
- 림월드 1.7을 하고, 호스트가 자는 동안에도 언제나 열려 있는 서버를 원할 때
- 친구들이 서로 다른 시간에 놀고, 각자 자기 정착지를 자기 속도로 하고 싶을 때
- 접속하지 않은 사람에게 한 것까지 포함해 습격이 실제로 남고, 진짜 정복(점령이나 폐허)을 원할 때
- 영주와 봉신, 작위, 세금, 국경, 성벽, 성문, 도로 같은 정치 요소가 좋을 때
- 공개 서버에서 DLC 없이, 스팀 로그인만으로 바로 해 보고 싶을 때

**Multiplayer가 맞는 경우**
- 친구 두 명에서 여덟 명이 모두 함께 접속해 한 정착지와 한 세력을 같이 할 때
- 모드를 많이 쓰고, 가장 많이 시험된 호환 목록이 필요할 때
- 림월드 1.6 이하를 하거나, 가장 오래된 프로젝트를 원할 때

**RimWorld Together가 맞는 경우**
- 정착지가 따로인 계속 이어지는 월드에서, 일부 사람만 쓰는 모드(선택 모드)까지 포함해 모드를 많이 쓰고 싶을 때
- 접속하지 않은 사람에게 한 습격이 사본으로 돌아서, 내 실제 정착지가 위험해지지 않는 쪽이 좋을 때

## RimLords Online의 한계

- 림월드 1.7만 됩니다.
- 모든 플레이어가 서버와 똑같은 모드 목록을 써야 합니다. 대부분의 모드는 시험해 보지 못했으니 친구와 먼저 시험해 보세요.
- 서버의 행성에서 새 정착지로 시작합니다. 하던 세이브는 가져올 수 없습니다.
- 공개 서버는 DLC를 모두 끄고 돌아갑니다.
- 함께 쓰는 맵 하나에 손님은 기본 6명입니다(호스트 제외).
- 내 서버는 윈도우에서 열기가 가장 쉽습니다. 리눅스는 덜 시험했습니다. 집 밖의 플레이어가 들어오려면 포트포워딩이나 Tailscale 같은 VPN이 필요합니다.
- 새 프로젝트이고(2026년 12월 1.0), 커뮤니티가 작습니다.
- AI(Claude)의 도움을 받아 개발합니다. Multiplayer(MIT)의 코드를 고쳐 쓴 부분이 있습니다. [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)를 보세요.

## 출처

모두 2026-12-29에 확인했습니다.

**RimLords Online**
- [O1] 이 저장소의 [README](../README.ko.md)(서버 v1.0.1)
- [O2] [스팀 창작마당 페이지](https://steamcommunity.com/sharedfiles/filedetails/?id=3848011470)(태그 1.7)
- [O3] [서버 설정](SETTINGS.ko.md)
- [O4] 모드의 구조(주인이나 습격자가 함께 쓰는 맵을 돌리고, 서버가 정본을 보관하고, 시간 규칙이 있음). 이 저장소의 [FAQ](FAQ.ko.md)에 설명했습니다.

**Multiplayer** (Zetrith, rwmt)
- [M1] [GitHub 저장소와 배포 목록](https://github.com/rwmt/Multiplayer/releases): 최신 배포 "v0.11.5 for RW 1.6.4633"(2026-04-29)
- [M2] [스팀 창작마당 페이지](https://steamcommunity.com/sharedfiles/filedetails/?id=2606448745): 태그 1.5·1.6, 구독자 약 46만 5천 명, "We recommend a max of 8", async time, 멀티팩션 베타
- [M3] [FAQ](https://hackmd.io/@rimworldmultiplayer/faq)(마지막 수정 2025-07-30)
- [M4] [Playing Rimworld Multiplayer](https://hackmd.io/@rimworldmultiplayer/play)(마지막 수정 2025-07-30): 호스팅, async time, 시간 조작
- [M5] 풀 리퀘스트 [#997 "[Draft] Add experimental RimWorld 1.7 support"](https://github.com/rwmt/Multiplayer/pull/997), [#1000 "RimWorld 1.7 runtime fixes"](https://github.com/rwmt/Multiplayer/pull/1000), 둘 다 열려 있음
- [M6] ["Continuous" 개발 빌드](https://github.com/rwmt/Multiplayer/releases/tag/continuous)(2026-11-06): "Supported RimWorld versions: latest 1.6", 독립 서버는 "for testing". v0.11.5 배포 노트에도 전용 서버 지원 작업이 적혀 있습니다.

**RimWorld Together**
- [R1] [스팀 창작마당 페이지](https://steamcommunity.com/sharedfiles/filedetails/?id=3005289691): 태그 1.6·1.7, 구독자 약 11만 8천 명, 기능 목록, 라이선스 CC BY-NC-ND 4.0
- [R2] [GitHub 저장소](https://github.com/RimWorld-Together/Rimworld-Together)와 [배포 목록](https://github.com/RimWorld-Together/Rimworld-Together/releases): 온라인 습격(26.2.7.1), 온라인 방문(26.3.6.2), 1.7(26.10.20.1)
- [R3] [위키: Raiding](https://rimworldtogether.wiki.gg/wiki/Raiding)(마지막 수정 2026-06-13)
- [R4] [위키: Trading](https://rimworldtogether.wiki.gg/wiki/Trading)(마지막 수정 2026-06-13)
- [R5] [위키: Events](https://rimworldtogether.wiki.gg/wiki/Events)(마지막 수정 2025-10-18)
- [R6] [위키: Adding Mods and DLCs](https://rimworldtogether.wiki.gg/wiki/Adding_Mods_and_DLCs)(마지막 수정 2026-06-12)
- [R7] [위키: Troubleshooting](https://rimworldtogether.wiki.gg/wiki/Troubleshooting)(마지막 수정 2025-12-05)

RimLords Online은 팬이 만든 프로젝트이며 Ludeon Studios, Multiplayer 팀, RimWorld Together 팀과 관련이 없습니다.
