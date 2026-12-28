# V1 mobile maintenance confirmation correction

Planning accepted the final local V1 regression as a conditional pass. This correction addresses the mobile confirmation dialog from that review. The starting branch matched main at `f4cbad8565cd4ca3c8da617783b53f62900f6ee4`.

## Layout and workflow

At widths up to 600 CSS pixels, the proposed ticket status is at the top of the confirmation fields. The details can scroll within the dialog, and both actions have a separate row that cannot cover the details. The dialog retains its native keyboard behavior and the desktop layout. A ticket is created only after the operator opens the dialog and confirms the request. Escape and Cancel discard an unsubmitted confirmation. Explicit confirmation and retry still use the existing stable request identity and server deduplication.

| Viewport | Before | After |
| --- | --- | --- |
| 390 × 844 | ![Status obscured at 390 × 844](evidence/v1-mobile-confirmation/before-390x844.png) | ![Status visible at 390 × 844](evidence/v1-mobile-confirmation/after-390x844.png) |
| 390 × 768 | ![Status obscured at 390 × 768](evidence/v1-mobile-confirmation/before-390x768.png) | ![Status visible at 390 × 768](evidence/v1-mobile-confirmation/after-390x768.png) |

The screenshots show the actual production build at dialog open, before scrolling, with a synthetic dropped-object diagnosis. The browser regression hit-tests each rendered line of the status text in the initial dialog. The same overlap check failed on the baseline at both sizes. The corrected flow also checks Cancel's initial focus, Tab and Shift+Tab, Escape and focus restoration, zero writes on cancellation, one POST on repeated confirmation, and one persisted creation event.

## Current regression evidence

Managed Linux, Python 3.12.14, Node 24.19.0 and Chromium 154. The built site and unchanged SQLite API ran over loopback with separate disposable test fixtures. No hosting-provider account or hosted database was accessed. Incremental spend was $0.

| Check | Result |
| --- | --- |
| Complete native backend | 98 passed, 0 failed, 0 skipped |
| Complete frontend Vitest | 215 passed, 0 failed, 0 skipped |
| Complete Playwright Chromium | 73 passed, 0 failed, 0 skipped, 0 flaky (20.3 minutes) |
| TypeScript and Vite production build with Render frontend settings | Passed |
| Focused confirmation workflows | 5 passed, 0 failed, 0 skipped, including two mobile sizes and lost-response reconciliation |

## B.2 evidence reconciliation

| Gate | Previously verified and retained | Current boundary |
| --- | --- | --- |
| PostgreSQL connectivity and continuity | B.0/B.1 connected the native API to real local PostgreSQL. B.1 exercised restricted SCRAM authentication, safe HTTP 503 on database stop or bad credentials, reconnection in the same API process and record equality after API/database restarts. [B.1 rehearsal](PHASE_B1_REHEARSAL.json) · [Two-process durability](evidence/b1/B1_FRESH_DURABILITY.json) | Historical local results apply. This correction did not rerun PostgreSQL, exercise the Neon pooler, or verify TLS through Render. |
| Runtime role | The B.1 non-owner role performed supported maintenance and evidence operations. The role lacked destructive DELETE and schema privileges. [B.1 completion evidence](PHASE_B1_COMPLETION_REPORT.md) · [Runtime grants](../postgres/runtime-role.sql) | The prior rehearsal verified the local role contract. Provider-side grants and role provisioning were outside this run. |
| Backup and recovery | B.0/B.1 restored native synthetic archives into a fresh local database with all nine table fingerprints matching. They also rejected a malformed archive while preserving the populated destination. [B.0 backup](PHASE_B0_BACKUP.json) · [B.1 backup and recovery](evidence/b1/B1_FRESH_BACKUP.json) | The restore procedure has local evidence. The owner-controlled protected backup destination and an actual hosted backup and recovery remain open. |
| Release controls | The prior regression verified that `DEMO_READONLY=1` rejects diagnosis and ticket POSTs in the Render-shaped runtime. The manifest still starts read-only. [Manifest](../render.yaml) · [Pre-B.2 decision](PRE_B2_FINAL_HOSTING_VERIFICATION.md) | A fresh hosted Guided Demo requires a separately authorized write decision. Planning also needs account-level evidence of enforceable $0 behavior and hosted HTTPS, wake, restart and redeploy acceptance. |

**B.2 remains NO-GO for provisioning or deployment.** The prior verified database results stand at their documented local scope. This PR returns the mobile correction for Planning review. No cloud database, schema, hosting setting or V2 work was changed.
