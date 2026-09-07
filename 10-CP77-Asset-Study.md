# 10 · CP2077 환경 에셋 학습

상용 게임의 환경 에셋이 **재질을 어떻게 구성하는지** 분석하고, 같은 구조를 Unreal에서 재현해 보는
학습 기록입니다. 목적은 모작을 통해 멀티레이어 재질과 배경 모듈 구성 방식을 이해하는 것이고,
결과물은 `/Game/CP77_Study` 아래에만 두며 최종 포트폴리오 빌드에는 포함하지 않습니다.

> **범위 규칙**
> - 추출 원본(`D:\CP2077_Environment_Study_Pack`)은 **읽기 전용**으로 취급합니다.
> - 생성물은 원작 셰이더 실행 결과가 아니므로 이름에 `ReconstructedApprox`를 붙여 구분합니다.
> - 어떤 결과물도 "원작 재현"이나 "원작 배치"라고 표기하지 않습니다.
> - 기존 `/Game/NewCubeLevel`과 Neon District 콘텐츠는 건드리지 않습니다.

---

## 1. 자료 조사에서 확인한 것

| 항목 | 상태 | 비고 |
|---|---|---|
| `CP77_GLB` | 존재 | 변환 전 GLB와 `.Material.json` |
| `CP77_MeshTemp` | 존재 | mlsetup, mltemplate, 마스크, 마이크로블렌드, 표면 텍스처 |
| `UnrealReady_All` | 존재 | 비교용 변환 GLB. **완성 재질로 간주할 수 없음** |
| `batch_report.json` | 존재 | 91,405개 중 processed 46,400 / succeeded 46,207 / skipped 184 / failed 9 |
| `.ent` / `.app` / `.streamingsector` | 미확정 | 대표 표본 경로에서 확인되지 않아 **장면 배치 근거로 쓰지 않음** |

### 핵심 결론

- `UnrealReady_All`은 메시의 `Default` 재질명을 바꿔 놓았을 뿐, **실제 PBR 텍스처 연결이 없다.**
- 외형 정보는 `.Material.json` → `.mlsetup.json` → `.mltemplate.json` → 레이어 마스크 →
  마이크로블렌드 PNG로 **분산되어 있다.** 한 파일만 봐서는 재현할 수 없다.
- multilayered 재질은 단일 텍스처가 아니라 **레이어 순서, 마스크, 타일링, 색상, 거칠기, 금속성,
  노멀, 마이크로블렌드를 함께 해석**해야 성립한다.
- template JSON에 색상 스케일 · normal strength · roughness/metal override 표가 있으므로,
  해시를 임의 값으로 추정할 필요가 없다.

---

## 2. 대표 표본 3종

| 표본 | 메시 | 원본 재질명 | multilayer | 판정 |
|---|---|---|---|---|
| 상점 외벽 `shop_i_facade_gf_h400_w300_a` | 1 mesh / 234 vtx / 528 idx | `Default` | 17 레이어 (콘크리트·세라믹·양극산화 강철·페인트·알루미늄·불투명 창 등) | 메시 관찰 가능, 재질은 레이어 재구성 필요 |
| 포크리프트 `forklift_a` | 1 mesh / 1,370 vtx / 4,206 idx | `Default` | 9 레이어 (에나멜 금속·찌그러진 강철·오염 콘크리트·녹슨 강철) | **첫 재구성 표본으로 적합** |
| 고가도로 `overpass_highway_a_road_l1000_a` | 2 mesh (본체 394 vtx, 도로면 4 vtx) | 둘 다 `Default` | 구조물 11 레이어 + 별도 아스팔트 | Ready 버전은 재질이 하나로 축약 — 슬롯 관계 검증 필수 |

---

## 3. 첫 재구성 — 포크리프트

- 메시: `/Game/CP77_Study/Reconstructed/Forklift/SM_Forklift_ReconstructedApprox`
- 재질: `M_CP77Study_Forklift_ReconstructedApprox` (65 노드)
- 관찰 레벨: `/Game/CP77_Study/Levels/L_CP77_AssetObservation`

**사용한 근거**: mlsetup의 9개 레이어 순서, 실제 레이어 마스크 9장(64×64 8장 + 128×128 1장),
mltemplate의 colorScale override, 레이어 opacity, template 종류에 따른 금속/비금속 분류.

**재현한 것**: 원본 메시와 UV0 사용, 마스크 순서대로 색상·roughness·metallic 누적 Lerp,
opacity 0인 레이어 무효화, opacity 0.39/0.36 레이어는 마스크에 opacity를 곱해 혼합.

**아직 아닌 것**: 일부 색상 override 미해석(임시값 사용), roughness/metallic level override 미완,
template 타일 텍스처와 마이크로블렌드 미연결. 따라서 이것은 **레이어 관계 검증용 1차 근사**입니다.

### 모작 관찰 순서

1. 원본 GLB와 Ready 버전에서 실루엣·부품 분할이 같은지 먼저 본다.
2. `ReconstructedApprox`에서 색 경계가 어느 부품에 나타나는지 확인한다.
3. 경계가 맞으면 각 레이어의 타일 노멀과 거칠기를 추가한다.
4. 경계가 어긋나면 재질을 강제로 덮지 말고 **UV / vertex color / appearance 관계를 다시 본다.**
5. 먼지·스크래치·녹의 마이크로블렌드 강도는 **마지막에만** 조절한다.

---

## 4. 건물·배경 선별 레벨

`/Game/CP77_Study/Levels/L_CP77_EnvironmentSelection` — 160m × 120m 바닥, 중립 조명, bloom 0,
사람 크기 기준물, Overview/Walkthrough 카메라. **원작 장면 재현이 아니라** 배경 활용도가 높은
메시만 골라 실루엣과 크기를 비교하는 관찰용 레벨입니다.

| 분류 | 에셋 | 활용 제안 |
|---|---|---|
| 대형 배경 | `wat_building_f_warehouse_w1800_h2400_base_a` | 70m급 창고·산업 구역 외곽 |
| 대형 배경 | `crane_large_a` | 산업 스카이라인 랜드마크 (6 서브메시 조립) |
| 대형 배경 | `cct_cpz_building_a_a_24m_h16m_st` | 기업 지구 벽면·도시 캐니언 |
| 대형 배경 | `rancho_coroonado_building1` | 외곽 도시 블록·원거리 주거 셸 |
| 중경 모듈 | `wat_building_i_facade_c` | 상점 골목 파사드 |
| 중경 모듈 | `oil_rig_a` | 산업 정비 구역의 수직 구조 |
| 구조 모듈 | `backwall_b_gf_900_bricks_a` | 건물 후면, 서비스 골목 차폐 |
| 구조 모듈 | `industrial_pipe_structure_set_b_dst` | 산업 배관·설비 (파괴형 `_dst`, 5 서브메시) |
| 구조 모듈 | `overpass_highway_a_road_l1000_a` | 고가도로 아래 공간 |

**제외**: `rancho_coroonado_building2` — 바운드가 약 4.1 × 5.5 × 4.6cm로 비정상 축소되어
배치하지 않았습니다. 원본 단위와 변환 스케일을 재검사하기 전에는 사용하지 않습니다.

배경 셸은 **보이지 않는 내부와 후면까지 완성되어 있다고 가정하지 않습니다.**
가까운 전경에 쓸 후보는 UV · tangent · normal · 머티리얼 슬롯을 별도로 검증합니다.

---

## 5. Oil Rig 멀티레이어 베이크

레이어를 런타임에 전부 블렌딩하는 대신, **오프라인에서 한 장으로 구워** Unreal에서 단순 PBR로
쓰는 경로를 시험했습니다. 원경·중경 에셋에는 이 방식이 실용적입니다.

- 도구: `Tools/CP77Study/Bake-OilRigMultilayer.ps1` (베이크), `Apply-OilRigBake.py` (레벨 적용),
  `Duplicate-OilRigReviewLevel.py`
- 출력: `SourceArt/CP77_Study/OilRig/Baked/` — `T_OilRig_ML_BC/N/ORM.png`, 2048², 12개 레이어 합성
- 검토 레벨: `/Game/CP77_Study/Levels/L_CP77_OilRig_Multilayer_BakeReview`

**매니페스트에 명시한 한계** (`OilRig_Multilayer_BakeManifest.json`)

- REDengine의 멀티레이어 블렌딩을 **순차 UV 마스크 블렌딩으로 근사**했다.
- 조사한 소스 체인에 AO가 없어 ORM의 R 채널은 흰색이다.
- 마이크로블렌드 노멀은 근사이며 원본의 derivative 블렌딩과 동일하지 않다.
- 별도의 `xx_decals` 패럴랙스 재질은 이 불투명 베이크에서 의도적으로 제외했다.

베이크 산출물은 **근사임을 매니페스트에 함께 기록**합니다. 수치나 한계를 적지 않은 베이크는
나중에 원본과 구분되지 않기 때문입니다.

---

## 6. 현재 상태와 다음 단계

**만들어진 레벨**

| 레벨 | 문서화 |
|---|---|
| `L_CP77_AssetObservation` | 이 문서 3절 |
| `L_CP77_EnvironmentSelection` | 이 문서 4절 |
| `L_CP77_OilRig_Multilayer_BakeReview` | 이 문서 5절 |
| `L_CP77_JapanTown_Showcase` | **미작성** |
| `L_CP77_Skyline_Assembly` / `L_CP77_Skyline_Showcase` | **미작성** |
| `L_CP77_PenthouseGarden_Observation` | **미작성** |

**다음 체크포인트**

1. 포크리프트 template normal/roughness와 마이크로블렌드를 단계적으로 추가하고 동일 조명에서 비교
2. 상점 외벽의 불투명 창 레이어와 금속/콘크리트 레이어를 분리해 두 번째 검증 표본 제작
3. 고가도로의 구조/아스팔트/차선 슬롯 관계 복구 가능성 검증
4. Walkthrough 카메라로 실루엣과 사람 대비 크기를 확인하고 **대형 배경 2~3개만 확정**
5. 확정 에셋의 Material JSON → mlsetup → mltemplate → texture/mask 연결 추적
6. 위 표의 미작성 레벨 3건 문서화

이 학습의 목적지는 CP2077 에셋을 그대로 쓰는 것이 아니라, **여기서 얻은 레이어 구성 방식을
Neon District의 자체 마스터 머티리얼(Phase 2)에 적용하는 것**입니다.
