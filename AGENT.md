# Owift Studio — Agent Guidelines (`AGENT.md`)

이 문서는 Owift Studio 프로젝트에서 작업하는 AI 에이전트가 반드시 따라야 할 핵심 규칙을 정의합니다.

---

## 1. 에러·버그 수정 기록 의무 (필수)

- **모든 버그 수정, 빌드/런타임 에러 해결, DSP/UI 이상 동작 수정 후에는 반드시 [`doc/TROUBLESHOOTING.md`](doc/TROUBLESHOOTING.md)에 기록해야 합니다.**
- 각 항목에는 아래 4가지를 간결하고 명확하게 남깁니다:
  1. **증상:** 사용자 또는 빌드/실행 시 관찰된 문제
  2. **원인:** 실제 코드·아키텍처·DSP 상의 근본 원인
  3. **해결:** 적용한 수정 방법
  4. **관련 파일:** 수정된 파일 경로
- 구조나 모듈이 바뀐 경우 [`doc/MODULES.md`](doc/MODULES.md)와 [`ROADMAP.md`](ROADMAP.md)도 함께 최신화합니다.

---

## 2. 코드 아키텍처 규칙

1. **순수 Owift 원칙 (`@objc` 0줄, `.h` 0개):**
   - `OwiftStudio/src/` 내부에는 `.h` 헤더 파일과 `@objc { ... }` 블록을 두지 않습니다.
   - macOS 프레임워크(AppKit, Metal, CoreMIDI, CoreAudio) 래핑이 필요하면 전역 라이브러리(`/Users/seokju/Downloads/@VibeCoding/owift-main/libs/`)에 순수 Owift API로 추가합니다.
2. **실시간 오디오 안전성 (`@noarc`):**
   - `owift_synth`의 오디오 콜백(`engine_render_cb`, `seq_step_chunk`, `mixer_render`, `fm_render`) 내부에서는 힙 할당, ARC 객체 생성, 락, 로그 출력을 금지합니다.
   - 시퀀서 보이스(`0..47`)와 라이브 MIDI/오디션 보이스(`48..63`)의 슬롯 분리를 유지합니다.
3. **릴리즈 빌드 & 테스트 검증:**
   - 라이브러리 수정 시 `owift test`로 단위 테스트 통과를 먼저 확인합니다.
   - 앱 수정 후 `owift build --release`로 빌드를 검증합니다.
   - 전역 `owift-main/libs/`를 수정한 경우 사용자에게 `/usr/local/owift/libs` 동기화(`sudo ./bin/owift install`) 필요 여부를 안내합니다.
