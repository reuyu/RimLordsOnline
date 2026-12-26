# 전체 설정 목록

[English](SETTINGS.md) | **한국어** | [설명서로 돌아가기](../README.ko.md)

두 파일 모두 서버 폴더에 있습니다. 고친 뒤 서버를 다시 켜야 반영됩니다. 적지 않은 항목은 기본값을 씁니다. 항목 이름은 대소문자까지 그대로 적습니다. 게임 하루는 60,000틱입니다.

## `server_balance_config.json`

JSON 한 덩어리다. 적지 않은 항목은 기본값을 쓴다. 이름은 대소문자까지 그대로 쓴다.

### 접속·보안

| 항목 | 기본값 | 배포 템플릿 | 뜻 |
|---|---|---|---|
| `ServerPort` | 7777 | 7777 | 듣는 TCP 포트. 순서: `--port=N`, 환경 변수 `WE_SERVER_PORT`, 이 값. |
| `SteamOnlyLogin` | true | true | 켜면 일반 접속은 Steam만 받는다. 첫 접속 때 서버가 발급한 토큰으로 사칭을 막는다. |
| `AllowTestControl` | false | false | 자동 시험용 통로. 절대 켜지 않는다. 환경 변수 `WE_ALLOW_TEST_CONTROL=1`도 이것을 켠다. |
| `AutoAdminFirstPlayer` | false | false | 처음 인증된 플레이어를 어드민으로 만든다. 공개 서버는 끄고 콘솔 `admin`으로 지정한다. |
| `MaxConcurrentPlayers` | 100 | 100 | 동시 접속 플레이어 상한(0 = 무제한). 넘으면 `SERVER_FULL`로 거부한다. 어드민과 `capexempt` 예외자는 상한과 관계없이 들어온다. |
| `MaxConnections` | 200 | 200 | 인증 전 연결까지 센 TCP 연결 상한. 넘으면 새 연결을 바로 닫는다. |
| `MaxPendingConnections` | 64 | 64 | 인증 전 연결 전체 상한. |
| `MaxPendingPerAddress` | 8 | 8 | 한 IP의 인증 전 연결 상한. 127.0.0.1은 세지 않는다. |
| `HandshakeTimeoutSeconds` | 15 | 30 | 연결 뒤 이 시간 안에 인증하지 못하면 끊는다. |
| `RequiredGameVersion` | "1.7" | "1.7" | 클라이언트 RimWorld 버전(major.minor). 비우면 검사하지 않는다. |
| `AllowDlcInRequiredMods` | false | 없음 | 요구 모드 목록에 DLC를 넣을 수 있게 한다. DLC를 쓰는 서버는 월드를 만들기 전에 켠다. |
| `ModConfigExcludedPackageIds` | 빈 목록 | 없음 | 설정을 저장하거나 공유하지 않을 모드의 packageId 목록. 예: `["some.mod", "other.mod"]`. 화면 모드와 키를 저장하는 모드가 든 기본 목록에 더해진다. 이미 저장된 설정은 다음에 켤 때 지운다. |
| `WorldHostAccountId`, `WorldHostSecret` | 빈 값 | 없음 | 월드 호스트 클라이언트용 계정. 비우면 월드 호스트를 받지 않는다. 일반 운영에서는 비워 둔다. |

### 시간

| 항목 | 기본값 | 뜻 |
|---|---|---|
| `WorldTimeSpeed` | 3.0 | 월드 시계 배속(3.0 = 초당 180틱). 상단·그래브십 이동, 세금 주기 등 월드 시간이 이 배속을 따른다. |
| `WorldConditionTimeScale` | 1.0 | 행성 현상(독성 낙진 등) 길이와 다시 오는 간격의 배율. 1이면 월드 틱 기준 바닐라 길이. |
| `WorldConditionCheckSeconds` | 5 | 전역 현상 끝내기·이야기꾼 호스트 확인 주기(초). |
| `SessionSpeedControl` | "Everyone" | 공유 세션 맵 배속을 누가 바꾸나. `Everyone` 또는 `HostOnly`. |
| `RestartCooldownSeconds` | 0 | 정착지를 포기한 뒤 다시 착륙하기까지 기다리는 시간(초). |

### 세력·작위

| 항목 | 기본값 | 뜻 |
|---|---|---|
| `TierRequirements` | 도시국가 1명·40000, 소세력 3명·80000, 국가 5명·150000, 제국 9명·250000 | 등급 조건. 구성원 수 ≥ `MinMembers`이고 재산 ≥ `MinSettlementWealth`인 정착지를 하나 이상 가지면 그 등급이다. 키는 `CityState`, `MinorFaction`, `Nation`, `Empire`. |
| `TierBorderRadii` | 부족 1, 도시국가 2, 소세력 3, 국가 4, 제국 5 | 등급별 국경 반경(타일). |
| `TitleTerritoryRadii` | 남작·자작 1, 백작·후작 2, 공작 3, 왕 4, 황제 5 | 작위별 영지 반경(타일). |
| `TierDirectVassalQuota` | 등급·작위별 표 | 각 작위가 직속으로 둘 수 있는 봉신 수. 표에 없는 작위는 0. |
| `TierPromotionRequiresConfirmation` | true | 승격은 통치자가 확인할 때만 한다. false면 조건을 채우는 즉시 승격한다. |
| `DemotionGracePeriodWorldTicks` | 180000 (3일) | 강등 조건이 된 뒤 실제로 강등하기까지 유예. |
| `SuccessionDeferTicks` | 180000 (3일) | 작위 정착민 계승을 미루는 시간(그 플레이어의 게임 시간). |
| `CooldownFactionJoinRequestSeconds` | 30 | 세력 가입 신청 쿨다운(초). |

### 공유 세션·맵

| 항목 | 기본값 | 뜻 |
|---|---|---|
| `SessionMaxParticipants` | 6 | 한 세션의 참가자 상한(호스트 제외). |
| `MaxMapBundlesPerPlayer` | 8 | 한 사람이 서버에 올릴 수 있는 정착지 아닌 맵(야영지 등) 덩어리 수. |
| `BlobDownloadBytesPerSecond` | 8000000 | 맵 덩어리 내려받기 초당 바이트 예산. |
| `SessionResumeGraceMilliseconds` | 1000 | 세션 재개 유예(ms). |
| `CrisisEndQuietSeconds` | 10 | 위기가 끝났다고 볼 조용한 시간(초). |
| `MaxMapMarkersPerPlayer` | 20 | 한 사람이 동시에 열어 둘 수 있는 지도 표지 수. |
| `BorderAlertCooldownTicks` | 2500 (게임 1시간) | 같은 상단이 같은 국경에 다시 들어와도 이 시간 안에는 다시 알리지 않는다. |
| `PresenceOfflineDelaySeconds` | 3 | 끊긴 뒤 이 시간 안에 다시 붙으면 오프라인으로 알리지 않는다. |

### 상단·운송

| 항목 | 기본값 | 뜻 |
|---|---|---|
| `CaravanVisionShootingStep` / `CaravanVisionMinRadius` / `CaravanVisionMaxRadius` | 4 / 2 / 5 | 상단 시야 반경 = 최고 사격 ÷ 4, 2~5칸. |
| `CaravanRouteMaxTiles` | 5000 | 상단 경로 하나의 최대 타일 수. |
| `CaravanEdgeTicksMin` / `CaravanEdgeTicksMax` | 100 / 200000 | 칸 하나 이동 틱의 허용 범위(서버 검사). |
| `TransporterMaxTicks` | 600000 (10일) | 포드·셔틀·그래브십 비행 시간 상한. |
| `RideReleaseSeconds` | 600 | 그래브십 배 주인이 끊긴 채 이만큼 지나면 남의 승객을 주인에게 돌려준다(10~86400초). |

### 정착지·폐허

| 항목 | 기본값 | 뜻 |
|---|---|---|
| `SettlementFoundReservationSeconds` | 300 | 첫 정착 타일 예약 유지 시간(초). |
| `CooldownSettlementFoundSeconds` / `CooldownSettlementAbandonSeconds` / `CooldownSettlementRenameSeconds` | 60 / 60 / 10 | 정착·포기·이름 바꾸기 쿨다운(초, 0 = 없음). |
| `RuinsSiteDurationSeconds` | 86400 | 폐허가 남는 실제 시간(초). |
| `RuinDestroyRatio`, `RuinHpMinPercent`, `RuinHpMaxPercent` | 0.6, 1, 100 | 폐허로 바꿀 때 부수는 비율과 남는 체력 범위. |
| `RuinExpiryCheckSeconds` | 60 | 폐허 만료 검사 주기(초). |
| `SiteReservationMaxDays` / `SiteReservationMaxPerPlayer` | 30 / 50 | 퀘스트 사이트 예약의 만료(실제 일)와 한 사람당 개수. |
| `MetricsJumpWealthFactor` / `MetricsJumpMinWealthDelta` / `MetricsJumpPawnDelta` | 3.0 / 20000 / 5 | 정착지 재산·인원 급변을 감사 로그에 남길 기준(막지는 않는다). |

> 한 사람이 가질 수 있는 정착지 수(`MaxPlayerSettlements`)는 이 파일이 아니라 `server_game_settings.json`이나 게임 안 어드민 설정에서 정한다.

### 통신·디스코드 라디오

| 항목 | 기본값 | 뜻 |
|---|---|---|
| `CommsConsoleCooldownSeconds` | 60 | 통신 콘솔 메시지 쿨다운(초). |
| `CarrierPigeonMaxRangeTiles` / `CarrierPigeonCooldownSeconds` | 30 / 300 | 전서구 최대 거리(타일)와 쿨다운(초). |
| `DiscordGuildId` / `DiscordRadioChannelId` | 빈 값 | 라디오를 이을 디스코드 서버·채널 ID. 비면 라디오 봇을 쓰지 않는다. |
| `DiscordSetNickname` | false | 연결할 때 디스코드 닉네임을 게임 닉네임으로 맞춘다(봇에 닉네임 관리 권한 필요). |
| `RadioCooldownSeconds` / `RadioGlobalIntervalSeconds` | 60 / 10 | 사람별 라디오 쿨다운, 전체 송출 간격(초). |
| `DiscordBotToken` | 빈 값 | 봇 토큰. 설정 파일에 적지 말고 `discord_token.txt`나 `WE_DISCORD_TOKEN`을 쓴다(그쪽이 먼저다). |

### 거래·NPC·궤도 상인

| 항목 | 기본값 | 뜻 |
|---|---|---|
| `NpcStockRestockDays` | 30 | NPC 판매 목록 재보충 주기(월드 일). |
| `NpcStockLockSeconds` | 600 | NPC 거래 창 잠금 시간(초). 연장하지 않는다. |
| `NpcStockMaxItems` / `NpcStockMaxXmlChars` | 500 / 8000000 | 재고 항목 수와 재고 덩어리 크기 상한. |
| `OrbitalShipMeanDays` / `OrbitalShipMax` | 15 / 5 | 궤도 상인이 오는 평균 간격(월드 일)과 동시 최대 수. |
| `OrbitalShipMinStayTicks` / `OrbitalShipMaxStayTicks` / `OrbitalShipStayScale` | 5000 / 200000 / 3.0 | 궤도 상인이 머무는 시간 범위와 배율. |

### 성벽·도로

| 항목 | 기본값 | 뜻 |
|---|---|---|
| `WallStoneCost` / `GateStoneCost` | 200 / 150 | 성벽·성문 한 칸의 돌 값. |
| `WallBuildConst` / `GateBuildConst` / `WallDestroyConst` / `GateDestroyConst` | 75 / 75 / 150 / 75 | 깨어 있는 현실 분 = 상수 ÷ min(능력치 합, `WorkSkillCap`). 밤에는 멈춘다. |
| `WorkSkillCap` | 30 | 위 계산에 쓰는 능력치 합 상한. |
| `WallDemolishMinRealSeconds` / `WallDemolishRefund` / `WallMaxPerPlayer` | 60 / 0.5 / 50 | 성벽 철거 최소 시간, 돌려받는 비율, 한 사람당 개수. |
| `RoadKinds` | 흙길·흙도로·돌길·아스팔트 | 도로 종류별 재료·시간·속도 배율. JSON에 적으면 표 전체를 바꾼다(적지 않은 종류는 없어진다). |
| `RoadMaxPerPlayer` / `RoadDemolishMinRealSeconds` | 200 / 60 | 한 사람당 도로 수, 철거 최소 시간. |
| `RoadForbiddenBiomes` | "Ocean,Lake,SeaIce,IceSheet,GlacialPlain,Space" | 도로를 놓지 못하는 생물군계(쉼표 구분). |

### 세금

| 항목 | 기본값 | 뜻 |
|---|---|---|
| `TaxDefaultPeriodDays` | 60 (1년) | 세금 주기 기본값(월드 일). |
| `TaxMinPeriodDays` / `TaxMaxPeriodDays` | 5 / 300 | 주군이 정할 수 있는 주기 범위. |
| `TaxMaxWealthPercent` | 10.0 | 한 주기 금액 상한 = 봉신 전체 정착지 재산의 이 %. |
| `TaxOfflineOncePerAbsence` | true | 봉신이 오프라인인 동안 징수는 한 번만. |
| `TaxLockSeconds` / `TaxReopenSeconds` | 180 / 60 | 세금 창 잠금 시간, 다시 열기까지 시간(초). |
| `TaxSummaryMaxRows` | 2000 | 세금 요약 기록 행 상한. |

### 스냅샷

| 항목 | 기본값 | 뜻 |
|---|---|---|
| `SnapshotAutosaveIntervalSeconds` | 300 | 클라이언트 정본 스냅샷 자동 올리기 주기(초). |
| `SnapshotBackupCount` | 3 | 플레이어마다 남길 이전 스냅샷 수. |
| `SnapshotMaxCompressedBytes` / `SnapshotMaxRawBytes` / `SnapshotChunkBytes` | 64MB / 1GB / 256KB | 스냅샷 크기 상한과 조각 크기. |

---

## `server_game_settings.json`

월드를 처음 만들 때의 초기값이다. 이 파일은 없어도 된다. 첫 어드민이 게임 안 새 게임 화면에서 고르면 그 값이 이긴다. 월드가 잠긴(`Locked=True`) 뒤에는 이 파일의 시나리오·월드 값을 덮어쓰지 않고 경고만 찍는다.

| 항목 | 기본값 | 뜻 |
|---|---|---|
| `ScenarioDefName` / `StorytellerDefName` / `DifficultyDefName` | Crashlanded / Cassandra / Rough | 시나리오·이야기꾼·난이도. |
| `MaxPlayerSettlements` | 1 | 한 사람이 가질 수 있는 정착지 수(1~100). |
| `WorldSeed`, `WorldPlanetCoverage`, `WorldRainfall`, `WorldTemperature`, `WorldPopulation`, `WorldPollution` | 빈 값, 0.3, 3, 3, 3, 0.05 | 월드 생성 값(바닐라 행성 생성 화면과 같은 뜻). |
| `WorldFactionDefNames` | 빈 목록 | 월드에 둘 NPC 세력 Def 이름. |
| `RequiredModFingerprint` | 빈 값 | 값이 있을 때만 요구 모드 지문을 덮어쓴다. 보통 비워 두고 어드민 첫 접속이 배우게 둔다(`modfp`). |
| `ClimateCycleEnabled` | false | 기후 주기. |

