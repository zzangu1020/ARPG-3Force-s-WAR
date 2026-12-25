# 잿빛 단죄 — 도적 : 첫 복수의 밤 (ARPG Demo v1.2.1)

다크 판타지 **실시간 쿼터뷰 3D 핵앤슬래시 ARPG**의 첫 플레이어블 데모(`도적/단검 생존자` 편).
`index.html` 하나와 Three.js r149(`three.min.js`) · glTF/FBX 로더(`GLTFLoader.js`, `SkeletonUtils.js`, `fflate.min.js`, `FBXLoader.js`) · **Mixamo 리깅 주인공 `assets/hero_rigged.fbx` + 모션 클립 3종(Idle·Running·Dual Weapon Combo)** · 성기사단 `assets/knight.glb` · 경량 JPEG 4장으로 완결되는 정적 웹 게임입니다.

- 플레이: `index.html` (로컬 서버 또는 GitHub Pages)
- 저장소: `https://github.com/zzangu1020/ARPG-3Force-s-WAR` (`main`)
- 라이브: `https://zzangu1020.github.io/ARPG-3Force-s-WAR/`

### v1.2.1 변경점 — 탈고무인형: 매트 잿빛 실루엣 셰이더 · 망토 밀착 · 칼날 리파인
- **재질**: 좌표 기반 휴리스틱 버텍스 컬러(살색·갈색·버클 얼룩 → "색 벗겨진 고무인형")를 전면 제거. `hero_rigged.fbx`(및 폴백 `hero_ranger.glb`)에 **단색 차콜/애쉬 계열의 부드러운 수직 그라데이션만**(발끝 `#17191d` → 몸통 `#2b2e35` → 상체·후드 `#3a3f47`; 좌우·앞뒤 동일) 적용, 후드 속은 같은 애쉬 톤의 **매트한 그림자(다크소울/Ashen)**로만 처리(살색·눈 없음).
  - `MeshStandardMaterial` **roughness 0.92 · metalness 0.08**(고무 광택 제거) + `onBeforeCompile` **쿨 실버 프레넬 림라이트** `pow(1.0 - max(dot(N,V),0.0), 3.2) × 0.26` — 실루엣·후드 주름·벨트 윤곽만 은은하게.
  - **조명 균형**: 따뜻한 `heroLight` 1.75/11 → 0.55/8.5(후방 좌측 림으로 이동), 카메라 쪽 **쿨 필 라이트** `DirectionalLight 0xacb6c6 0.95` 추가, hemi 0.62→0.70. 궁극기(붉은 달) 중에는 필 라이트도 붉게 전환.
- **망토 밀착**: `mixamorigSpine2`에 **클로크 앵커(`cloakAnchor`)** 를 추가해 핀(상부 등·목덜미 바로 아래 `(0, 1.47m, -0.105m)`)과 프레임을 분리. 앵커는 매 프레임 **영웅 프레임(중력) 방향**으로 재정렬되고(척추의 구부정함·비틀림을 상속하지 않음), 몸통 스핀/기울기는 따라가며, 상부 척추 비틀림은 65%(±0.35 rad 상한)만 추종 → 어깨에 붙어 흘러내림.
  - **수호자의 붉은 망토**: 딥 버건디/크림슨 `#761b22`(roughness 0.88, 발광 최소), **얇은 앤틱 골드 테두리 `#9a7b3c`**, 두껍게 떠 있던 금색 하이칼라·가슴 금장식 제거 → 슬림한 앤틱 브론즈(무광 `#8a6c38`) 어깨 롤 + 작은 숄더 클립 2개. 지느러미 없이 어깨에 붙는 곡면(어깨 경사 `saddle`)·슬림 폭(wTop 0.40 / wBot 0.61 / len 1.16).
  - **누더기 망토**: 매트 차콜 애쉬 `#23262c`(smooth shading)로 주인공 실루엣과 통일, 슬림 롤.
- **쌍단검 3단계 리파인**: 두꺼운 박스 가드/그립을 원통형 가죽 그립 + 얇은 가드 + 가는 4각 날로 다듬음(다이아 단면 두께 0.24~0.26).
  - 녹슨 쌍단검: 어두운 무광 강철 `#565b62`(metal 0.72/rough 0.48) + 다크 스틸 에지 · 강철 흑요 단검: 흑요 `#1d222b` + 얇은 실버 에지(은은한 청광) · 혈빛 성물 단검: 딥 크림슨 `#6f1418` + 앤틱 다크 골드/브론즈 가드 `#7f6436`(형광 노랑 제거), 오라·점광 톤다운.
- 자세한 실측·스크린샷: `_dev/VERIFY.md` v1.2.1 섹션 · `shots_v121/`.

### v1.2 변경점 — Mixamo 실제 리깅·모션 4종(Idle · Running · Dual Weapon Combo) 통합
- **주인공 스켈레탈 FBX**: `assets/hero_rigged.fbx`(Mixamo 리깅 ShadowboundRanger, SkinnedMesh 65본 · 53,692 tris · 원본 키 1.78m).
  - `FBXLoader.js`(r147 UMD) + `fflate.min.js`로 로컬 파싱(외부 CDN 의존 0). `Box3`로 키 1.78m·발바닥 y=0 정밀 정규화(`normScale 0.9093`, heroRoot 1.1배 보정).
  - v1.1의 **PBR 버텍스 컬러 + `onBeforeCompile` 달빛 프레넬 림라이트**를 바인드 포즈 `position` 기준으로 그대로 적용 → 애니메이션 중 색 번짐 없음.
  - **실제 손 본(`mixamorigRightHand`/`mixamorigLeftHand`)에 양손 단검 3단계** 부착(녹슨 → 강철 흑요 → 혈빛 성물). A-포즈 그립을 본 로컬 좌표로 환산해 고정(부모 스케일 보정 자동) → Running·Combo 스윙에 따라 단검이 진짜 손과 함께 휘둘러짐.
  - **등 본(`mixamorigSpine2`)에 곡면 망토 2단계**(누더기 → 수호자의 붉은 망토) 부착 → 달리기·몸 비틀기에 따라 자연스럽게 흔들림.
  - 고스트 잔상도 `SkeletonUtils.clone`으로 복제한 리깅 클론이 **현재 스켈레톤 포즈를 복사**해 실제 실루엣 잔상 생성(돌진·낙하·난무).
- **Mixamo 모션 3종**: `anim_idle.fbx`(4.0s) · `anim_run.fbx`(0.7s) · `anim_combo.fbx`(3.633s) — `FBXLoader`로 30fps·Int16 양자화 클립을 추출해 `assets/hero_anims.json`(150KB)으로 경량화(메모리/바인딩 충돌 0, 로딩 9.3MB→2.1MB). 원본 `anim_*.fbx`는 `FBXLoader` 런타임 폴백으로 유지.
  - **루트 모션 제거(in-place)**: Hips 위치 트랙의 X·Z를 첫 키로 고정(Running 3.0m·Combo 2.2m 전진 제거), Y 보빙만 유지 — 제자리에서 재생해도 조이스틱/WASD 위치에서 이탈하지 않음.
- **상태 머신(AnimationMixer, 크로스페이드)**: 정지 → `Idle`(0.2s) · 이동 → `Running`(0.15s, 이동 속도 비례 timeScale 1.49~1.61 = 6.4~6.91 m/s ÷ 클립 지면 속도 4.29 m/s) · Q/좌클릭 3연타·Space 질풍 난무·R 잿빛 단죄 → `Dual Weapon Combo`(클립 구간 0.56/0.96/1.62s 오프셋, 1.55×·1.60×·1.75×·1.8×·1.3×) · E 강습 낙하 = 도약/낙하 `Running` 2.7× → 착지 콤보 2.2× · Shift 쾌속 돌진 = `Running` 2.5× + 기울기·고스트. 공격 종료 후 자동 Idle/Running 복귀. 뼈대 클립 위에 v1.1의 기울기·스핀·망토 흔들림을 레이어로 유지.
- **폴백**: FBX 파이프라인 실패 시에만 v1.1 정적 `assets/hero_ranger.glb`(GLTFLoader)로 폴백.

### v1.1 변경점 — "탈로블록" 임시 블록 → 실제 `.glb` 캐릭터
- **주인공**: 조각 메시 `assets/hero_ranger.glb`(ShadowboundRanger, 1.10MB · 53,692 tris · 21,308 verts · 키 1.78m, 무텍스처 STL 기반)로 교체.
  - 정점 위치(키·영역) 기반 **PBR 버텍스 컬러**: 부츠/바지 짙은 차콜, 튜닉 어두운 가죽 브라운, 어깨 숄·후드 애쉬 그레이, 벨트·가죽 파우치·황동 버클, 팔뚝 가죽 브레이서, 손·얼굴 미세 피부 톤, 후드 그늘 속 눈.
  - `MeshStandardMaterial` + `onBeforeCompile` **달빛 프레넬 림라이트**(은은한 푸른 달빛), 따뜻한 히어로 포인트 라이트.
  - 정적 A-포즈 메시라도 뼈대 없이 생동감 있게 동작: 달리기 시 앞숙임·좌우 롤·바운스, 3연타 베기·낙하 회전·질풍 난무·궁극기 스핀 스냅, **실제 GLB 실루엣 고스트 클론**(돌진·낙하·난무 잔상), 피격 시 젖힘 틸트 + 붉은 플래시, 유휴 시 호흡 모션.
  - **양손 단검 3단계**(녹슨 → 강철 흑요 → 혈빛 성물)가 실제 손 위치(모델 정점에서 추출한 좌표 ±0.566, 0.90, 0.14) 부착 마운트에서 교체·스윙.
  - **망토 2단계**(누더기 숄 → 수호자의 붉은 망토): 곡면 천 메시(접힘·물결·누더기 밑단)로 재제작, 붉은 망토는 금테 테두리·하이칼라·가슴 금장식·붉은 발광 점광.
  - 로더 실패 시 기존 로우폴리 모델을 폴백으로 유지. GLTFLoader r147 UMD(Three.js r149와 호환되는 마지막 UMD 빌드)를 로컬에 포함.
- **성기사단 (순찰병 · 방패 성기사 · 보스 정찰대장)**: **KayKit Adventurers 1.0 — Knight** `.glb`(rigged 스킨 + 76개 애니메이션 클립)로 전면 교체.
  - `THREE.SkeletonUtils.clone` + `THREE.AnimationMixer`로 상태별 클립 재생: 추적 Running_A/Walking_A, 공격 1H/2H Chop·Slice·Spin·Stab, 피격 Hit_A, 격노 Spellcast_Raise, 사망 Death_A, 대기 Idle/2H_Melee_Idle.
  - 다크 판타지 톤: 흑철 틴트, 투구 속 얼굴을 검은 그늘로 덮고 **붉은 발광 눈**, 투구·머리 축소(히어로 비율), 순찰병 검/창 변형(창은 손 본에 부착), 방패 성기사는 사각 타워 방패 + 황금 십자 문장 + 푸른 가드 광, 보스는 황금 대검(2H_Sword) + 붉은 망토 + 흑철 투구 + **황금 뿔·관** + 주황 포인트 라이트·오라.
- **검증**: 원격 Chrome 1920×945 + 915×412 모바일 가로(iframe 하네스, 검증 후 저장소에서 제거) 실측, 콘솔 에러 0건.

---

## 1. 세계관 · 감정선 (원안 반영)
- 주인공은 도적이 아니라 **단검술이 뛰어난 평범한 백성(생존자)**. 수확의 잔치가 열린 밤, 성기사단이 마을에 불을 질렀고 아비규환 속에서 홀로 살아남았다. 아비가 가르쳐 준 양손 단검만이 손에 남았다 → **첫 복수의 밤**.
- 인트로 모션 컷씬 4컷: ① 잔치가 불타던 밤(`assets/cut_feast.jpg`) ② 검을 겨눈 성기사단(`cut_paladin.jpg`) ③ 살아남은 자(`cut_rogue.jpg`) ④ 첫 복수의 밤(`cut_night.jpg`).
- "일식" 키워드는 사용하지 않았습니다. 클리어 후 여운 자막 **“첫 살인의 손이 떨린다…”** / “그러나 마을은 돌아오지 않는다.”

## 2. 조작
| 동작 | PC | 모바일(가로 915×412) |
|---|---|---|
| 이동 | `WASD` / 방향키 | 좌측 가상 조이스틱(드래그, 접촉 위치에 스틱 표시) |
| 기본공격 · 양손단검 연타 (좌→우→교차 3연타) | 좌클릭(홀드 시 자동 콤보) / `Q` | ①번 버튼 |
| 강공격 · 강습 낙하 (도약 내려찍기 + 충격파·넉백) | `E` | ②번 버튼 |
| 이동기 · 쾌속 돌진 (잔상 + 무적 + 경로 베기) | `Shift` | ③번 버튼 |
| 연속기 · 질풍 난무 (사방 5연속 참격) | `Space` | ④번 버튼 |
| 궁극기 · 잿빛 단죄 (암전 슬로모 컷인 → 초고속 난타 → 폭발 참격) | `R` | ⑤번 버튼(붉은 달) |
| 아이템 줍기 | 가까이 가면 자동 / `F` | 자동 / 하단 “줍기” 버튼 |
| 사운드 토글 | `M` 또는 우상단 ♪ | 우상단 ♪ |
| 인트로 건너뛰기 | `ESC`·스페이스·엔터 / 건너뛰기 버튼 | 건너뛰기 버튼 |

## 3. 구현 항목
1. **인트로 시네마틱** — 4컷 Ken Burns 패닝/줌 + 캔버스 불티·재 파티클 + 자막 타자기 + 컷별 진행 도트 + 건너뛰기 + 절차적 Web Audio 다크 앰비언트 BGM(컷 전환마다 저음 종소리). 종료 후 3D 전장으로 자연 전환.
2. **실시간 쿼터뷰 3D 핵앤슬래시 (Three.js r149)** — 달빛 아래 불탄 마을(무너진 가옥 9채·불길·타는 들보·성문·우물·수레·깃발·가로등·고목·잔해). 1920×945 PC / 915×412 모바일 가로 대응(가상 스틱·원형 스킬 버튼 5개·쿨다운 conic 링+숫자). 히트스톱·화면 흔들림·검기 아크·잔상·데미지 숫자·스파크.
   - 주인공: 실제 GLB 조각 모델 + PBR 버텍스 컬러 + 달빛 림라이트, 절차적 모션(달리기/3연타 베기/공중제비 낙하/돌진/회전 난무/궁극기 회전), GLB 고스트 클론.
   - 스킬 5종: ① 양손단검 연타(3연타 콤보, 3타 360° 교차) ② 강습 낙하(도약→내려찍기, 지면 충격파·넉백·방패 가드 무시) ③ 쾌속 돌진(잔상, 0.5s 무적, 경로 적 베기) ④ 질풍 난무(적 주변으로 5회 연속 텔레포트 베기 + 마무리 회전) ⑤ **잿빛 단죄**(화면 암전·0.22배 슬로모·“ASHEN VERDICT” 컷인 배너 → 0.07초 간격 난타 24회 → 반경 9 폭발 참격·강한 셰이크·화면 플래시, 붉은 달빛 조명).
3. **적 — 성기사단 3종 (KayKit Knight `.glb` + AnimationMixer)**
   - **순찰병**(검/창): 추적·예고 후 베기, 피격 경직·붉은 플래시·넉백.
   - **방패 성기사**: 전면 방패 가드(정면 타격 15%만 통과, “가드” 표시) / 부채꼴 예고 장판 후 묵직한 내려치기(강공격·궁극기로 가드 파괴·경직).
   - **보스 · 성기사단 정찰대장**: 흑철 투구 + 황금 뿔·관, 황금 대검, 붉은 망토, 부채꼴/원형 예고 장판, 돌진, 2페이즈(체력 60% 이하 “격노” — 360° 회전 공격, 2연속 부채꼴, 성기사단 증원 소환, 공격 속도 상승).
   - 웨이브 3구간: 제1막 불탄 마을 어귀(순찰병 4) → 제2막 재가 된 광장(방패 성기사 2 + 순찰병 3) → 제3막 정찰대장. 보스 처치 시 슬로모 → 여운 자막 → 승리 엔딩(다시 도전/인트로 다시 보기), 패배 시 “이 구간 다시 도전/처음부터”.
4. **아이템 드랍 & 실시간 외형 교체**
   - 적 처치 시 바닥에 **빛기둥**(색 링·상승 광주·회전 아이콘·3D 라벨)이 솟음. 가까이 가면 자동 습득, `F`/버튼으로 줍기.
   - 무기 3단계: **녹슨 쌍단검(공격력 14)** → **강철 흑요 단검(28, 푸른 발광 날)** → **혈빛 성물 단검(48, 구부러진 붉은 칼날 + 오라·붉은 점광)**.
   - 망토 2단계: **누더기 망토** → **수호자의 붉은 망토(최대 체력 +40 · 피해 -15% · 이동 +8%, 금장식·하이칼라·붉은 발광)**.
   - 습득 즉시 주인공 **양손 단검 메시·길이·색·발광, 망토 메시·크기·재질, 점광**이 교체되고 HUD 장비 패널(무기/망토 이름·공격력·효과)과 토스트가 갱신됨.
   - 웨이브 보상 배치: 순찰병 1처치 → 강철 흑요 단검, 순찰병 3처치 → 수호자의 붉은 망토, 방패 성기사 처치 → 혈빛 성물 단검. 일반 처치 시 26% 확률로 “생명의 불씨(체력 +25)”, 처치마다 체력 +6.
5. **절차적 Web Audio**(외부 음원 0) — 저음 드론·바람·단조 패드·웨이브별 현악 오스티나토/북(보스·격노 시 가속), 타격·베기·강타 쿵·돌진 휙·궁극기 라이저/굉음·아이템 차임·피격·보스 포효·승리 스팅. 사운드 토글은 `localStorage(arpg_sound)`에 저장.

## 4. 파일
```
/workspace/arpg-demo/
  index.html         # 게임 본체(단일 HTML + 인라인 CSS/JS) — _dev/src에서 빌드
  three.min.js       # Three.js r149
  GLTFLoader.js      # three.js r147 examples/js UMD GLTFLoader (MIT, r149 호환)
  SkeletonUtils.js   # three.js r147 examples/js UMD SkeletonUtils (MIT, 스킨 클론용)
  FBXLoader.js       # three.js r147 examples/js UMD FBXLoader (MIT, 로컬)
  fflate.min.js      # fflate 0.8.2 UMD (MIT) — FBX zlib 압축 해제용(로컬)
  assets/hero_rigged.fbx   # v1.2 주인공 Mixamo 리깅 FBX (2.0MB, SkinnedMesh 65본, 53,692 tris)
  assets/anim_idle.fbx     # Mixamo Idle 모션 (2.6MB) — 클립 추출 원본/폴백
  assets/anim_run.fbx      # Mixamo Running 모션 (2.1MB)
  assets/anim_combo.fbx    # Mixamo Dual Weapon Combo 모션 (2.4MB)
  assets/hero_anims.json   # 30fps·Int16 클립 3종 (150KB, in-place 정규화 완료)
  assets/hero_ranger.glb   # v1.1 정적 GLB — FBX 실패 시 폴백 전용 (1.10MB)
  assets/knight.glb        # 성기사단 KayKit Knight GLB (3.49MB, rigged, 76 clips, CC0)
  assets/KayKit-CC0-LICENSE.txt
  assets/cut_feast.jpg, cut_paladin.jpg, cut_rogue.jpg, cut_night.jpg  (합계 659KB)
  shots_v121/        # v1.2.1 검증 스크린샷(저장소에는 올리지 않음)
  shots_v12/         # v1.2 검증 스크린샷(저장소에는 올리지 않음)
  shots_v11/         # v1.1 검증 스크린샷
  shots/             # v1.0 검증 스크린샷
  README.md
  _dev/              # 소스 분할(01_core~06_game.js, 02b_models.js, head/body.html) · build.py · VERIFY.md
  repo/              # zzangu1020/ARPG-3Force-s-WAR 클론 (화면 산출물만 커밋)
```
빌드: `python3 _dev/build.py` → `_dev/src/*`를 합쳐 `index.html` 생성 + esprima 문법 검사.

### 서드파티 라이선스
- **Mixamo 캐릭터/모션 FBX 4종**(`hero_rigged.fbx`, `anim_idle.fbx`, `anim_run.fbx`, `anim_combo.fbx`) — 사용자가 Mixamo 계정으로 직접 리깅·다운로드한 에셋(© Adobe Mixamo). 클립 추출본 `hero_anims.json`은 해당 FBX에서 파생.
- **KayKit Adventurers Character Pack 1.0 — Knight** © Kay Lousberg (www.kaylousberg.com), **CC0 1.0 Universal** (개인·상업 이용 무료, 출처 표기 불필요). 출처: `https://github.com/KayKit-Game-Assets/KayKit-Character-Pack-Adventures-1.0` (`addons/kaykit_character_pack_adventures/Characters/gltf/Knight.glb`), 라이선스 원문 `assets/KayKit-CC0-LICENSE.txt`. 수정: 흑철 틴트, 얼굴 그늘 처리·붉은 눈, 투구/머리 축소, 방패 문장·보스 뿔 부착.
- **Three.js r149 및 GLTFLoader/SkeletonUtils/FBXLoader (r147 UMD)** MIT License, © three.js authors. `https://unpkg.com/three@0.147.0/examples/js/loaders/FBXLoader.js` 外.
- **fflate 0.8.2** MIT License, © Arjun Barrett. `https://unpkg.com/fflate@0.8.2/umd/index.js`.

## 5. 검증 요약 (v1.2.1 · 원격 Chrome 실측)
- `python3 _dev/build.py` → ESPRIMA PARSE OK (210,765 chars), `$('id')` 누락 0. 라이브 `index.html` MD5 로컬=저장소=라이브 일치, HTTP 200.
- 1920×945: `heroRiggedLoaded: true`(53,692 tris, `heroAnimSource: json`), `__arpgErrors []` · `__arpgConsoleErrors []`.
- **재질 실측**: hero material roughness 0.92 / metalness 0.08 / vertexColors — 정점 컬러 평균(linear) 발끝 (0.0089,0.0101,0.0127)=`#17191d`, 몸통 0.030/0.035/0.045=`#2b2e35`, 머리 0.039/0.046/0.058=`#3a3f47`; 같은 높이의 좌/우·앞/뒤 평균 동일(0.0304 vs 0.0305) → 얼룩 0.
- **상태 머신**: idle(단검 끝·손 좌표 변동) → run(timeScale 1.49, 좌우 발 y 0.116↔0.307 / 0.449↔0.205 교대, 1.25m 이동) → 3연타 atk0→atk1→atk2 · whirl · heavy · dash · ult 모두 상태·쿨다운 정상.
- **장비 교체**: equip(1)→강철 흑요, equip(2,1)→혈빛 성물·수호자의 붉은 망토(maxHp 160·atk 48). 망토 자식 2(누더기: 천+롤) / 5(붉은 망토: 금테+천+롤+클립 2), `cloakAnchor` 월드 위치 (0, 1.47, 영웅 뒤 −0.105) · 망토 bbox 상단 y 1.49 → 어깨 높이. 단검 로컬 bbox 폭 0.115(녹슨)·0.145(흑요)·0.229(혈빛, 곡면 날 포함), 길이 0.75·0.99·1.26m.
- **폴백**: `THREE.FBXLoader = undefined` → `heroRigErr: no-FBXLoader`, `hero_ranger.glb` 로드(heroRiggedLoaded false, 마운트 1/1, 에러 0), 새 망토 앵커로 등에 정상 밀착.
- 스크린샷 `/workspace/arpg-demo/shots_v121/`: `01_idle_closeup.png` · `02_running_midstride.png` · `03_equipped_red_cloak_combo.png` · `04_combat_overview.png`(+ `05_fallback_glb_cloak.png`).

## 5. 검증 요약 (v1.2 · 원격 Chrome 실측)
- `python3 _dev/build.py` → ESPRIMA PARSE OK (209,496 chars), `$('id')` 누락 0. 라이브 `index.html` MD5 일치, HTTP 200.
- 1920×945: 타이틀 → 클릭 시작 → `initThree` → `hero_rigged.fbx` 로드(`heroRiggedLoaded: true`, 53,692 tris, rawHeight 1.78 → normScale 0.9093 → height 1.78, `heroAnimSource: json`) · 클립 `idle`(4.0s)·`run`(0.7s)·`combo`(3.633s) 로드 · 본 65개 `mixamorig*` 이름 확인.
- **실제 클립 재생 중 본 좌표 변화 실측**: Idle 중 양손·양발·단검 끝 좌표 변동, Running 중 좌우 발 교대(y 0.12↔0.46)·손 스윙·단검 끝 변동, atk0/1/2·whirl·ult·heavyAir/Land·dash 전환 시 골반 Hips XZ 고정(7.4→…) + 본/단검 회전 변동 확인.
- **장비**: 단검 마운트가 `mixamorigRightHand`/`mixamorigLeftHand` 자식(스케일 1, 월드 1m/unit 보정) · 망토가 `mixamorigSpine2` 자식(자식 1→2, 점광 on) · 픽업으로 녹슨→강철 흑요→혈빛 성물(공격력 14→28→48)·누더기→수호자의 붉은 망토 전환 즉시 반영.
- **상태 머신**: free idle → run(timeScale 1.493=6.4/4.2857, 0.15s 크로스페이드) → idle(0.2s) · Q 3연타 atk0→atk1→atk2(오프셋 0.56/0.96/1.62, 1.55/1.60/1.75×) · Space whirl(1.8×) · R ult(1.3×, slow-mo 0.22·배너) · E heavy(도약/낙하 run 2.7× → 착지 combo 2.2×) · Shift dash(run 2.5×, 고스트 5~6개) — 스킬 종료 후 자동 idle 복귀.
- **실제 키보드 입력**(원격 Chrome): q=공격(보스 -48) · e=강습 낙하(cd 6, -125) · Shift=쾌속 돌진(cd 3.5, -67) · Space=질풍 난무(cd 8) · r=잿빛 단죄(cd 16, 배너·틱 피해).
- **성기사단 전투**: 웨이브1 순찰병 4명(gltf) → 웨이브2 방패 성기사·순찰병(Walking_A/Running_A/1H_Melee_Attack_Chop, 가드) → 웨이브3 정찰대장 1500HP(2H_Melee_Attack_Chop) 정상 동작. 드랍/자동 습득·HUD 갱신 정상.
- **폴백 검증**: `THREE.FBXLoader` 제거 후 시작 → `heroRigErr: no-FBXLoader`, `hero_ranger.glb` 정적 폴백 로드·레거시 히어로 경로 정상.
- 915×412 모바일 가로(iframe 하네스, 검증 후 저장소에서 제거): `vw 915 / vh 412`, `touchUI true`, body.touch, `heroRiggedLoaded true`, 터치 레이아웃(equip 13..199×43..102 / waveInfo 388..527×9..36 / topRight 801..902×9..37 / skillBar 635..899×337..393 / joyBase 9..104×259..354) — 조이스틱 입력 경로로 running(timeScale 1.493), 스킬 버튼 클릭 → 강습 낙하(cd.heavy 6).
- 콘솔: `__arpgErrors` 0, `__arpgConsoleErrors` 0 (전 과정).

### v1.1 검증 요약 (원격 Chrome 실측)
- 1920×945: 타이틀 → 시작 → `initThree` → `hero_ranger.glb` 로드(`heroLoaded: true`, 53,692 tris, 레거시 모델 숨김, 단검 마운트 L/R 각 1) · `knight.glb` 76클립 로드.
- 웨이브1 순찰병 4명 모두 `gltf: true` — Running_A·1H_Melee_Attack_Slice_Horizontal/Stab·Hit_A·Death_A 클립 전환, 사망 시 사망 클립.
- 스킬 5종 실제 키보드 입력: Q 콤보 3연타(14→14→21), E 강습 낙하(도약 y=4.5 → 착지 36 피해·4명 경직), Shift 쾌속 돌진(2.17 이동·무적 0.43·GLB 고스트 2), Space 질풍 난무(3킬), R 궁극기(슬로모 0.2·컷인 배너·틱 10 피해·폭발 flash 0.81·5킬).
- 드랍·자동 습득: 강철 흑요 단검(atk 28), 수호자의 붉은 망토(최대 160·발광), 혈빛 성물 단검(atk 48), 생명의 불씨.
- 웨이브2: 방패 성기사 2 + 순찰병 3 — Walking_A·1H_Melee_Attack_Chop·가드(방패 광), 웨이브3: 보스 1500HP — Walking_A → 격노 Spellcast_Raise → 2페이즈 slam(2H_Melee_Attack_Chop, 22→18.7 피해) → 사망 → 승리 엔딩(endKind victory).
- 915×412 모바일 가로(iframe 하네스): `touchUI true`, body.touch, 조이스틱·스킬 버튼 5개(46/56px) 화면 내 수납(635~899), 실제 버튼 클릭 → 강습 낙하(cd.heavy 6, y=4.1), 조이스틱 입력 이동 3.18. 하네스 저장소에서 제거 완료.

## 6. 배포 상태
- `zzangu1020/ARPG-3Force-s-WAR` `main`에 `index.html`, `three.min.js`, `GLTFLoader.js`, `SkeletonUtils.js`, `FBXLoader.js`, `fflate.min.js`, `assets/{hero_rigged,anim_idle,anim_run,anim_combo}.fbx`, `assets/hero_anims.json`, `assets/hero_ranger.glb`, `assets/knight.glb`, `assets/KayKit-CC0-LICENSE.txt`, `assets/*.jpg`, `README.md` 푸시 완료.
- GitHub Pages 활성화 상태(라이브 HTTP 200). 최종 커밋·검증 상세는 `_dev/VERIFY.md`와 최종 보고 참고.

