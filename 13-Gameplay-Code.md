# 13 · 게임플레이 코드 구조

Neon District 고유의 C++ 층이 어떻게 생겼고 왜 그렇게 짰는지 정리한 페이지입니다.
저장소의 `docs/neon_district_code.md`를 읽기 좋게 줄인 것으로, 세부는 그 문서를 봅니다.

기준 커밋: `99392ef` (2026-09-23)

---

## 출발점 — 템플릿을 상속으로 덮는다

게임플레이는 UE5 **First Person 템플릿의 Shooter 변형**에서 출발합니다. 템플릿 원본은 수정하지 않고
참고 자료로 남기며, Neon District 코드는 그것을 **상속으로 덮어쓰는 층**입니다.
템플릿을 건드린 곳은 딱 한 군데, `ShooterCharacter.h`의 `virtual` 두 단어뿐입니다 (`b2a77e4`).

```text
AGameModeBase
 └─ AShooterGameMode (템플릿, abstract)
     └─ ANeonDistrictGameMode        폰·컨트롤러·UI 지정, 시작 무기, 체크포인트 재시작

APlayerController
 └─ AShooterPlayerController (템플릿, abstract)
     └─ ANeonDistrictPlayerController   HUD 소유(목표·프롬프트·대화), 대화 중 입력 잠금

ACharacter
 └─ ACyberPunkProjectCharacter (템플릿)
     └─ AShooterCharacter (템플릿)
         └─ ANeonDistrictCharacter   리스폰 대신 재시작 요청, OnDied 방송, 상호작용

AActor
 └─ AShooterWeapon (템플릿, abstract)
     └─ ANeonDistrictWeapon (abstract)   스태틱 메시 총 + 소프트 참조 + BeginPlay 로드
         ├─ ANeonDistrictPistol           한 손 애님, 단발
         └─ ANeonDistrictRifle            두 손 애님, 연사 30발

AActor
 └─ ANeonDistrictMission (abstract)       상태, 분류, 진입 트리거, 등록부 등록, OnStateChanged
     └─ ANeonDistrictMainMission (abstract)  체크포인트, 사망 카운트, 구간 리셋, 랭크
         └─ AWarehouseMission                적 → 키 → 창고 → 아이템 → 복귀

UWorldSubsystem
 └─ UMissionRegistry                  받은 미션 목록. 분류(Main/Side)별 질의

UUserWidget                          전부 PlayerController 가 소유하고, 폰에 묶이는 것은 OnPossess 에서 재바인딩
 ├─ UInteractionPromptWidget          시선 대상의 프롬프트
 ├─ UMissionObjectiveWidget           현재 목표 문구 (분류 하나를 추적)
 ├─ UDialogueWidget                   대사 한 줄씩
 ├─ UHealthBarWidget                  OnDamaged(0~1) 구독
 └─ UCrosshairWidget                  OnAimingChanged(bool) 구독

구간 액터 (전부 DL_Mission 레이어 안, 등록부로 미션을 찾는다)
 ├─ AWarehousePickup                  키·데이터칩. 단계 조건과 다음 단계가 프로퍼티
 ├─ AWarehouseDoor                    키를 가진 뒤 열리는 문
 ├─ AWarehouseShutter                 아이템 획득 시 열리는 복귀 지름길
 ├─ APatrolRoute                      순찰 점 배열
 └─ BP_NeonDistrictEnemy              BP_ShooterNPC 자식 + UMissionEnemyComponent

AActor
 └─ AFixerNPC                         미션을 주는 NPC. 대사 테이블과 시작 행

IInteractable                         문·키·NPC가 할 약속
UInteractionComponent                 시선 앞 탐색, E키
UMissionEnemyComponent                미션 등록 + 경로 참조 + 순찰 진행
FStateTreeNextPatrolPointTask         StateTree 태스크 — 다음 순찰 지점
```

### 왜 템플릿에서 시작했나

`AShooterCharacter`에 사격·재장전·체력·피격·무기 장착·사망이 이미 들어 있습니다.
이 프로젝트의 목표는 퀘스트 흐름·레벨·최적화이지 FPS 기본기를 다시 짜는 것이 아닙니다.
**템플릿은 아레나 데스매치**이고 기획은 **선형 미션 슬라이스**라, 그 차이만 자식 클래스에서 고칩니다.

| 템플릿 | 기획 | 고친 곳 |
|---|---|---|
| 사망 후 5초 자동 리스폰, 맨손 | 체크포인트에서 재시작, 무기 유지 | `ANeonDistrictCharacter::Die`, `GameMode::SetPlayerDefaults` |
| 스포너가 적을 무한 리스폰 | 미션이 시작할 때 생성, 죽으면 리셋 | 적을 `DL_Mission` 레이어에 배치, `SetupSegment`가 레이어 재활성화 |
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
enum class EWarehouseStep { Fighting, KeyDropped, KeyAcquired, ItemAcquired };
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

## 미션을 찾는 통로 — 등록부

HUD·문·NPC가 "지금 미션"을 알아야 하는데, 게임모드는 미션을 모르는 채로 두고 싶었습니다.
`UMissionRegistry`(월드 서브시스템)가 그 통로입니다. **상태는 들지 않고 목록만** 듭니다 — 꺼낸 뒤 미션에게 물어봅니다.

```text
ANeonDistrictMission ──Register/Unregister──▶ UMissionRegistry (UWorldSubsystem)
        │                                          │ OnActiveMissionsChanged(미션, 등록여부)
        │ OnStateChanged(미션)                       ▼
        └────────────────────────────────▶ UMissionObjectiveWidget → "적을 처리하세요"
```

**등록 시점은 수락(`AcceptMission`)입니다.** 처음엔 미션 시작(트리거 진입)에 뒀는데, 그러면 `Accepted` 상태의
"건물에 진입하세요"를 HUD가 영영 못 봅니다. 등록부의 의미를 "진행 중"이 아니라 **"받은 미션"** 으로 잡았습니다.

**분류는 속성으로.** `EMissionCategory { Main, Side }` 를 미션의 프로퍼티로 두고 등록부는 분류별로 질의합니다.
메인용·사이드용 등록부를 따로 만들지 않은 이유는, 둘이 같은 종류의 물건이고 다른 건 속성 하나뿐이라
세 번째 분류가 생겨도 enum 값 하나로 끝나기 때문입니다. 대신 **행동**(체크포인트·사망 카운트·구간 리셋)은
`ANeonDistrictMainMission`으로 내려 사이드 미션이 메인의 체크포인트를 덮어쓸 수 없게 계층으로 분리했습니다.

**주입과 조회의 기준.** 프롬프트 위젯은 컴포넌트를 `BindToComponent`로 **주입**받고, 목표 위젯은 등록부를
`GetSubsystem`으로 **직접 조회**합니다. 선택지가 있으면 주입(컴포넌트는 폰마다 하나), 유일하면 조회(등록부는 월드에 하나).
전역으로 하나인 것을 주입하는 건 확장성이 아니라 형식입니다.

---

## 구간 리셋 — 데이터 레이어 재활성화

죽으면 구간 안의 것(적·키·문·칩·셔터)이 처음 상태로 돌아가야 합니다. 되돌릴 대상마다 리셋 코드를 쓰는 대신
전부 런타임 데이터 레이어 `DL_Mission`에 넣고 **레이어를 내렸다 올려** 디스크 저장 상태로 다시 읽게 했습니다.
초기 상태를 `Unloaded`로 두면 "수락 전엔 적이 없다"도 코드 없이 충족됩니다.

문제는 "내렸다 올리기"가 생각보다 두 단계였다는 점입니다.

1. `SetDataLayerRuntimeState(Unloaded)`는 셀 스트리밍 레벨에 **플래그만** 켭니다. 같은 프레임에 `Activated`가 오면 플래그만 도로 뒤집힙니다.
2. 내려간 레벨이 GC 전이면 엔진이 **그 레벨을 그대로 재사용**합니다. 일반 레벨 스트리밍은 스트림 아웃 뒤 GC를 강제하지만,
   **World Partition은 셀이 많아 히치를 피하려고 그 강제 GC를 끕니다.** 그래서 기본 GC 주기(약 60초) 안에 올리면 밀린 상자가 밀린 자리 그대로 돌아왔습니다.

해결: 내리기 전에 레이어 셀의 레벨 패키지 이름을 기억해 두고, 타이머로 ① 셀이 월드에서 빠졌는지 → ② 그 패키지가 메모리에서 사라졌는지를
순서대로 확인합니다. ②가 아직이면 `ForceGarbageCollection(true)`로 다음 틱 GC를 요청하고 다시 기다립니다.
**World Partition이 끈 GC를 이 레이어에 한해 대신 거는 셈**이고, 전체 리셋에 약 0.2초 — 부활 대기 2초 안에 끝납니다.

> 전역 콘솔 변수로 레벨 재사용을 끄는 방법도 있지만, GC 전까지 셀이 안 올라와 최대 60초 빈 구간이 생기고
> 모든 셀의 스트리밍 성능에 영향을 줍니다. 미션 하나 때문에 전역을 바꿀 일이 아닙니다.

원인을 찾은 방법은 **혼자 도는 임시 테스트**였습니다. `-NDSegmentTest` 인자로 실행하면 타이머가 레이어를 올리고,
테스트 상자를 밀고, 구간을 리셋하고, 0.05초마다 상태를 로그로 찍습니다. 재활성화 전후 **액터 이름이 같다**는 것이
"새로 만든 게 아니라 같은 객체"라는 증거였고, 거기서 엔진의 재사용 코드를 찾아 들어갔습니다.

---

## NPC 대화 — 데이터가 정하는 분기

```text
E → AFixerNPC::Interact
      PickStartRow()                미션 상태로 시작 행 선택
      PC->StartDialogue(테이블, 행)  위젯 열고 이동·시점·무기 입력 잠금
E → 다음 줄 → 줄의 Effect 적용 → 마지막 줄을 넘기면 닫힘, 입력 복구
```

| 미션 상태 | `CanComplete()` | 시작 행 | 줄 끝 Effect |
|---|---|---|---|
| `NotAccepted` | — | `Intro_1` → … | `AcceptMission` |
| `Accepted` / `InProgress` | false | `InProgress_1` | — |
| `InProgress` | **true** (`ItemAcquired`) | `Return_1` → … | `CompleteMission` |
| `Completed` | — | `Completed_1` | — |

**분기는 두 층입니다.** 1층은 미션 공통 상태(`EMissionState`)라 `switch`로 직접 봅니다.
2층 "아이템을 들고 왔나"는 창고 미션의 세부 단계지만 NPC는 그걸 모릅니다 — 미션에 `virtual bool CanComplete()`를 두고
자식이 답합니다. 다른 미션이 와도 NPC 코드는 그대로입니다.

**`CanComplete()`는 두 곳에서 쓰입니다** — 대사 선택과 `CompleteMission()`의 가드. 같은 함수라 둘이 어긋날 수 없고,
데이터 테이블에 Effect를 잘못 넣어도 조기 완료가 일어나지 않습니다.

**위젯은 미션을 모릅니다.** 줄의 Effect를 델리게이트로 던지고 적용은 NPC가 합니다.
**시작 행만 코드가 고르고** 나머지는 테이블의 `NextRow`가 잇습니다 — 행마다 "어느 상태에서 보이나" 조건을 다는 원안은
위젯이 미션 상태를 알아야 해서 버렸습니다.

**대화 중 입력 잠금.** 이동·시점은 `SetIgnoreMoveInput`/`SetIgnoreLookInput`, 사격·무기 전환은 **매핑 컨텍스트를 빼서** 막습니다
(`IMC_Weapons` 제거 → 대화 끝나면 복구). Enhanced Input이 원래 이렇게 쓰라고 만든 방법이고 템플릿을 안 건드립니다.
단, 컨텍스트를 빼도 **이미 눌린 자동사격에는 `Completed`가 오지 않아** 대화 시작 순간 `DoStopFiring()`을 직접 부릅니다.
E는 `IMC_Default`에 있어 계속 들어오고, 캐릭터가 "대화 중인가"로 분기해 상호작용 대신 다음 줄로 보냅니다.

---

## 창고 콘텐츠 — 전부 등록부로 미션을 찾는다

| 액터 | 하는 일 |
|---|---|
| `AWarehousePickup` | 프롬프트·주울 수 있는 단계·다음 단계가 전부 프로퍼티. 같은 클래스의 인스턴스 둘이 **키**와 **데이터칩**이 된다 |
| `AWarehouseDoor` | 빈 경첩 컴포넌트가 루트, 문짝 메시를 옆으로 밀어 두어 액터 위치가 곧 회전축. `Step >= KeyAcquired`면 열린다 |
| `AWarehouseShutter` | 상호작용이 아니라 **구독자**. 미션의 `OnStateChanged`를 받아 `ItemAcquired`에 위로 열린다 |

셋 다 `DL_Mission` 안에 있고 미션은 레이어 밖입니다. 스트리밍되는 셀의 액터가 레이어 밖 액터를 직접 참조하면
로드 순서가 문제가 되므로, **레벨 참조 대신 등록부에서 미션을 찾습니다** (`AWarehouseMission::FindActive`).
레벨 참조가 없으니 레이어를 내렸다 올려도 끊어질 것이 없습니다.

**문의 "잠겨 있다"는 프롬프트에 씁니다.** `CanInteract`가 false면 E가 조용히 무시되는데,
왜 안 되는지를 프롬프트가 알려주면 플레이어가 키를 찾으러 갑니다 — 인터페이스가 프롬프트와 가능 여부를 따로 둔 이유입니다.

---

## 적 — NavMesh, 생성, 순찰

### World Partition에서 NavMesh가 되는가 (9/21)

3주차 최대 위험이라 적을 붙이기 전에 확인했습니다. **결과는 통과** — 템플릿 NPC를 플레이어와 다른 셀에 놓고 플레이하니 걸어와서 교전했습니다.
중간에 두 가지를 알게 됐습니다.

- **에디터의 Build Paths는 "로드된 리전"만 굽습니다.** WP 에디터에서 액터는 로드한 리전에만 존재하므로 안 로드된 셀의 바닥은 구울 수 없습니다.
  리전을 하나도 로드하지 않은 채 눌러서 `build time: 0.00s`였고, P 키에도 아무것도 안 떴습니다.
  플레이 구역 전체를 Load Region 한 뒤 다시 구우니 됐습니다. 재현성 있는 방법은 `WorldPartitionNavigationDataBuilder` 커맨드릿입니다.
- **`NavDataChunkActor`는 안 생깁니다.** 5.8에서는 WP 레벨이라도 기본이 "항상 로드되는 `RecastNavMesh` 액터 하나에 타일 전부 저장"이고
  셀 단위 청크 분할은 옵션입니다. 150×150m에 13KB면 쪼갤 이유가 없고, 쪼개면 경로가 셀 경계를 넘을 때 목적지 셀이 안 올라와 있는 위험만 얻습니다.
  **기능을 안 쓴 것도 판단입니다.**

### 적 생성 — 스포너 없이

템플릿 스포너는 데스매치용 무한 리스폰입니다. 우리 미션은 개수가 고정이고 죽으면 처음 상태로 돌아가야 하므로
**레벨에 직접 배치 + 레이어 리셋**이 맞습니다. 레이어가 올라오면 각 적의 `UMissionEnemyComponent`가
`BeginPlay`에서 미션에 자기를 등록합니다 — **미션은 적이 몇 명인지 미리 모릅니다.** 등록된 수가 곧 그 구간의 적 수라,
적을 더 놓거나 빼도 코드가 안 바뀝니다. 마지막 적이 죽으면 그 자리(템플릿이 붙이는 `Dead` 태그로 찾음)에 키를 스폰하고 다음 단계로 넘어갑니다.

키만 런타임 스폰이라 레이어 밖이고, 그래서 **미션이 직접 챙깁니다** — 구간을 되돌릴 때 같이 파괴합니다.

### 상태 전환은 템플릿이 이미 한다

로드맵엔 Patrol → Investigate → Chase → Combat 네 상태로 적었지만, 실제 트리는 **세 상태 + 전역 감지 태스크**입니다.
"Chase"는 별도 상태가 아니라 Attack 안에서 사격 위치를 EQS로 고르고 거기로 걷는 것이 곧 추격입니다 — 걷는 동안에도 병렬로 쏩니다.
따로 나누면 오히려 "쫓는 동안은 안 쏨"이 됩니다.

전환은 전역 `Sense Enemies` 태스크가 자극의 종류에 따라 세 델리게이트 중 하나를 방송해서 일어납니다:
**직접 봄**(정면 콘 안 + 트레이스 무차단) → Attack, **부분 감지**(콘 밖·가려짐·소리) → Investigate, **Max Age 경과** → Patrol 복귀.
부분 감지는 강도가 시간에 따라 감쇠한 이전 자극보다 클 때만 새 조사를 시작합니다 — 발소리마다 반응하지 않게 하는 장치입니다.

### 순찰 — 우리가 바꾼 유일한 칸

```text
Search for Enemy
 ├ Find Roam Location     Next Patrol Point → Parameters.TargetMovement_Location
 ├ Move to Roam Location  Move To ← 같은 파라미터
 └ Idle at Roam Location  Delay 2±1 → 반복
```

템플릿은 세 상태가 **트리 파라미터**로 값을 주고받습니다. 그래서 우리 태스크도 값을 "내놓는" 게 아니라
EQS 태스크와 같은 형식으로 그 파라미터에 **씁니다**(`TStateTreePropertyRef<FVector>`). 트리 구조를 손대지 않고 태스크 한 줄만 갈아 끼웁니다.

**순찰 진행은 태스크가 아니라 컴포넌트가 기억합니다.** StateTree 태스크의 인스턴스 데이터는 상태에 들어올 때마다 새로 만들어져서,
처음엔 매번 같은 지점만 골랐습니다. "다음이 어디냐"는 적 자신의 기억이라 컴포넌트에 둡니다 — 죽어서 재생성되면 함께 초기화되니 레이어 리셋과 맞아떨어집니다.
경로 액터는 상태가 없어서 적 여럿이 한 경로를 다른 위치·방향에서 돌 수 있고, 첫 진입은 가장 가까운 점부터라 한 점에 몰리지 않습니다.

**템플릿 자산은 하나도 수정하지 않았습니다.** 트리는 복제본, AI 컨트롤러와 적은 Child Blueprint입니다.
C++ 서브클래스로 재부모하는 길은 막혔습니다 — 템플릿 트리가 `BP_ShooterNPC_C`의 블루프린트 속성에 직접 바인딩돼 있어
그 클래스의 자식이 아니면 런타임에 단언으로 죽습니다. 그래서 등록·경로 로직을 **컴포넌트**로 옮겼습니다.

---

## HUD — 컨트롤러가 소유하고 폰을 구독한다

9/29 기준 화면에 있는 것은 위젯 열 개입니다 — 목표 문구, 상호작용 프롬프트, 대화창, 체력 바, 크로스헤어,
탄약, 피격 비네트, 사망 화면, 미션 완료 창, 획득 알림. **템플릿 HUD는 전부 내렸습니다** (아래).

열 개를 만들면서 드러난 것은 **위젯마다 구독 대상이 다르고, 그에 따라 배선이 두 갈래로 갈린다**는 점입니다.

| 구독 대상 | 위젯 | 누가 연결하나 |
|---|---|---|
| **폰** | 체력 바, 크로스헤어, 탄약, 피격 비네트, 사망 화면 | 컨트롤러가 `BeginPlay`와 `OnPossess`에서 `BindToCharacter()` |
| **월드** (등록부·알림 서브시스템) | 목표 문구, 미션 완료 창, 획득 알림 | 위젯이 `NativeConstruct`에서 스스로 조회·구독 |
| **폰의 컴포넌트** | 상호작용 프롬프트 | 컨트롤러가 폰에서 컴포넌트를 찾아 `BindToComponent()` |

```text
ANeonDistrictPlayerController
  BeginPlay    위젯 생성 + AddToPlayerScreen(층) + 폰에 묶이는 것은 즉시 바인딩
  OnPossess    폰에 묶이는 위젯을 새 폰으로 재바인딩
  대화 중       크로스헤어 숨김, 이동·시점·무기 입력 잠금

AShooterCharacter::OnDamaged(float)           → UHealthBarWidget, UHitFeedbackWidget  (템플릿 · 다이나믹)
AShooterCharacter::OnBulletCountUpdated(…)    → UAmmoCounterWidget                    (템플릿 · 다이나믹)
ANeonDistrictCharacter::OnAimingChanged(bool) → UCrosshairWidget                      (우리 것 · 일반 멀티캐스트)
ANeonDistrictCharacter::OnDied(…)             → UDeathScreenWidget                    (우리 것 · 일반 멀티캐스트)
UMissionRegistry::OnActiveMissionsChanged(…)  → UMissionObjectiveWidget, UMissionCompleteWidget
UNotificationSubsystem::OnNotification(…)     → UNotificationWidget
```

**폰에 붙는 쪽에만 배선이 필요한 이유는 부활입니다.** 위젯이 든 약한 포인터는 폰이 죽으면 스스로 `nullptr`이 되지만
**새 폰을 아무도 알려주지 않습니다.** 월드에 붙는 쪽은 등록부와 알림 서브시스템이 월드에 하나뿐이라
위젯이 직접 조회하면 끝이고, 컨트롤러는 만들어 올리기만 합니다 — "선택지가 있으면 주입, 유일하면 조회"가 그대로 나뉜 자리입니다.

화면의 층은 `AddToPlayerScreen(ZOrder)`로 명시합니다. 생성 순서에 기대면 위젯 하나를 끼워 넣을 때마다 순서가 어긋납니다.
비네트가 `-1`(체력·탄약을 덮으면 정작 볼 것을 가립니다), 평상시 HUD가 `0`, 획득 알림 `5`, 사망 화면 `10`, 미션 완료 창 `20`입니다.

**왜 컨트롤러가 소유하나.** 폰은 죽고 컨트롤러는 남습니다. 캐릭터가 위젯을 만들면 죽을 때마다 새로 생겨 쌓이고,
무엇보다 **부활한 폰은 빙의 전에 `BeginPlay`가 끝나** 위젯을 만드는 조건 자체가 거짓이 됩니다 (8-7).
폰에 묶는 위젯은 항상 두 곳에서 바인딩합니다 — `BeginPlay`(이미 폰이 있으면)와 `OnPossess`(폰이 바뀔 때).

**같은 프로젝트에 델리게이트 두 종류가 있는 이유.** 체력 바가 구독하는 `OnDamaged`는 템플릿 것이라
블루프린트용 다이나믹 델리게이트(`AddDynamic` + `UFUNCTION()` 핸들러)입니다. 크로스헤어가 구독하는 `OnAimingChanged`는
우리가 만든 것이고 블루프린트에 노출할 이유가 없어 일반 멀티캐스트(`AddUObject` / `RemoveAll`)로 뒀습니다.

**위젯은 값 하나만 받습니다.** 체력 바는 비율 0~1만 받아 `MaxHP`를 모르고, 크로스헤어는 `bool` 하나만 받아
무기도 카메라도 FOV도 모릅니다. 밸런스를 바꿔도 UI를 안 건드립니다.

### 조준 (ADS)

우클릭을 누르면 1인칭 카메라의 시야각이 `AimFOV`로, 놓으면 원래대로 — `Tick`에서 `FInterpTo`, 목표에 닿으면 빠집니다.
원래 시야각은 상수로 박지 않고 `BeginPlay`에서 읽습니다. 죽으면 조준을 해제해 상태가 부활 후로 새지 않게 합니다.

총을 눈앞으로 당기는 진짜 ADS는 1인칭 조준 포즈 애니메이션이 필요해 아트 작업입니다.
FOV 축소만으로 "조준 중"이 전달되고, 애님이 생기면 `bIsAiming`을 애님BP에 노출하면 됩니다.

입력은 **새 `IMC_NeonDistrict`** 에 모읍니다. `IMC_Weapons`는 `Content/Variant_Shooter/`의 템플릿 에셋이라 건드리지 않고,
대화 중 차단은 컨트롤러의 `DialogueBlockedContexts` 배열에 한 줄 추가로 끝납니다.

### 대화 중 입력

이동·시점은 `SetIgnoreMoveInput` / `SetIgnoreLookInput`, 사격·무기 전환·조준은 **매핑 컨텍스트를 빼서** 막습니다.
컨텍스트를 빼도 **이미 눌린 자동사격에는 `Completed`가 오지 않으므로** 대화 시작 순간 `DoStopFiring()`도 직접 부릅니다.

넘기기는 E와 좌클릭 둘 다입니다. 좌클릭은 `IMC_Weapons`가 빠진 자리에 **대화 전용 `IMC_Dialogue`** 를 넣어 받습니다.
E는 그 컨텍스트에 넣지 않았습니다 — `IMC_Default`의 상호작용 키와 둘 다 발동해 한 번에 두 줄이 넘어갑니다.

### 템플릿 HUD를 고치지 않고 내린 이유

템플릿은 팀 스코어 UI(게임모드)와 탄약 카운터(컨트롤러)를 올렸고, 탄약 위젯 안에는 **옛 조준점**이 들어 있어 우리 것과 겹쳐 보였습니다.
위젯을 편집하거나 복제하는 대신 아예 올리지 않는 쪽을 택했습니다 — 어차피 전부 사이버펑크 톤으로 다시 만들 것이라
템플릿 위젯을 손보는 일은 두 번 하는 셈입니다.

- 게임모드는 `AShooterGameMode::BeginPlay`를 건너뛰고 `AGameModeBase::BeginPlay`를 직접 부릅니다.
  `ShooterUIClass`를 비우는 것만으로는 부족했습니다 — `CreateWidget`이 결과를 검사하기 **전에** null 클래스 에러를 찍습니다.
  건너뛴 나머지는 추가 로컬 플레이어 생성 루프뿐이고 이 슬라이스는 싱글입니다.
- 컨트롤러는 `Super::SetupInputComponent()` 직후 탄약 위젯을 `RemoveFromParent()` 하고 포인터를 비웁니다.
  클래스를 비우지 않고 위젯만 내리는 것도 같은 경고 때문이고, 포인터를 비워야 템플릿의 HUD 갱신 핸들러가 자기 가드에 걸립니다.

대가로 **탄약 표시와 피격 효과를 우리 것으로 다시 만들어야** 합니다. 둘 다 템플릿이 값을 방송하므로 구독만 하면 됩니다.

### 대화 카메라 — 각도의 주인은 NPC

"어떤 각도로 이 사람과 대화하나"는 대화 상대마다 다릅니다. 미션이 들면 한 미션에 NPC가 둘일 때 각도가 하나뿐이고,
플레이어가 들면 어디서 말을 걸지 모릅니다. **NPC가 카메라 컴포넌트를 들고**, 대화를 열 때 자기 자신을 view target으로 넘깁니다.
`SetViewTargetWithBlend`가 액터를 받고 그 액터의 카메라 컴포넌트를 쓰므로 카메라를 따로 꺼낼 필요가 없습니다.
`ViewTarget`이 없으면 화면을 바꾸지 않아, 카메라 연출이 없는 NPC도 그대로 동작합니다.

여기서 시점 입력 잠금이 전제가 됩니다 — 안 잠그면 카메라가 NPC를 비추는 동안 마우스가 폰을 계속 돌려
복귀했을 때 엉뚱한 방향을 봅니다.

### 값이 줄었을 때만 — 같은 방송, 다른 해석

템플릿 `OnDamaged(LifePercent)`는 피격뿐 아니라 **스폰·부활 때도 `1.0`으로 방송합니다.**
체력 바에는 맞는 값이지만(가득 찬 바를 그려야 하므로) 피격 비네트에는 틀립니다 — 부활하자마자 화면이 번쩍입니다.

직전 값을 기억해 **줄었을 때만** 반응하게 했습니다. 방송하는 쪽은 "체력이 이 값이다"만 말하고
**"맞았다"는 판단은 구독하는 쪽이 합니다.** 방송에 `bWasDamaged` 같은 플래그를 더하면 체력 바까지 그것을 알게 되고,
구독자가 늘 때마다 플래그가 늘어납니다.

### 화면을 걷는 신호는 타이머가 아니라 빙의

사망 화면은 죽은 뒤 재시작까지의 2초(`RestartDelay`)를 덮습니다. 언제 걷을지가 유일한 설계 지점이었습니다.
타이머를 하나 더 두면 `RestartDelay`를 바꿀 때 둘을 같이 고쳐야 하고, 어긋나면 화면이 먼저 걷히거나 늦게까지 남습니다.

그래서 **새 폰을 받는 것**을 신호로 삼았습니다. `BindToCharacter()`에 화면을 접는 한 줄을 넣으면
위에서 본 `OnPossess` 배선이 그대로 "재시작이 끝났다"가 됩니다 — 배선 하나가 두 가지 일을 합니다.
연출 길이는 C++이 `RestartDelay`를 UMG로 넘겨 재생 속도로 맞추므로, 값을 3초로 바꿔도 UMG는 손대지 않습니다.

### 완료 신호는 등록부에서 받는다

`CompleteMission()`은 `State = Completed` → `NotifyStateChanged()` → `Registry->Unregister(this)` 순으로 움직입니다.
그래서 등록부의 "미션이 빠졌다" 방송을 완료 신호로 쓸 수 있고, 그 시점에 상태는 이미 `Completed`입니다.
완료 창이 미션 액터를 따로 찾아 들고 있을 필요가 없습니다.

빠짐과 `Completed` 상태를 **둘 다** 확인합니다. 지금은 완료 말고 등록부에서 빠질 길이 없지만
"포기"나 "실패"가 생기면 같은 방송이 오고, 조건 하나로 버티면 그때 완료 창이 잘못 뜹니다.
랭크와 사망 횟수는 메인 미션에만 있으므로 캐스팅으로 메인만 거릅니다 — 위젯이 미션 계층의 경계를 그대로 따릅니다.

### 알림 통로 — 보내는 쪽이 받는 쪽을 모르게

획득 알림에서 픽업이 HUD를 직접 부르면 창고 열쇠가 위젯 클래스를 알아야 합니다.
문·셔터·미션 단계도 한 줄씩 띄우고 싶어지면 그때마다 HUD에 배선이 생깁니다.

등록부와 같은 모양으로 `UNotificationSubsystem`을 하나 뒀습니다. 픽업은 한 줄로 문장을 흘리고 받는 쪽이 누구인지 모릅니다.
문장 자체는 픽업이 `UPROPERTY`로 들고 있어 에디터에서 바꿀 수 있고, 통로는 `FText`를 그냥 나릅니다 — C++은 무엇을 주웠는지 모릅니다.

---

## 디버그 콘솔 명령

레벨 액터에는 `UFUNCTION(Exec)`가 통하지 않아(콘솔은 정해진 객체만 뒤집니다)
`FAutoConsoleCommandWithWorld`로 등록합니다. 전부 `#if !UE_BUILD_SHIPPING` 안에 있습니다.

| 명령 | 위치 | 하는 일 |
|---|---|---|
| `NDKill` | 캐릭터 (Pawn은 Exec 가능) | 즉사 |
| `ND.AcceptMission` | 미션 | 배치된 미션 수락 |
| `ND.SetMissionStep <0-3>` | 창고 미션 | 세부 단계 강제 전환 (0 Fighting / 1 KeyDropped / 2 KeyAcquired / 3 ItemAcquired) |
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
