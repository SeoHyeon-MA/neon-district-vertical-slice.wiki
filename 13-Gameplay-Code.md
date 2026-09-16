# 13 · 게임플레이 코드 구조

Neon District 고유의 C++ 층이 어떻게 생겼고 왜 그렇게 짰는지 정리한 페이지입니다.
저장소의 `docs/neon_district_code.md`를 읽기 좋게 줄인 것으로, 세부는 그 문서를 봅니다.

기준 커밋: `3264eb1` (2026-09-16)

---

## 출발점 — 템플릿을 상속으로 덮는다

게임플레이는 UE5 **First Person 템플릿의 Shooter 변형**에서 출발합니다. 템플릿 원본은 수정하지 않고
참고 자료로 남기며, Neon District 코드는 그것을 **상속으로 덮어쓰는 층**입니다.
템플릿을 건드린 곳은 딱 한 군데, `ShooterCharacter.h`의 `virtual` 두 단어뿐입니다 (`b2a77e4`).

```text
AGameModeBase
 └─ AShooterGameMode (템플릿, abstract)
     └─ ANeonDistrictGameMode        폰·컨트롤러·UI 지정, 시작 무기, 체크포인트 재시작

ACharacter
 └─ ACyberPunkProjectCharacter (템플릿)
     └─ AShooterCharacter (템플릿)
         └─ ANeonDistrictCharacter   리스폰 대신 재시작 요청, OnDied 방송, 상호작용
             └─ BP_NeonDistrictCharacter   메시·애님·입력 (BP_ShooterCharacter 복제 후 부모 변경)

AActor
 └─ AShooterWeapon (템플릿, abstract)
     └─ ANeonDistrictWeapon (abstract)   스태틱 메시 총 + 소프트 참조 + BeginPlay 로드
         ├─ ANeonDistrictPistol           한 손 애님, 단발
         └─ ANeonDistrictRifle            두 손 애님, 연사 30발

AActor
 └─ ANeonDistrictMission (abstract)   진입 트리거, 상태 머신, 사망 카운트, 재시도 루프, 랭크
     └─ AWarehouseMission               적 → 창고 키 → 아이템 → 복귀

IInteractable                          문·키·창고·NPC가 할 약속
UInteractionComponent                  시선 앞 탐색, E키
UInteractionPromptWidget               프롬프트 표시
```

### 왜 템플릿에서 시작했나

`AShooterCharacter`에 사격·재장전·체력·피격·무기 장착·사망이 이미 들어 있습니다.
이 프로젝트의 목표는 퀘스트 흐름·레벨·최적화이지 FPS 기본기를 다시 짜는 것이 아닙니다.
**템플릿은 아레나 데스매치**이고 기획은 **선형 미션 슬라이스**라, 그 차이만 자식 클래스에서 고칩니다.

| 템플릿 | 기획 | 고친 곳 |
|---|---|---|
| 사망 후 5초 자동 리스폰, 맨손 | 체크포인트에서 재시작, 무기 유지 | `ANeonDistrictCharacter::Die`, `GameMode::SetPlayerDefaults` |
| 스포너가 적을 무한 리스폰 | 미션이 시작할 때 생성, 죽으면 리셋 | (3주차 예정) `AWarehouseMission::SetupSegment` |
| 팀 스코어 | 미션 상태와 사망 횟수 → 랭크 | `ANeonDistrictMission` |

---

## 게임모드 — 규칙만, 미션은 모른다

| 함수 | 역할 | 왜 여기인가 |
|---|---|---|
| `InitGame` | 폰·컨트롤러·UI 클래스 로드 | 생성자에서 블루프린트를 로드하면 애님 시스템이 깨진다 ([[함정|11-Pitfalls]]). 플레이어 스폰 전이라 늦지 않다 |
| `SetPlayerDefaults` | 스폰마다 무기 지급 → `OnPlayerPawnReady` 방송 | `HandleStartingNewPlayer`는 첫 접속에만 불려 부활 시 맨손이 된다 |
| `RestartPlayer` | 체크포인트가 있으면 그쪽으로 | 폰이 필요한 모든 순간에 불린다 |
| `SetCheckpoint` | 재시작 지점 갱신 | 미션이 부른다 |

한때 게임모드가 `ActiveMission` 포인터를 들고 죽을 때마다 물어봤는데, 델리게이트로 뒤집어서
**게임모드는 사실만 방송하고 판단하지 않는** 형태가 됐습니다.

---

## 무기 — 로직은 상속, 데이터는 자식이 채운다

가져온 총 모델이 스태틱 메시라 템플릿의 스켈레탈 슬롯에 들어가지 않았습니다.
`ANeonDistrictWeapon`이 `UStaticMeshComponent`를 하나 더 만들어 1인칭 메시의 자식으로 붙이고,
캐릭터가 1인칭 메시를 손 소켓에 붙일 때 같이 따라갑니다.

C++ 자식은 형제 블루프린트의 데이터를 물려받지 않으므로, 투사체·애님·메시·오프셋을 직접 채워야 합니다.
부모는 **소프트 참조**(`TSoftObjectPtr`, `TSoftClassPtr`)로 자리만 두고 `BeginPlay`에서 로드하며,
자식 생성자는 경로만 대입합니다. 소프트 참조 대입은 아무것도 로드하지 않아 생성자에서 안전합니다.

총 종류에 따라 손 자세가 바뀌는 것은 새로 만든 게 없습니다 — 템플릿이 "무기가 지정한 애님으로
캐릭터가 갈아낀다"는 구조라, 자식이 값만 다르게 채우면 됩니다.

---

## 사망 → 미션 재시도 — 델리게이트

```text
StartMission()
  체크포인트 = RestartPoint
  GameMode->OnPlayerPawnReady 구독      ← 새 폰마다 BindToPlayer
  BindToPlayer(폰)                      ← 폰->OnDied 구독
  SetupSegment()

사망 → Character::Die()
  OnDied.Broadcast → Mission::HandlePlayerDied()   DeathCount++ → SetupSegment()
  템플릿 리스폰 취소 → 지연 후 파괴 → GameMode->RestartPlayer()
  → 체크포인트 스폰 → SetPlayerDefaults → OnPlayerPawnReady → 새 폰에 재구독
```

**재구독이 핵심입니다.** 죽으면 폰이 파괴되고 그 폰의 구독도 함께 사라집니다.
게임모드가 "새 폰 준비됐다"를 방송하고 미션이 다시 구독하지 않으면 두 번째 죽음부터 조용해집니다.

**`SetupSegment()`는 시작과 재시도가 같이 씁니다.** 적 정리·생성이 여기 들어가면
"죽으면 구간이 처음 상태로 돌아간다"가 코드 한 곳으로 보장됩니다.

### 상태는 두 층으로

```cpp
// 부모 — 모든 미션이 공유
enum class EMissionState { NotAccepted, Accepted, InProgress, Completed };

// 자식 — 이 미션만의 세부
enum class EWarehouseStep { Fighting, KeyDropped, ItemAcquired, Returning };
```

`InProgress`에 머무는 동안 트리거를 드나들어도 무시됩니다. 미션은 **한 번 시작되면 완료까지 진행 중**이고,
사망은 `DeathCount`로만 셉니다 (0회 S / 1회 A / 2회 B / 3회↑ C).

HUD·창고 문·NPC는 열거형 값을 직접 보지 않고 `GetObjectiveText()` 같은 질의만 씁니다.
**공통/세부 분리 + 소비자는 질의만** — 둘 다 있어야 두 번째 미션을 만들 때 부모와 소비자를 손대지 않게 됩니다.
두 번째 미션은 계획에 없습니다. 만들 수 있는 구조라는 것만 보이면 됩니다.

---

## 상호작용 — 인터페이스 하나로

```text
[매 틱]  UInteractionComponent   카메라 앞 200cm 트레이스 → IInteractable 인가 → 바뀔 때만 방송
         UInteractionPromptWidget  방송 구독 → GetInteractionPrompt() 표시 / 숨김
[E 키]   IA_Interact → TryInteract() → CanInteract() → Interact()
```

문·키·창고·NPC는 서로 다른 클래스지만 플레이어에게는 똑같이 "E를 누르는 것"입니다.
컴포넌트는 구체 클래스를 하나도 모르고, **문구는 대상이 제공**하므로 새 상호작용물을 추가해도 위젯 코드는 그대로입니다.
`AInteractableTest`가 최소 예시이며, `IInteractable`만 구현하면 프롬프트와 E키가 자동으로 붙습니다.

---

## 디버그 콘솔 명령

레벨 액터에는 `UFUNCTION(Exec)`가 통하지 않아(콘솔은 정해진 객체만 뒤집니다)
`FAutoConsoleCommandWithWorld`로 등록합니다. 전부 `#if !UE_BUILD_SHIPPING` 안에 있습니다.

| 명령 | 위치 | 하는 일 |
|---|---|---|
| `NDKill` | 캐릭터 (Pawn은 Exec 가능) | 즉사 |
| `ND.AcceptMission` | 미션 | 배치된 미션 수락 |
| `ND.SetMissionStep <0-3>` | 창고 미션 | 세부 단계 강제 전환 |
| `ND.MissionStatus` | 창고 미션 | 상태·단계·사망 횟수 출력 |

---

## 코딩 규약 — 헤더 배치 순서

Epic 템플릿 헤더의 순서를 따릅니다. **데이터 → 생성 → 엔진이 부르는 것 → 남이 부르는 것 → 내부.**

| 구역 | 접근 | 들어가는 것 |
|---|---|---|
| ① 컴포넌트 | private | `CreateDefaultSubobject`로 만드는 것 |
| ② 설정값 | protected | `EditAnywhere` / `EditDefaultsOnly` |
| ③ 런타임 상태 | protected | `VisibleInstanceOnly`, UPROPERTY 없음 |
| ④ 생성자 | public | |
| ⑤ 델리게이트 | public | 남이 구독하는 것 |
| ⑥ 엔진 오버라이드 | protected | `BeginPlay`, `Tick` … |
| ⑦ 인터페이스 구현 | public | `//~ Begin` ~ `//~ End` |
| ⑧ 공개 API | public | 질의 → 명령 순 |
| ⑨ 자식 확장점 | protected | 우리가 만든 `virtual` |
| ⑩ 내부 구현 | protected / private | 핸들러, 헬퍼 |

public인가 protected인가는 하나만 묻습니다 — *이 클래스 밖에서 부를 일이 있나?*
