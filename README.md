# Owift Studio

**macOS 네이티브(`AppKit + Metal + CoreGraphics`) 하이브리드 MIDI DAW & 신스 시퀀서**  
[Owift](https://github.com/Seokju71/owift) 언어로 작성된 **100% 순수 Owift** 앱(`src/` 내 `@objc` 0줄, `.h` 0개)입니다.

---

## 주요 기능

- **macOS 네이티브 멀티윈도우 UI (`AppKit + Metal + CoreGraphics`)**
  - **Main Workspace:** Cubase 3-Zone(좌측 Channel/Inspector, 중앙 Arranger, 하단 Audio Pipeline, 우측 VSTi Rack) + Logic Pro 스타일 다크 테마
  - **독립 창 분리:** Key Editor (`Cmd+E`), MixConsole (`Cmd+M`), Audio Setup (`Cmd+,`) — 닫으면 렌더링 비용 0
  - **이벤트 기반 Metal SDF 렌더링:** 정지/유휴 상태에서 CPU·GPU 사용률 최소화
  - **Logic Pro 스타일 미터링 & 벡터 UI:** 섹셔널 dBFS 로그 스케일, 피크 홀드 탑-다운 낙하, 메탈릭 페이더 캡, CoreGraphics 로터리 노브 LED 링
- **128보이스 실시간 `@noarc` 듀얼 신스 엔진 (`owift_synth`)**
  - **64보이스 Chiptune (PolyBLEP 안티알리어싱 + SNES Echo + 드럼 노이즈 셰이핑) + 64보이스 4-OP LUT FM**
  - **32샘플(0.725ms) 하드웨어 클럭 샘플-정확 시퀀서:** 락프리 더블버퍼, 실시간 Mute/Solo/Volume 반영, 하드-니 마스터 리미터
  - **Audio Setup (`Cmd+,`):** 출력 디바이스(CoreAudio HALOutput), 샘플레이트, 비트 심도(16/24/32-bit float), 버퍼 크기 실시간 재구성
- **CoreMIDI 입력 & 레트로스펙티브 버퍼**
  - 락프리 256슬롯 실시간 폴리포닉 MIDI 키보드 연주 + 상시 2,048이벤트 레트로스펙티브 레코딩 링버퍼
- **프로젝트 포맷 & Undo/Redo**
  - `.owsong` / `.owbnk` 열기·저장, 40단계 Undo/Redo, 내장 데모 곡(`assets/demo.owsong`) 자동 로드

---

## 단축키

| 단축키 | 동작 |
| :--- | :--- |
| `Space` | 재생 / 정지 |
| `Numpad 0` | 처음으로 되감기 |
| `Enter` / `Cmd+E` | Key Editor 창 열기/닫기 |
| `Cmd+M` | MixConsole 창 열기/닫기 |
| `Cmd+,` | Audio Setup 창 열기/닫기 |
| `Cmd+1` / `Cmd+2` / `Cmd+3` | Left / Lower / Right Zone 토글 |
| `Cmd+O` / `Cmd+S` | `.owsong` 열기 / 저장 |
| `Cmd+Shift+O` | `.owbnk` 악기 뱅크 로드 |
| `Cmd+Z` / `Cmd+Shift+Z` | Undo / Redo |
| `Cmd+Ctrl+F` | 전체화면 토글 |

---

## 요구 사항 & 빌드

### 사전 요구 사항
- **macOS 10.14 (Mojave)+** (Intel 네이티브 / Apple Silicon Rosetta 2 호환)
- **[Owift](https://github.com/Seokju71/owift)** 설치 (`owift install`)
- Xcode Command Line Tools (`clang`)

### 빌드 및 실행

```bash
# 릴리스 빌드
owift build --release

# 실행
./dist/owift_studio
```

---

## 프로젝트 구조

```text
OwiftStudio/
├── owift.toml                # 프로젝트 빌드 설정
├── src/
│   ├── main.ow               # 앱 진입점, 메뉴바, 글로벌 단축키, 타이머
│   ├── model.ow              # 공유 DAW 상태 모델, Undo/Redo, 미터 탄도 계산
│   ├── song_io.ow            # .owsong JSON 파서/직렬화, Track/Clip/MidiNote
│   ├── voice_pool.ow         # 라이브 MIDI/오디션 보이스 풀 (48..63) + 피크 합산
│   ├── midi_io.ow            # CoreMIDI 폴리포닉 입력 + 레트로스펙티브 링버퍼
│   ├── widgets.ow            # Logic Pro 미터, 메탈릭 페이더, 벡터 로터리 노브
│   ├── view_workspace.ow     # 메인 어레인저 / 인스펙터 / 파이프라인 / 트랜스포트
│   ├── view_key_editor.ow    # 독립 Key Editor (피아노롤 & 벨로시티 편집)
│   ├── view_mixer.ow         # 독립 MixConsole (멀티채널 스트립)
│   └── view_audio_setup.ow   # 독립 Audio Setup (디바이스/SR/비트/버퍼 설정)
├── assets/
│   └── demo.owsong           # 기본 데모 곡
└── doc/
    ├── MODULES.md            # 모듈 아키텍처 & 공용 라이브러리 매핑
    └── TROUBLESHOOTING.md    # 버그 원인 분석 및 해결 기록
```

---

## 문서

- [PROJECT_SPEC.md](PROJECT_SPEC.md) — UI 레이아웃·기능 상세 명세
- [ROADMAP.md](ROADMAP.md) — 단계별 로드맵 (CLAP 1.2.11 기반 Priority 1~7 포함)
- [doc/MODULES.md](doc/MODULES.md) — 순수 Owift 모듈 구조
- [doc/TROUBLESHOOTING.md](doc/TROUBLESHOOTING.md) — 트러블슈팅 기록
