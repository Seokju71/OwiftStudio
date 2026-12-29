# Owift Studio — macOS Native (AppKit + Metal) & Hybrid DAW Roadmap

> **목표:** 기존 `raylib` 기반 경량 시퀀서를 **macOS 네이티브(`AppKit + Metal`) Bitwig 스타일 UI**와 **하이브리드 오디오/MIDI 엔진**으로 전환하고, 추후本格的な MIDI DAW로 확장한다.  
> **지원 OS/아키텍처:** **macOS 10.14 (Mojave) ~ Apple Silicon(arm64)**  
> **기존 자산:** `src/audio_engine.ow`, `src/midi_in.ow`, `src/undo.ow`, `owift_synth`, `.owsong`/`.owbnk`/`.owins` 포맷 100% 재사용

---

## 1. 핵심 설계 원칙

1. **macOS 10.14 ~ Apple Silicon 호환 전략**
   - `x86_64` 슬라이스는 `macos_min = "10.14"`로 빌드 (Intel Mac 네이티브, Apple Silicon Rosetta 2 호환).
   - `arm64` 슬라이스는 macOS 툴체인 제약상 `macos_min = "11.0"`으로 별도 빌드한 뒤 `lipo`로 **Universal Binary (`x86_64` + `arm64`)** 통합.
   - macOS 10.14에서 동작하지 않는 최신 API(macOS 11+/12+/14+ 전용)는 반드시 `@available(macOS 11.0, *)` 또는 런타임 체크로 가드.
   - *참고:* Apple Silicon 배포 전 `cflags`의 `-march=native`는 범용 배포 시 제거하거나 타깃별로 분리한다.

2. **UI 아키텍처: AppKit + Metal (Bitwig 플랫 스타일)**
   - **AppKit:** 멀티 `NSWindow`(메인 어레인저 창 + **독립 피아노롤 창**), 자유 리사이즈, 전체화면(Spaces), 듀얼 모니터, 네이티브 메뉴바, 트랙패드 스크롤/핀치, 한글 IME, 파일 다이얼로그.
   - **Metal (`MTKView` / `CAMetalLayer`):** 타임라인, 클립, 피아노롤 그리드/노트, 가로형 디바이스 체인 카드, 레벨 미터, 플레이헤드.
   - **CPU 자원 소모 최소화:**
     - `MTKView`를 게임 루프가 아닌 **이벤트 기반 렌더링(`enableSetNeedsDisplay = YES`, `paused = YES`)**으로 설정 → **정지/유휴 시 CPU·GPU ≈ 0%**.
     - Bitwig 스타일 단색/둥근 사각형/1px 보더를 **Instanced Rect 셰이더 1개**로 배칭해 드로우 콜 최소화.
     - 텍스트는 **CoreText 글리프 아틀라스 캐시**로 1회 래스터화해 Retina 선명도와 저CPU를 동시에 확보.
     - 재생 중에는 **정적 그리드/클립**과 **동적 플레이헤드/레벨 미터** 갱신 범위를 분리.

3. **워크스페이스 레이아웃 (Cubase 3-Zone + Logic 스타일 + 독립 창 분리)**
   ```text
   ┌─────────────────────────────────────────────────────────────────┐
   │ Toolbar (Play/Zones/Shortcuts)   [Editor] [Mixer] [1/2/3] [Full]│
   ├─────────────────────────────────────────────────────────────────┤
   │ Info Line (Name | Start | End | Length | Offset | Trans | Vel)  │
   ├──────────────┬───────────────────────────────────┬──────────────┤
   │ Left Channel │ Arranger / Sequencer (Metal)      │ Right Rack   │
   │  • Inst/FX   │  • Track Header + MIDI Clips      │  • VSTi      │
   │  • Fader     ├───────────────────────────────────┤  • Media/CR  │
   │  • L/R Meter │ Lower: Instrument/Audio Pipeline  │              │
   │  (하단 고정)  │ [MIDI]→[Synth]→[Echo]→[LPF]→[Out] │              │
   ├──────────────┴───────────────────────────────────┴──────────────┤
   │ Bottom Transport Bar (Position LCD · Loop/Stop/Play/Rec · BPM)  │
   └─────────────────────────────────────────────────────────────────┘

   ┌───────────────────────────┐   ┌───────────────────────────┐
   │ [독립 NSWindow] Key Editor │   │ [독립 NSWindow] MixConsole│
   │  • Info Line (노트 편집용) │   │  • Stereo L/R 레벨 미터    │
   │  • 건반 + 그리드 + Velocity│   │    (반은 L, 반은 R)       │
   │  • 닫으면 렌더링 비용 0    │   │  • 닫으면 렌더링 비용 0    │
   └───────────────────────────┘   └───────────────────────────┘
   ```

4. **하이브리드 오디오/MIDI 엔진**
   ```text
   [Sequencer / Sample-Accurate MIDI Clock + Lock-Free Ring Buffer]
      ├── 내장 @noarc 신스 버스  ── chip (64v) / fm (64v)   (owift_synth)
      ├── CLAP 1.2.11 플러그인   ── 외부 악기 / FX / 자체 Owift CLAP (libs/vendor/clap)
      ├── AUv3 / AudioUnit 버스  ── (추후) 외부 AU 악기 / FX 플러그인
      ├── Audio / Sampler 버스   ── (추후) 오디오 클립 / 드럼 샘플러
      └── CoreMIDI Out           ── 외장 하드웨어 신스 / 타 DAW 전송
                                         ▼
                           [Master Bus / Hard-Knee Limiter / Meter]
                                         ▼
                        CoreAudio (owift_audio.out: Device/SR/Buffer/BitDepth)
   ```

---

## 2. 단계별 로드맵

### Phase 0 — 빌드 타깃 & 기반 정리 (완료 / 진행 중)
- [x] `owift.toml` `macos_min = "10.14"` 상향
- [x] 기존 `raylib` UI(`src/`) 보존 정책 확정 (안정화 전까지 레거시 백업 유지)
- [ ] Universal Binary 빌드 스크립트 초안 (`x86_64@10.14` + `arm64@11.0` + `lipo`)
- [ ] 배포 빌드 시 `-march=native` 분리 및 macOS 10.14 / Apple Silicon 호환성 체크

### Phase 1 — AppKit + Metal 최소 셸 & 독립 창 골격
- [x] `src/` 네이티브 앱 진입점 단일화 (초기 `raylib` `ui_*.ow` 삭제 및 `native/` → 루트 통합)
- [x] `NSApplication`, 네이티브 메뉴바(`Space` 재생/정지, `Cmd+E` 에디터 토글, `Cmd+M` 믹서 토글, `Cmd+Ctrl+F` 전체화면)
- [x] 메인 `NSWindow` (`NSWindowStyleMaskResizable`, `minSize = 960x560`, macOS 전체화면 지원)
- [x] `MTKView` 기반 **이벤트 기반 Logic/Cubase 하이브리드 캔버스** (`enableSetNeedsDisplay = YES`, `paused = YES`)
- [x] Metal **Instanced Rounded-Rect SDF 셰이더** (단일 드로우 콜) 및 Logic 다크 그레이 팔레트
- [x] **독립 `Key Editor` / `MixConsole` `NSWindow`** 생성/표시/숨기기 (닫으면 렌더 비용 0)
- [x] 이벤트 기반 투명 텍스트 오버레이 (`OwTextOverlay`)

### Phase 2 — Bitwig/Cubase/Logic 인터랙티브 UI & 멀티윈도우 동기화
- [x] 공유 상태 모델 (`OwStudioModel`: 트랙/클립/MIDI 노트/플레이헤드/루프/BPM/미테링)
- [x] 상단 툴바 아래 큐베이스식 **Info Line** (클립·MIDI 노트 선택 시 실시간 반영)
- [x] 좌측 Channel Strip (페이더·붙어있는 스테레오 L/R 미터 하단 고정, 볼륨/팬/M/S 동기화)
- [x] 중앙 Arranger (트랙 선택, M/S, 볼륨/팬 드래그, 클립 이동/선택, 더블클릭 → Key Editor, 룰러 스크럽, 재생 타이머)
- [x] 독립 Key Editor 창 (노트 추가/우클릭·Delete 삭제/드래그 이동/Velocity 바 드래그 편집)
- [x] 독립 MixConsole 창 (채널별 실버 페이더/팬/M/S/붙어있는 스테레오 L/R 미터 실시간 동기화)
- [x] 스플리터 드래그로 좌측/하단/우측 존 크기 자유 조절 & Info Line 직접 편집
- [x] 네이티브 `.owsong` / `.owbnk` 열기·저장 (`NSOpenPanel`/`NSSavePanel`, `assets/demo.owsong` 자동 로드)
- [ ] CoreText 글리프 아틀라스 전환 (고해상도/대규모 노트 성능 추가 개선)

### Phase 3 — 하이브리드 오디오 코어 & 샘플 정확도 MIDI
- [x] 실제 `owift_audio.out` + `owift_synth` (`SynthMixer` + `FmSynth` + `@noarc` 실시간 콜백 + 트랙별·마스터 실측 Logic Pro dBFS 로그 미터 & 숫자 표시) 연동 (`owift_synth.engine`)
- [x] 64보이스 Chip + 64보이스 FM (**총 128보이스**) 폴리포닉 확장, **PolyBLEP 안티알리어싱**, 드럼/노이즈 DSP 셰이핑, 하드-니 마스터 리미터
- [x] 실시간 CoreMIDI 폴리포닉 입력 + **레트로스펙티브 레코딩 2,048이벤트 링버퍼** 기반 마련 (`src/midi_io.ow` + `owift_audio.midi_in`)
- [x] 앱 코드 100% 순수 Owift 모듈화 (`@objc` 0줄, `.h` 0개) 및 렌더링/타이머/드래그/프리셋 캐시 최적화
- [x] **오디오 콜백(`@noarc`) 내부 32샘플(0.725ms) 샘플 정확도 시퀀서 스케줄러** + 락프리 더블버퍼 + 실시간 트랙 믹서(`trackAudible`/`trackVol`) 분리
- [x] **Audio Setup 메뉴 (`Cmd+,`)** — 출력 디바이스(HALOutput) / 샘플레이트 / 비트 심도(16/24/32f) / 버퍼 프레임 실시간 재구성
- [x] **CoreGraphics 벡터 UI & Logic Pro 스타일 미터/페이더** (`cocoa_ui.vector`, 섹셔널 dBFS 로그 눈금, 피크 홀드 탑-다운 낙하, 메탈릭 페이더 캡, 로터리 노브 LED 링)
- [x] **CLAP 1.2.11 전 기능 공용 래퍼 구축** (`libs/vendor/clap`: 번들 스캐너, `ClapHost`, `ClapPlugin`, `@noarc` 실시간 프로세싱, 15개 호스트/플러그인 확장, Cocoa `NSView` GUI 호스팅, `ClapPluginBuilder`)
- [ ] **Priority 1 — 내부 악기·FX의 통합 노드화 & `.owsong` 상태 저장 (`Audio Pipeline` 실동작화)**
  - `chip` / `fm` / `SNES Echo` / `One-Pole LPF`를 CLAP 규격(`process` + `ParamInfo` + `State`)과 동일한 공통 `TrackNode` 인터페이스로 통일
  - 하단 `Instrument / Audio Pipeline` 노브를 실제 `ParamInfo`에 자동 바인딩 (트랙별 Insert FX 추가·순서 변경·바이패스, FM 트랙 Echo/LPF 통과 지원)
  - `CLAP_EXT_STATE` 방식의 직렬화를 `.owsong` 및 Undo/Redo에 연동해 커스텀 사운드·FX 노브 상태 완전 보존
- [ ] **Priority 2 — 오프라인 고속 WAV 바운스 & 잔향·레이턴시 보정 (`RENDER` / `TAIL` / `LATENCY`)**
  - `CLAP_RENDER_OFFLINE` 기반 오프라인 렌더 패스 구현 → `.wav` 익스포트
  - `tail_samples()` 기반 에코/리버브 잔향 자동 연장(꼬리 잘림 방지) 및 `latency_samples()` 기반 트랙 간 PDC 자동 보정
- [ ] **Priority 3 — Key Editor 드럼 맵 & 노트 이름 표시 (`CLAP_EXT_NOTE_NAME`)**
  - 퍼커션/악기 트랙별 `NoteNameInfo` 매핑 지원 → 피아노롤 좌측에 `Kick`, `Snare`, `HiHat` 등 드럼 이름 자동 표시
- [ ] **Priority 4 — 외부 `.clap` 플러그인 호스팅 (`VSTi / Rack` & Insert FX 슬롯 연동)**
  - `clap.scan_all_bundles()`로 `/Library/Audio/Plug-Ins/CLAP`, `~/Library/Audio/Plug-Ins/CLAP` 자동 스캔
  - 트랙 엔진 `chip` | `fm` | `clap` | `ext_midi` 전환 + `gui_open_window()`로 네이티브 Cocoa 플러그인 UI 팝업
- [ ] **Priority 5 — 노트 ID(`noteId`) & 폴리포닉 표현력 (`CLAP_EVENT_NOTE_EXPRESSION`)**
  - 시퀀서 이벤트에 `noteId` 도입(중첩 음 정확한 제어) 및 Key Editor 하단 레인 확장(Velocity 외 노트별 Pan / Tuning / Brightness 편집)
- [ ] **Priority 6 — 파라미터 오토메이션 & 비파괴 모듈레이션 분리 (`PARAM_VALUE` vs `PARAM_MOD`)**
  - 기준값(Automation)과 상대 변조량(LFO/Envelope Modulation)을 분리해 노브 조작과 변조가 충돌하지 않는 비파괴 모듈레이션 아키텍처 구축
- [ ] **Priority 7 — 자체 Owift 신스 `.clap` 플러그인 익스포트 (`ClapPluginBuilder`)**
  - `owift_synth`를 독립 `.clap` 번들로 빌드 (필요 시 `clap-wrapper`로 macOS AUv2/VST3 배포)
- [ ] `CoreMIDI Out` 구현 (`src/midi_io.ow` 스텁 → 실제 전송 구현)
- [ ] 레트로스펙티브 레코딩 캡처 액션 (`Shift+R` → `midi_io.retro_snapshot()`을 클립으로 변환) 및 실시간 녹음 (`R`)
- [ ] **AUv3 / AudioUnit (v2/v3) 호스팅** (장기 확장 — CLAP 호스팅 안정화 후 검토)

### Phase 4 — 제대로 된 MIDI DAW 확장
- [ ] **SMF (`.mid`) Import / Export** 및 기존 `.owsong` 확장
- [ ] 피아노롤 고도화: 벨로시티 레인, MIDI CC 오토메이션 레인, 퀀타이즈, 스냅(1/4 ~ 1/64, 트리플렛)
- [ ] 디바이스 체인 확장: 내장 `Echo` / `LPF` / `Reverb` / `EQ` 및 모듈레이터(LFO/Envelope) 카드
- [ ] 트랙별 FX 샌드/리턴, 오디오 바운스(Offline Render → `.wav`)
- [ ] Undo/Redo 커맨드 단위 경량화 및 대형 프로젝트 메모리 최적화

### Phase 5 — 성능 검증 & 배포 패키징
- [ ] Instruments (Time Profiler / Metal System Trace)로 유휴 CPU ≈ 0%, 재생 중 프레임 타임 검증
- [ ] Intel Mac (macOS 10.14+) 및 Apple Silicon (macOS 11+) 실기/호환성 테스트
- [ ] `.app` 번들 패키징, `assets/` 내장, Universal Binary 서명/공증 체크리스트

---

## 3. 기존 파일 재사용 매핑

| 기존 파일 | 네이티브 전환 시 처리 |
|---|---|
| `src/audio_engine.ow` | **재사용 + 확장** (`@noarc` 콜백 유지, 락프리 큐/하이브리드 버스 추가) |
| `src/midi_in.ow` | **재사용 + 확장** (CoreMIDI Out 추가) |
| `src/undo.ow` | **재사용** (장기적으로 커맨드 기반 경량화) |
| `assets/default.owbnk`, `demo.owsong` | **그대로 재사용** |
| `src/ui_*.ow` (`raylib` UI) | **삭제 완료** (루트 `src/main.ow` AppKit+Metal 네이티브 앱으로 단일화) |

---

## 4. 완료 기준 (Phase 1 마일스톤)
- Intel(`x86_64`, macOS 10.14+) 및 Apple Silicon 환경에서 경고 없이 실행
- 창 리사이즈 / 전체화면(Spaces) / 독립 피아노롤 창 열기·닫기 정상 동작
- 아무 조작 없는 유휴 상태에서 Activity Monitor 기준 **CPU 사용률 1% 미만**
- `MTKView` Metal 셰이더로 Bitwig 플랫 그리드 + 플레이헤드가 지연 없이 렌더링
