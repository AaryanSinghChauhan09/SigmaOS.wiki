# AI and Developer Agent Architecture

## Overview
SigmaOS integrates local AI inference with zero external cloud dependencies.

## Components
| Component | Role |
|-----------|------|
| Ollama backend | Local LLM inference (Llama 3.1, CodeGemma) |
| sigmaagent CLI | Natural language to shell command translation |
| Neovim AI plugin | Inline code completion (CodeGemma 7B) |
| voice_dictation.py | Whisper ASR to text pipeline |

## Security Model
- All inference local; no telemetry.
- Model weights stored in `~/.local/share/sigmaos/models/`.
- Sandbox: Landlock + seccomp for inference processes.
