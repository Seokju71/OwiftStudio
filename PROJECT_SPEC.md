# Owift Studio — Project Specification (`PROJECT_SPEC.md`)

> **macOS Native (`AppKit + Metal`) 하이브리드 MIDI DAW**  
> **엔진:** `owift_synth` (16ch 칩튠 + 16ch 4-OP FM) + `owift_audio.out` (`@noarc`)  
> **타깃:** **macOS 10.14 (Mojave) ~ Apple Silicon(arm64, Universal-ready)**  
> **모듈 구조:** [`doc/MODULES.md`](doc/MODULES.md) · **로드맵:** [`ROADMAP.md`](ROADMAP.md)

---

## 1. 프로젝트 개요

Owift Studio는 **저CPU 이벤트 기반 Metal UI**와 **실시간 `@noarc` 오디오 엔진**을 결합한 macOS 네이티브 DAW다.

- **레이아웃:** Cubase 3-Zone 구조 + 상단 객체 전용 Info Line + 하단 **Instrument / Audio Pipeline**
- **비주얼 스타일:** Logic Pro 다크 뉴트럴 그레이 팔레트, 라운드 필 버튼, 메탈릭 실버 페이더, 팬 노브, **붙어있는 단일 녹색 스테레오 L/R 레벨 미터**
- **독립 창 분리:** `Key Editor`(피아노롤)와 `MixConsole`(믹서)은 각각 독립된 `NSWindow`로 열리며, 닫아 두면 렌더링 비용은 `0`
- **파일 호환:** `.owsong`(곡), `.owbnk`(악기 뱅크), `.owins`(악기) JSON 포맷

---

## 2. 빌드 및 실행

### `owift.toml` 핵심 설정
```toml
[package]
name = "owift_studio"
entry = "src/main.ow"

[build]
macos_min = "10.14"
arch = "x86_64" # Apple Silicon 네이티브 슬라이스는 arm64 + macos_min = "11.0" 후 lipo 통합
cflags = ["-O2"]
frameworks = ["Foundation", "AppKit", "Metal", "MetalKit", "QuartzCore", "CoreText"]
```

### 명령어
```bash
owift build --release
./dist/owift_studio
```

---

## 3. 핵심 아키텍처 규칙

### 렌더링 (Metal / AppKit)
1. **이벤트 기반 렌더링:** 모든 `MTKView`는 `paused = YES`, `MTKViewDelegate`(`drawInMTKView:`) 기반으로 동작하며, 재진입 가드(`_inDraw`)가 적용된 `drawMetalNow`로 즉시 갱신한다.
2. **4KB `setVertexBytes` 제한 회피:** 인스턴스 데이터(`OwRectInst`, 64 bytes)는 반드시 동적 확장 `id<MTLBuffer>` (`MTLResourceStorageModeShared`)로 업로드한다.
3. **재생 클럭 & 부하 분리:** 재생 타이머는 고정 `dt`가 아닌 **`CACurrentMediaTime()` 실측 경과 시간**을 사용하며, `NSRunLoopCommonModes`에서 실행한다. 재생 중 Metal은 60fps, CPU 텍스트 오버레이(`OwTextOverlay`)는 ~10fps로 분리 갱신한다.
4. **드래그 성능:** Key Editor 드래그 중에는 해당 뷰만 `refreshNow`로 즉시 갱신하고, `mouseUp`에서 `notifyChanged`를 1회 호출한다.

### 오디오 (`owift_synth.engine` / `@noarc`)
1. 실시간 콜백(`engine_render_cb`)은 **`@noarc`** 필수 — 내부 힙 할당·ARC·로그 금지.
2. `SynthMixer`는 `calloc(1, 262144)`, `FmSynth`는 `calloc(1, 32768)`로 확보하고 256프레임 청크 + `tanhf` 소프트 리미팅으로 믹싱한다.
3. 오디션 프리뷰(`auditionHoldStart`/`auditionHoldEnd`)는 **홀드 중 유지, 짧은 클릭 시 최소 `0.28s` 후 자동 `note_off`** 한다.
4. 릴리즈 빌드(`owift build --release`) 사용을 원칙으로 한다.

### UI 인터랙션 규칙
1. **상단 Info Line**은 선택된 객체(클립 또는 노트)에만 연동된다. 미선택 시 `No Object Selected`를 표시하며, 전역 파라미터(Global Transpose 등)는 넣지 않는다.
2. **Key Editor 조작:** 빈 곳 **더블클릭** 노트 생성, 빈 곳 드래그 **Marquee 다중 선택**, 오른쪽 끝 드래그 **그리드 스냅 길이 조절**, **`Delete`/`Backspace`** 삭제, **화살표 키** 이동, **`G`/`H`** 가로 줌.
3. **예약 단축키:** `R` 키는 추후 Record Enable용으로 예약한다 (리와인드는 `Numpad 0`).
4. **스테레오 레벨 미터:** `L/R` 텍스트나 가운데 분리선 없이 **붙어있는 단일 녹색 바**의 좌반부(L)·우반부(R) 높이로 표시한다.

---

## 4. 파일 포맷 (`.owsong`)

```json
{
  "format": "owsong",
  "version": 1,
  "title": "Wizard Adventure Theme",
  "bpm": 136.0,
  "ppq": 480,
  "loopStart": 0,
  "loopEnd": 3840,
  "tracks": [
    {
      "name": "Lead",
      "engine": "chip",
      "channel": 0,
      "instrument": "lead",
      "volume": 0.55,
      "pan": -0.2,
      "mute": false,
      "solo": false,
      "notes": [
        { "tick": 0, "note": 72, "duration": 210, "velocity": 0.85 }
      ]
    }
  ]
}
```
