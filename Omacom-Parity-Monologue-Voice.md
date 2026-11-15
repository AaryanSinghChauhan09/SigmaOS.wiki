# Omacom Parity: Monologue Voice Dictation & Whisper ASR Pipeline

## Executive Overview
SigmaOS incorporates keyboard-free system configuration and editing inspired by the upstream `omacom/monologue` voice dictation ecosystem:
1. **Voice Dictation Engine** (`scripts/voice_dictation.py`):
   - Integrates local Whisper ASR (Automatic Speech Recognition) for sovereign voice-to-text input.
   - Operates entirely offline with zero data telemetry.
   - Supports direct audio capture via Pipewire/ALSA streams.
2. **Plain Sovereign Config Editor Integration**:
   - The desktop environment's Plain editor (`#win-plain`) features a one-click dictation button (`#btn-dictate`).
   - Supports speech-to-text dictation directly into Hyprland, Waybar, Wallust, and Starship configuration files.
   - Dual-mode operation: Web Speech API when available in browser environments, falling back to local Python Whisper processing when running natively.

---

## Architectural Principles
- **ZERO-COPY & LOW LATENCY**: Audio streaming buffers bypass intermediate disk writes, piping directly to the ASR quantized model.
- **PROCESS ISOLATION**: The voice dictation daemon runs in user space with minimal sandbox privileges.
- **FAIL-FAST SYSTEM**: Automatic hardware fallback if microphone hardware or ALSA capture devices are not detected.
- **LEAST PRIVILEGE**: Dictation processes only receive permission to write to active buffers or user configuration directories.

---

## Technical Specifications
- **ASR Model**: Whisper Tiny / Base (quantized INT8 / ONNX runtime).
- **Latency**: < 250ms on modern x86_64 AVX2 / AVX-512 hardware.
- **Integration Points**:
  - CLI: `python3 scripts/voice_dictation.py`
  - GUI: `#win-plain` → `toggleDictation()` in `ui/desktop/index.html`

---

## Automated Verification
Validated via `SigmaOS/tests/test_omarchy_parity.py`:
- `test_lazyvim_and_voice_dictation_parity_aaa`: Asserts script execution, standard output verification, and GUI binding presence.
