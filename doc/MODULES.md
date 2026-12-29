# Owift Studio — Module Architecture (`doc/MODULES.md`)

> 기준 구조: **100% Pure Owift 멀티파일 (`@objc` 0줄, `.h` 0개)** + 전역 `owift` 라이브러리 (`AppKit + Metal + owift_synth @noarc`)  
> 최소 타깃: **macOS 10.14 (Mojave) ~ Apple Silicon(arm64, Universal Binary)**  
> **트러블슈팅 기록:** [`doc/TROUBLESHOOTING.md`](TROUBLESHOOTING.md) · **에이전트 지침:** [`AGENT.md`](../AGENT.md)

---

## 1. 디렉터리 구조

```text
OwiftStudio/
├── AGENT.md                  # AI 에이전트 개발 규칙 (순수 Owift, 트러블슈팅 기록 의무)
├── owift.toml                # 빌드 설정 (macos_min = "10.14", -O2, Apple 프레임워크)
├── PROJECT_SPEC.md           # 프로젝트 사양 및 개발 규칙
├── ROADMAP.md                # 단계별 개발 로드맵
├── doc/
│   ├── MODULES.md            # 모듈 구조 문서 (이 문서)
│   └── TROUBLESHOOTING.md    # 버그 원인 분석 및 해결 기록
├── assets/
│   ├── default.owbnk         # 기본 악기 뱅크
│   └── demo.owsong           # 기본 샘플 곡 (자동 로드)
└── src/                      # 순수 Owift 9개 모듈 (@objc 0줄, .h 0개)
    ├── main.ow               # StudioApp 진입점, 메뉴바, 창 관리, 16ms UI/MIDI 타이머
    ├── model.ow              # StudioModel 상태, Undo/Redo, 오디션, 더블버퍼 시퀀서 동기화, 실측 미터링
    ├── song_io.ow            # MidiNote, Clip, Track, SongData, .owsong JSON I/O (std.json)
    ├── voice_pool.ow         # 라이브 MIDI/오디션 전용 보이스 풀 (슬롯 48..63) & 트랙별 64보이스 피크 합산
    ├── midi_io.ow            # CoreMIDI 실시간 폴리포닉 입력 + 레트로스펙티브 2,048이벤트 링버퍼 + 출력 스텁
    ├── widgets.ow            # 순수 Owift 위젯 (페이더, Logic Pro Sectional dBFS 로그 미터, dB 포맷, 노브, Info Line)
    ├── view_workspace.ow     # 메인 3-Zone Workspace / Arranger / Audio Pipeline / Transport (WorkspaceLayout 통합)
    ├── view_key_editor.ow    # 독립 Key Editor 창 (피아노롤, Marquee, 리사이즈, Velocity, 단축키)
    └── view_mixer.ow         # 독립 MixConsole 창 (채널 스트립, 실버 페이더, 실측 dBFS L/R 미터 + 숫자 표시)
```

> 공용 인프라 모듈은 `.h` 파일 없는 **순수 Owift 전역 라이브러리 (`owift-main/libs/`)** 로 분리되어 있습니다.
> - **`owift_metal.ui_sdf`**: Metal Instanced SDF 셰이더, `Color`/`rgb`/`rgba`, `SdfBatch`, `SdfView`(콜백 바인딩 + `_batchWrap` 캐시 + `framebufferOnly = YES`), `draw_text`(폰트·문단 스타일 `static` 캐시)
> - **`owift_synth`**:
>   - `dsp.ow`: **PolyBLEP 안티알리어싱**(`osc_pulse_aa`, `osc_saw_aa`), ADSR, 1-Pole LPF, LFSR 노이즈
>   - `mixer.ow` / `fm.ow`: **각 64보이스 (총 128폴리)**, 보이스별 실측 스테레오 피크(`voicePeakL/R`), 고대역 드럼/노이즈 셰이핑 + 지수 감쇠 + FM 고음역 키-스케일링
>   - `engine.ow`: **`@noarc` 32샘플(0.725ms) 샘플 정확도 오디오 스레드 시퀀서**(더블 버퍼링 `seqBufA/B`, 실시간 `trackAudible`/`trackVol`, 0..47 시퀀서 / 48..63 라이브 보이스 분리), **하드-니 마스터 리미터**(`0.85..0.985`), 프리셋 1-slot 캐시 + FM `inout` 전달
> - **`owift_audio.midi_in`**: 락프리 256-slot 링버퍼 기반 CoreMIDI 실시간 입력 (`MidiInput`)
> - **`cocoa_ui`**: `AppWindow`(다크모드/최소크기/풀스크린/`now_sec`), 클로저 기반 `MenuBar`/`Menu`, `dialog.prompt_text`/`open_file`/`save_file`

---

## 2. 모듈 의존 관계

```mermaid
flowchart TD
    main["src/main.ow (StudioApp / 16ms UI+MIDI Tick)"]
    ws["src/view_workspace.ow"]
    ke["src/view_key_editor.ow"]
    mix["src/view_mixer.ow"]
    wg["src/widgets.ow (Logic dBFS Meter)"]
    mio["src/midi_io.ow (Live In + Retro Buffer)"]
    mdl["src/model.ow"]
    vp["src/voice_pool.ow (Live 48..63 + Track Sum)"]
    sio["src/song_io.ow (.owsong JSON)"]

    mtl["owift_metal.ui_sdf"]
    cocoa["cocoa_ui (app / menu / dialog)"]
    eng["owift_synth.engine (@noarc 32-sample Seq + 64+64 Poly)"]
    min["owift_audio.midi_in"]
    sjson["std.json"]

    main --> ws
    main --> ke
    main --> mix
    main --> mio
    main --> mdl
    main --> cocoa
    ws --> mdl
    ws --> sio
    ws --> wg
    ws --> mtl
    ke --> mdl
    ke --> sio
    ke --> wg
    ke --> mtl
    mix --> mdl
    mix --> sio
    mix --> wg
    mix --> mtl
    wg --> mtl
    mio --> mdl
    mio --> vp
    mio --> min
    mdl --> vp
    mdl --> sio
    mdl --> eng
    vp --> eng
    sio --> sjson
```

---

## 3. 모듈별 상세 역할

### 앱 코어 / 도메인 (`OwiftStudio/src/`, 순수 Owift)
- **`src/main.ow` (`StudioApp`)**
  - 메인 창, 독립 `Key Editor` / `MixConsole` 창 관리 및 `cocoa_ui.menu` 메뉴바 구성
  - **16ms(60fps) UI/MIDI 타이머(`mainTimer`)**: 오디오 타이밍은 `owift_synth.engine` 실시간 스레드가 전담하고, 메인 스레드는 MIDI 입력 폴링 + 하드웨어 플레이헤드(`seq_get_playhead`)·실측 피크 읽기 + Metal 60fps / 텍스트 ~10fps 갱신만 수행 (유휴 무음 시 렌더 비용 0)
  - 전역 단축키 처리 (`Space`, `Numpad 0`, `Enter`/`Esc` Key Editor 토글)
- **`src/model.ow` (`StudioModel`)**
  - 트랙/클립/선택 상태, 플레이헤드/루프/BPM, Undo/Redo 스냅샷(최대 40단계)
  - `notify_mix_changed()` vs `notify_changed()` 분리: Mute/Solo/Volume/Pan/Transport는 버퍼 교체 없이 `seq_set_track_mix`로 즉시 반영, 노트/클립 편집만 더블버퍼 `sync_audio_seq()` 수행
  - `poll_audio_clock()` / `decay_meters()`: 하드웨어 플레이헤드 동기화 + Stereo Out/Master/트랙별 실측 DSP 피크 반영
  - 실행 파일 경로(`NSBundle.mainBundle.executablePath`) 포함 `assets/demo.owsong` 자동 탐색
- **`src/song_io.ow`**
  - `MidiNote`, `Clip`, `Track`(기본 볼륨 `-6 dB` = `0.50`), `SongData` 데이터 모델
  - `std.json` 기반 `.owsong` 로드(`load_song`) / 저장(`save_song`)
- **`src/voice_pool.ow` (`VoicePool`)**
  - 라이브 MIDI 입력(`LIVE_MIDI_OWNER = -100`) 및 피아노롤 오디션 전용 보이스 풀 (**슬롯 `48..63`**, 엔진별 16보이스) — 오디오 스레드 시퀀서(`0..47`)와 완전 분리되어 스레드 경합 0
  - `track_peaks(isFm, trackIdx, includeLiveMidi)`: 시퀀서(`0..47`)와 라이브(`48..63`)의 실측 보이스 피크를 **합산**해 폴리 화음 레벨을 정확히 표시
- **`src/midi_io.ow` (`MidiIO` / `RetroMidiEvent`)**
  - **MIDI 입력 (구현 완료):** `owift_audio.midi_in.MidiInput`으로 `"OwiftStudioMIDI"` 포트 오픈, 락프리 링버퍼 폴링 → 선택 트랙에 폴리포닉 연주
  - **레트로스펙티브 레코딩 버퍼:** 녹음 중이 아닐 때도 모든 Note On/Off를 **상시 2,048이벤트 원형 버퍼**에 타임스탬프(`timeSec`, `beat`, `wasPlaying`, `trackIdx`)와 함께 기록 (`retro_count`, `retro_snapshot`, `retro_clear`)
  - **MIDI 출력 (추후 구현용 스텁):** `list_outputs()`, `open_output()`, `send_note_on()`, `send_note_off()`, `close_output()`
- **`src/widgets.ow`**
  - **Logic Pro Sectional dBFS 로그 스케일 미터** (`-60..0 dBFS`, `-12 dB` 노랑 / `-3 dB` 빨강) 및 `format_db()` 숫자 포맷
  - 순수 Owift 위젯: `emit_fader`, `emit_stereo_meter`, `emit_knob`, `emit_info_line`, `draw_info_labels`

### UI 창 / 뷰 모듈 (`OwiftStudio/src/`, 순수 Owift)
- **`src/view_workspace.ow` (`WorkspaceController` / `WorkspaceLayout`)**
  - `WorkspaceLayout` + `_cachedLayout` 재사용(0-allocation), 드래그 중 로컬 즉시 갱신
  - 좌측 채널 스트립(선택 트랙 dBFS 숫자 + 로그 미터) 및 하단 Audio Pipeline **Stereo Out 카드(dBFS 숫자 + 로그 미터)**
- **`src/view_key_editor.ow` (`KeyEditorController`)**
  - 독립 창(닫으면 렌더 비용 0), 마디 룰러 스크럽(`seek_playhead`), 피아노 건반 홀드 오디션
  - 더블클릭 노트 생성, Marquee 다중 선택, 오른쪽 엣지 그리드 스냅 리사이즈, Velocity 레인 편집, 화살표 이동/`Delete` 삭제/`G`/`H` 줌
- **`src/view_mixer.ow` (`MixerController`)**
  - 독립 창(닫으면 렌더 비용 0), 트랙별 + Stereo Out + Master 채널 스트립
  - 실버 페이더, 팬 노브, M/S, **실측 DSP L/R 로그 미터 + 실시간 dBFS 숫자 표시** (드래그 중 로컬 즉시 갱신)

---

## 4. 전역 단축키 요약

| 단축키 | 동작 |
|---|---|
| `Space` | 재생 / 정지 (모든 창 전역) |
| `Numpad 0` | 처음으로 되감기 (`R`은 Record Enable용 예약) |
| `Enter` / `Return` | 독립 **Key Editor** 창 토글 (열기 / 닫기) |
| `Esc` | **Key Editor** 창 닫기 |
| `Cmd+Z` / `Cmd+Shift+Z` | Undo / Redo (모든 창 전역) |
| `Cmd+O` / `Cmd+S` | `.owsong` 열기 / 저장 |
| `Cmd+Shift+O` | `.owbnk` 악기 뱅크 로드 |
| `Cmd+E` | 독립 **Key Editor** 창 토글 |
| `Cmd+M` | 독립 **MixConsole** 창 토글 |
| `Cmd+1` / `Cmd+2` / `Cmd+3` | 좌측 / 하단 파이프라인 / 우측 Rack 존 토글 |
| `Cmd+Ctrl+F` | 전체화면 토글 |
| `G` / `H` | 가로 축소 / 확대 (Arranger & Key Editor) |
| `↑` `↓` `←` `→` | 선택 노트 이동 (Key Editor, `Shift+↑/↓` 옥타브) |
| `Delete` / `Backspace` | 선택 노트 삭제 (Key Editor) |
