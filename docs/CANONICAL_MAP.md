# Citadel Canonical Map (single source of truth)

## Front Door (the only URL humans open)
- UI: http://127.0.0.1:8787/

## Core Services (implementation details)
- UI HTTP (canonical API + sessions + RAG + persona): 8787
- Bridge (tools/controls backend): 8791
- XTTS daemon (TTS engine): 8799

## Optional Adapters (must not become required)
- TTS CORS proxy: 8788 (browser-only helper)
- Gateway: 8780 (ONLY if it mirrors UI endpoints; otherwise OFF)

## Client rules
- Browsers/voicepad MUST call same-origin on 8787.
- Browsers must NOT call 8791 or 8799 directly (unless via 8788 proxy).
- Anything needing tools/RAG/persona goes through UI (8787). UI may call bridge internally.

## Promotion rules
- New features live in ~/citadel-ai/experiments/<feature>/ until:
  - passes citadel-doctor
  - shipped in opsbundle
  - recorded in Mission Log + Law
