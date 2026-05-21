# CITADEL v1 Completion Spec

## Purpose
Citadel-AI is the local-first operator shell and control plane for the core AI system.

Citadel owns:
- service orchestration
- health/status reporting
- control endpoints
- memory export/status paths
- voice routing and voice service verification
- recovery and operator workflows
- stable core runtime behavior

Citadel does **not** own:
- experimental product logic
- prototype business flows
- Spicy-Cosmo feature development
- one-off experiments that are not promoted into core by review

---

## v1 Definition of Done
Citadel v1 is complete when all of the following are true:

1. Core services boot cleanly after restart.
2. `citadel-doctor` passes without major warnings.
3. `citadel-smoketest` passes.
4. `/api/ping` works.
5. `/controls` works.
6. `/command-center` works.
7. `/ctl/status` works.
8. `/ctl/chat` works with JSON-body requests.
9. `/api/memory_export` works for GET and POST.
10. ComfyUI health path works.
11. Active model inventory is intentional and minimal.
12. Voice stack is intentional and documented.
13. Log rotation is functioning and cannot silently consume the disk.
14. Disk retention rules exist for logs, exports, snapshots, staging, and voice artifacts.
15. Core and experiments are clearly separated.
16. A restore/rebuild path exists.
17. One operator handbook exists.
18. One primary UI surface is defined.

---

## Canonical Core Runtime

### Core identity
Citadel is the stable, boring, local-first control plane.

### Canonical current truths
- Primary text model: `citadel-llama3:8b`
- Vision-capable models are optional, not the default operator model
- Doctor command: `~/citadel-ai/bin/citadel-doctor`
- Primary health verifier: `~/citadel-ai/bin/citadel-smoketest`
- Core UI service: `citadel-ui-http.service`
- ComfyUI service: `comfyui.service`

### Canonical control paths
- `/api/ping`
- `/controls`
- `/command-center`
- `/ctl/status`
- `/ctl/chat`
- `/api/memory_export`

---

## Canonical Operator Commands

### Health
```bash
~/citadel-ai/bin/citadel-doctor
~/citadel-ai/bin/citadel-smoketest
systemctl --user status citadel-ui-http.service --no-pager -l
systemctl --user status comfyui.service --no-pager -l
```

### Restart
```bash
~/citadel-ai/bin/citadel-restart-safe
```

### Basic endpoint verification
```bash
curl -sS http://127.0.0.1:8787/api/ping
curl -i -sS http://127.0.0.1:8787/controls | sed -n '1,20p'
curl -i -sS http://127.0.0.1:8787/command-center | sed -n '1,20p'
curl -sS http://127.0.0.1:8787/ctl/status | sed -n '1,60p'
curl -i -sS -X POST http://127.0.0.1:8787/ctl/chat \
  -H 'Content-Type: application/json' \
  -d '{"text":"status check","say":false}' | sed -n '1,80p'
curl -i -sS http://127.0.0.1:8787/api/memory_export | sed -n '1,40p'
```

### Disk and log checks
```bash
df -h /
journalctl --disk-usage
sudo du -sh /var/log/* 2>/dev/null | sort -h | tail -n 30
sudo lsof +L1
```

---

## Operator Acceptance Checklist

### Core service acceptance
- [ ] `citadel-ui-http.service` is active
- [ ] `comfyui.service` is active
- [ ] `citadel-doctor` passes
- [ ] `citadel-smoketest` passes

### Control plane acceptance
- [ ] `/api/ping` returns OK
- [ ] `/controls` returns HTML
- [ ] `/command-center` returns HTML
- [ ] `/ctl/status` returns coherent operator status
- [ ] `/ctl/chat` returns real content, not `(empty)`
- [ ] `/api/memory_export` returns JSON on GET and POST

### Model and voice acceptance
- [ ] default model inventory is intentional
- [ ] no stale giant models are installed without purpose
- [ ] voice service path is documented
- [ ] voice checkpoints are not duplicated without policy

### Storage acceptance
- [ ] `/var/log` rotation works
- [ ] UFW logging is not set to `full`
- [ ] free disk stays above the chosen threshold
- [ ] staging/import payloads have retention rules
- [ ] exports and snapshots have retention rules

---

## Retention Policy

### Logs
- Keep normal system logs rotated and compressed.
- Keep UFW logging at `low` unless there is an active investigation.
- Truncate or rotate large live logs immediately if they exceed safe bounds.
- Do not allow uncontrolled growth in `/var/log`.

### Snapshots and exports
- Keep one current known-good baseline.
- Keep one rollback snapshot for core runtime.
- Keep recent high-value checkpoints only.
- Remove duplicate or superseded export tarballs after verification.

### Voice artifacts
- Keep one active voice pack.
- Keep one rollback voice pack.
- Remove redundant checkpoint ladders once a final model is selected.
- Do not keep duplicate `.pth` trees in multiple locations without a clear reason.

### Staging/imports
- Imported zips in staging are temporary unless explicitly archived.
- Duplicated import payloads should not remain in staging indefinitely.

### Experiments
- Experiments do not get permanent storage priority over core unless promoted.
- Experimental artifacts should live in experiment-specific locations and not leak into core.

---

## Recovery Checklist

### If Citadel seems broken
1. Run `citadel-doctor`.
2. Run `citadel-smoketest`.
3. Check `citadel-ui-http.service` status.
4. Check `comfyui.service` status.
5. Verify `/api/ping`, `/controls`, `/command-center`, `/ctl/status`, `/ctl/chat`.
6. Check disk space.
7. Check `/var/log` growth and open deleted files.
8. Only patch after inspect -> backup -> patch -> verify.

### If disk space drops unexpectedly
1. Check `df -h /`.
2. Check `journalctl --disk-usage`.
3. Check `/var/log/*` sizes.
4. Check `sudo lsof +L1`.
5. Check top Citadel directories.
6. Reduce logging before deleting data.
7. Delete only verified junk first.

---

## Core vs Experiment Boundary

### Core
- `citadel-ui-http.service`
- core UI and control endpoints
- doctor/smoketest/restart-safe
- memory export/status/control plane
- stable voice routing
- stable model selection

### Experiment
- `experiments/spicy-cosmo-ai`
- prototype product logic
- business-specific flows
- feature experiments not yet promoted

### Promotion rule
An experiment becomes core only when:
- it solves a real core need
- it has a stable owner
- it is documented
- it has rollback coverage
- it passes the same inspect -> backup -> patch -> verify discipline as core

---

## Open Cleanup Backlog
These are not emergency issues, but they are the main remaining completeness tasks:

1. XTTS artifact rationalization
2. export/snapshot retention cleanup
3. staging zip retention cleanup
4. choose one primary operator UI surface
5. improve `citadel-doctor` with PASS/WARN/FAIL output and thresholds
6. create a fresh-machine restore guide
7. document canonical services, ports, and paths in one handbook

---

## Non-Goals for v1
- merging experiments into core by default
- keeping every historical checkpoint forever
- adding random features without acceptance criteria
- allowing disk usage to rely on manual memory
- letting logs grow without enforced policy

---

## Recommended Immediate Next Actions
1. Promote this file to canonical project documentation.
2. Expand `citadel-doctor` into a stricter PASS/WARN/FAIL gate.
3. Choose the primary operator UI: `/controls` or `/command-center`.
4. Create a restore/rebuild checklist.
5. Create a written retention policy for voice artifacts and exports.

---

## Current Status Summary
Citadel core runtime is healthy, recoverable, and no longer in rescue mode.
The next phase is completion through documentation, policy, verification, and controlled cleanup — not emergency repair.

