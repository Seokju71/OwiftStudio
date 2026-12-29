# Owift Studio — Bug & Troubleshooting Log (`doc/TROUBLESHOOTING.md`)

> 모든 버그/에러 수정 시 **증상 · 원인 · 해결 방법 · 관련 파일**을 시간순으로 기록합니다.  
> (규칙: [`AGENT.md`](../AGENT.md))

---

## 2026-12-30

### 1. 첫 재생 시 0.0박 첫 미디노트가 누락되는 현상 (루프 시에는 정상)
- **증상:** 처음 `Space`로 재생을 시작하면 0.0박에 위치한 첫 노트가 울리지 않고, 루프가 돌아올 때만 정상 출력됨.
- **원인:** `step_playback(dt)`에서 첫 틱의 `prev`를 `self.prevBeat`(`-0.001`)가 아니라 `self.playheadBeat`(`0.0`)로 잡아서 `ns > prev && ns <= playheadBeat` (`0.0 > 0.0`) 조건이 거짓이 됨.
- **해결:** `var prev = self.prevBeat;`로 수정 (이후 오디오 스레드 `seq_step_chunk`에서도 `seqPrevBeat = seqPlayhead - 0.0001` 유지).
- **관련 파일:** `src/model.ow`, `owift_synth/src/engine.ow`

### 2. 실행 위치에 따라 `assets/demo.owsong`이 로드되지 않는 문제
- **증상:** 프로젝트 루트가 아닌 위치에서 `./dist/owift_studio`를 실행하면 기본 데모 곡 대신 4트랙 폴백 스케치만 로드됨.
- **원인:** 순수 Owift 이관 과정에서 `NSBundle.mainBundle.executablePath` 기준 경로 탐색이 빠져 있었음.
- **해결:** `try_load_default_demo()`에 `executablePath.stringByDeletingLastPathComponent` 기준 상대 경로 후보 추가.
- **관련 파일:** `src/model.ow`

### 3. `Enter` / `Esc` 키로 Key Editor 창 열기·닫기 미동작
- **증상:** 메인 창 또는 Key Editor 창에서 `Enter`를 눌러도 Key Editor가 열리거나 닫히지 않음.
- **원인:** `handle_global_key`에 `Space`(49), `Numpad 0`(82)만 등록되어 있었음.
- **해결:** `Return`(36), `Numpad Enter`(76) → `toggle_key_editor()`, `Esc`(53) → Key Editor 숨기기 추가.
- **관련 파일:** `src/main.ow`

### 4. 실시간 MIDI 입력 시 레가토/겹쳐 치기 노트가 짧게 끊김
- **증상:** 키보드에서 A를 누른 채 B를 누르고 A를 떼면 B가 즉시 끊기고, 화음(폴리) 연주 불가.
- **원인:** 트랙당 단일 고정 채널(`t.channel`)을 사용해 A의 `Note Off`가 같은 채널의 B까지 꺼버림.
- **해결:** 64+64 폴리포닉 보이스 풀(`VoicePool` 및 오디오 스레드 `0..47` / 라이브 `48..63` 분리) 도입해 각 노트별 독립 보이스 할당 및 해제.
- **관련 파일:** `src/voice_pool.ow`, `src/midi_io.ow`, `owift_synth/src/engine.ow`

### 5. 정지 상태 및 MIDI 입력 시 레벨 미터가 멈춰 있는 문제
- **증상:** 재생 중에는 미터가 움직이지만, 프로그램 시작 직후나 정지 상태에서 MIDI 건반을 칠 때는 미터가 뜬 뒤 감쇠하지 않고 멈춰 있음.
- **원인:** 정지 상태에서는 미터 감쇠·갱신 루프가 실행되지 않았음.
- **해결:** `model.decay_meters()`를 추가해 정지 중에도 `mainTimer`가 `engine.get_peaks()`와 보이스 피크를 갱신하고, 움직임이 있을 때만 화면을 리프레시(무음 유휴 시 0% 렌더).
- **관련 파일:** `src/model.ow`, `src/main.ow`

### 6. 트랙 미터가 실제 소리를 따라가지 않고 Note On 순간만 반응
- **증상:** 긴 노트나 릴리즈 테일이 울리는 동안 트랙 미터가 실제 소리와 무관하게 빠르게 꺼져 버림.
- **원인:** 트랙 미터가 실제 DSP 파형이 아닌 Note On 시점의 가짜 스파이크 + 고정 감쇠(`*= 0.88`)로 구현되어 있었음.
- **해결:** `SynthMixer`와 `FmSynth`의 `@noarc` 렌더 루프에서 각 보이스의 실제 스테레오 피크(`voicePeakL/R`)를 실시간 측정하도록 변경.
- **관련 파일:** `owift_synth/src/mixer.ow`, `owift_synth/src/fm.ow`, `owift_synth/src/engine.ow`, `src/voice_pool.ow`

### 7. 레벨 미터가 너무 작게 표시되는 문제
- **증상:** 정상적인 믹싱 레벨(`-18 ~ -12 dBFS`)에서도 미터 바가 바닥 부근에 아주 작게만 표시됨.
- **원인:** 미터 높이가 로그(dBFS)가 아닌 선형(`0.0..1.0`)으로 매핑되어 있었음(`-18 dBFS` = 12.5%).
- **해결:** Logic Pro Sectional dBFS 로그 스케일(`-60..0 dBFS`) 적용 및 MixConsole / Workspace에 실시간 dBFS 숫자 표시 추가.
- **관련 파일:** `src/widgets.ow`, `src/view_mixer.ow`, `src/view_workspace.ow`

### 8. 트랙 미터와 Stereo Out 미터 수치가 일치하지 않는 문제
- **증상:**
  1. 초기에는 단일 트랙(`-7.5 dB`)이 Stereo Out(`-12.1 dB`)보다 더 크게 표시됨.
  2. 수정 후에는 폴리 3화음 연주 시 트랙(`-21.8 dB`)이 Stereo Out(`-12.0 dB`)보다 약 10 dB 작게 표시됨.
- **원인:**
  1. `mixer.ow`/`fm.ow`에서 보이스 피크에 `master`(`0.35`/`0.25`)를 곱하지 않고 `* 2.0`을 적용해 스케일이 불일치.
  2. `VoicePool.track_peaks()`가 폴리 보이스를 합산(`sum`)하지 않고 단일 최댓값(`max`)만 반환해 3화음 기준 $20\log_{10}(3) \approx 9.54\text{ dB}$ 차이 발생.
- **해결:** 보이스 피크를 실제 출력 스케일 `fabsf(vL * master)`로 통일하고, `track_peaks()` 및 `seq_get_track_peaks()`에서 트랙 소속 보이스 피크를 합산(`sumL`/`sumR`)하도록 수정.
- **관련 파일:** `owift_synth/src/mixer.ow`, `owift_synth/src/fm.ow`, `owift_synth/src/engine.ow`, `src/voice_pool.ow`

### 9. 드럼(Snare / HiHat / Kick)의 지터·클리핑 잡음 및 고음역 알리어싱
- **증상:** 스네어와 하이햇이 지직거리는 지터/클리핑 잡음처럼 들리고, 고음역 사각파/톱니파에 거친 쇳소리 발생.
- **원인:**
  1. `WAVE_NOISE`가 LFSR을 MIDI 음정(Snare 73 Hz, HiHat 92 Hz)으로 느리게 클럭했고, Snare의 `pitchSweep = -900`이 20 Hz 바닥에 충돌.
  2. 하이햇 HPF 부재 및 선형 디케이 엔벨로프.
  3. 계단식(naive) `osc_pulse`/`osc_saw`의 고역 폴드백 알리어싱.
- **해결:**
  1. `WAVE_NOISE` 클럭을 `curFreq * 96` (`1.4kHz..22kHz`)으로 정상화 + `duty` 기반 HPF(HiHat)/대역 셰이핑(Snare) + 퍼커션 지수 감쇠(`env * env`).
  2. `dsp.ow`에 **PolyBLEP 안티알리어싱**(`osc_pulse_aa`, `osc_saw_aa`) 및 `fm.ow` 고음역 변조 지수 키-스케일링 적용.
- **관련 파일:** `owift_synth/src/dsp.ow`, `owift_synth/src/mixer.ow`, `owift_synth/src/presets.ow`, `owift_synth/src/fm.ow`

### 10. 루프 재생 시 미세하게 박자가 저는(절뚝거리는) 현상
- **증상:** 루프가 반복될 때 1마디 경계 및 연속 하이햇에서 미세하게 박자가 밀리거나 흔들림.
- **원인:**
  1. 루프 경계에서 초과 시간(`playheadBeat - loopEndBeat`)을 버리고 `loopStartBeat`로 리셋해 매 루프 0~16ms 지연 발생.
  2. 노트 트리거가 UI 메인 스레드 `16ms` `NSTimer`에 묶여 텍스트 `drawRect`와 경쟁하며 ±8~16ms 지터 발생.
- **해결:** 오디오 콜백(`@noarc`) 내부에서 **32샘플(0.725ms) 서브청크 하드웨어 샘플 클럭**으로 직접 시퀀싱하고, 루프 초과분을 정확히 이월(`loopStart + wrapped`).
- **관련 파일:** `owift_synth/src/engine.ow`, `src/model.ow`, `src/main.ow`

### 11. 재생 중 Solo/Mute 버튼 클릭 시 소리가 겹쳐 나오는 현상
- **증상:** 재생 중 특정 트랙의 Solo를 누르면 비솔로 트랙의 직전 노트가 꺼지지 않고 솔로 트랙과 동시에 울림.
- **원인:** Mute/Solo 변경 시 `seqBufA/B` 전체를 재빌드·교체하면서, 이전 버퍼에서 이미 울리던 보이스들의 `Note Off`가 유실됨.
- **해결:**
  1. `EngineState`에 실시간 트랙 믹서 테이블(`trackAudible[16]`, `trackVol[16]`)을 분리해 Mute/Solo/Volume 변경은 `notify_mix_changed()`로 버퍼 교체 없이 즉시 반영(비활성 트랙의 활성 보이스는 즉시 `note_off`).
  2. 실제 노트/클립 편집으로 `seq_commit()`이 발생할 때는 `seqBufVersion`을 증가시켜 오디오 스레드가 이전 버퍼의 고아 보이스를 안전하게 해제.
- **관련 파일:** `owift_synth/src/engine.ow`, `src/model.ow`, `src/main.ow`, `src/view_workspace.ow`, `src/view_mixer.ow`

### 12. 정지·되감기·시크·연속 클릭 시 간헐적으로 소리가 안 나는 현상
- **증상:** 재생 중 정지/되감기/룰러 이동 후 다시 재생하거나 키 에디터에서 같은 음을 빠르게 다시 클릭할 때 간헐적으로 노트 소리가 나지 않음.
- **원인:**
  1. `owift_synth/src/engine.ow`의 정지(`!seqPlaying`), 시크(`seq_seek`), 재설정(`reconfigure`) 경로에서 `seq_all_voices_off`로 보이스만 끄고 `seqBufA/B` 이벤트의 `active = false`, `voiceSlot = -1`을 초기화하지 않아, 정지 시점에 울리던 노트가 다음 재생 시 `!buf[i].active` 조건을 통과하지 못해 묵음 처리됨.
  2. UI 스레드의 `seq_seek()`가 오디오 스레드의 `seqPlayhead` / `seqPrevBeat`를 직접 덮어쓰며 레이스 컨디션(`prev > cur`)을 유발하고, 키 에디터 룰러 드래그가 매 픽셀마다 `notify_changed()`로 시퀀서 버퍼를 재빌드함.
  3. 보이스 스틸링 시 이전 이벤트가 종료(`cur >= ne`)될 때 새로 할당된 보이스까지 `note_off`하는 충돌 가능성, `audition_hold_start`의 동일 피치 조기 리턴(280ms 홀드 중 재클릭 무시), 빈 프리셋 이름 캐시 초기값(`""`) 및 `mixer_init`의 `echoLpfL/R.z1` 미초기화.
- **해결:**
  1. `EngineState`에 `seqSeekPending`/`seqSeekTarget`과 `seq_clear_buf_active()`를 도입해 정지·시작·시크·버퍼 교체·재설정 시 오디오 스레드에서 원자적으로 보이스와 이벤트 `active` 플래그를 함께 초기화.
  2. `chipEventIdx[48]`/`fmEventIdx[48]`로 슬롯 소유 이벤트 인덱스를 검증해 보이스 스틸링 후 구 이벤트의 오작동 `note_off` 방지.
  3. `view_key_editor.ow` 룰러 시크를 `notify_mix_changed()`로 전환, `model.ow` `audition_hold_start` 조기 리턴 제거, `engine.ow` 프리셋 캐시 유효 플래그(`g_last_*_valid`) 및 NaN 출력 가드 추가, `mixer.ow` `echoLpfL/R.z1` 명시적 초기화.
- **관련 파일:** `owift_synth/src/engine.ow`, `owift_synth/src/mixer.ow`, `src/model.ow`, `src/view_key_editor.ow`
