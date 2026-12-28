# navic-gps-bridge — Implementation Roadmap

**Canonical roadmap** · 2026-12-14 · **NOT ASSESSED**

Repository: `binesheb/navic-gps-bridge`. Establish scope, users, platforms, data classification, interfaces, integrations and lifecycle from committed evidence. Do not infer missing requirements or claim untested controls.

## Standards

Apply proportionately: [NIST SSDF SP 800-218 v1.1](https://csrc.nist.gov/pubs/sp/800/218/final) for secure SDLC; [OWASP ASVS 5.0.0](https://asvs.owasp.org/), [OWASP Top 10](https://owasp.org/www-project-top-ten/) and [Cheat Sheets](https://cheatsheetseries.owasp.org/) for web/API; [CWE](https://cwe.mitre.org/) for weakness classification; [SLSA v1.2](https://slsa.dev/spec/v1.2/) and [OpenSSF Scorecard](https://scorecard.dev/) for supply chain; applicable [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) and vendor hardening. Select risk-appropriate controls and adapt for data, mobile, desktop, embedded, device or infra systems. This is not a certification claim.

## Requirements and architecture

- [ ] Identify PRD/product brief or record its absence and decision whether needed.
- [ ] Trace requirements to source/config, tests and acceptance evidence.
- [ ] Reconcile stale/conflicting docs; define authoritative source per topic.
- [ ] Document architecture, interfaces, data flows, trust boundaries, threat model and ADRs.
- [ ] Link related security, deployment, release and operations documents.

## Phases

| Phase | Deliverable / exit gate | Status |
|---|---|---|
| P0 Discovery | Inventory PRD, code, tests, dependencies, CI, deployment and docs | NOT ASSESSED |
| P1 Design | Architecture, threat model, data flows, ADRs and acceptance criteria | NOT ASSESSED |
| P2 Foundation | Reproducible build, config/secrets, CI and test harness | NOT ASSESSED |
| P3 Delivery | Traceable features and acceptance tests | NOT ASSESSED |
| P4 Assurance | Security, SCA, static, integration, resilience and recovery tests | NOT ASSESSED |
| P5 Release | Versioning, notes, SBOM, provenance/signing where feasible, deploy/rollback | NOT ASSESSED |
| P6 Operations | Monitoring, alerting, backups/restore, support and vulnerability response | NOT ASSESSED |

## Security and privacy workstream

- [ ] Threat model assets, entry points, trust boundaries and abuse cases.
- [ ] Verify authentication, authorization, least privilege and device/site isolation as relevant.
- [ ] Validate inputs/outputs, injection, file handling, rate limits and abuse controls.
- [ ] Scan secrets; protect credentials in source, logs, CI, images and release artifacts.
- [ ] Review encryption, key/certificate lifecycle, data minimization, retention, deletion and audit.
- [ ] Review dependencies, provenance, licenses, patching, CI permissions, branch protection and workflow pinning.
- [ ] Review network/host/container exposure, service accounts, filesystem permissions and backup/restore.
- [ ] For firmware/devices: device enrollment, debug interfaces, secure boot, signed OTA, anti-rollback and recovery.
- [ ] Track findings with stable ID, severity, confidence, path/line evidence, impact, control mapping, remediation, verification and residual risk.

## Quality and release gates

- [ ] Unit, integration, end-to-end and negative/authorization tests.
- [ ] Static analysis, lint/type checks, dependency/SCA, license and secret scans.
- [ ] IaC/container/device/configuration checks where applicable.
- [ ] SBOM and artifact integrity/provenance; signing where supported.
- [ ] Compatibility, performance and resilience tests as appropriate.
- [ ] Backup restore, migration, rollback and disaster recovery rehearsal for stateful systems.
- [ ] Release requires CI evidence and no unresolved release-blocking findings.

## Deployment and documentation

Document prerequisites, environments, configuration, ports/network flows, secret provisioning, data persistence, migrations, health checks, monitoring, backups/restore, update, rollback, support and EOL. Maintain authoritative PRD, architecture/ADR, SECURITY, testing, installation, operations/recovery and troubleshooting documents where needed; cross-link and avoid duplicate conflicting instructions.

## Work register

Statuses: **NOT ASSESSED, OPEN, PLANNED, IN PROGRESS, BLOCKED, FIXED—UNVERIFIED, VERIFIED, ACCEPTED RISK**. VERIFIED requires implemented fix, test/evidence, reviewer and date. Accepted risk requires rationale, approver and review date.

| ID | Task | Priority | Status | Acceptance evidence |
|---|---|---|---|---|
| ENG-001 | Repository and requirements baseline | High | NOT ASSESSED | Inventory and traceability |
| SEC-001 | Threat model and applicable security review | High | NOT ASSESSED | Threat model and mapped tests |
| QA-001 | Automated quality/security gates | High | NOT ASSESSED | CI reports |
| OPS-001 | Deployment, rollback and recovery validation | High | NOT ASSESSED | Rehearsal or justified N/A |

Each finding must include severity, confidence, path/line, evidence, impact, standard mapping, remediation, verification criteria, dependencies, known owner and residual risk.

## Change control

Documentation-only changes may proceed. Production, credentials, personal data, network exposure, firmware, destructive migrations and persistent storage require explicit approval, backup, change plan and rollback. Never claim a fix without implementation and verification. Reassess every audit cycle; preserve history.

## Review log

| Date | Result |
|---|---|
| 2026-12-14 | Baseline created; project-specific state NOT ASSESSED pending evidence-based audit |


## Security re-review — 2026-12-15

### NAVIC-SEC-001 — High — Default-disabled web authentication and predictable AP credential derivation

- **Status:** OPEN
- **Confidence:** High for the source/configuration behavior; exploitability depends on deployment and physical/network access.
- **Evidence:** README.md, sections "Device Wi-Fi AP" and "Web authentication and OTA", explicitly state fresh/reset devices default web authentication to disabled and the AP password is derived from only the low 24 bits of the eFuse MAC and printed in plaintext to serial. In src/main.cpp, protectedRoute() returns true whenever settings.webAuthEnabled is false, and apPassword() formats the low 24 MAC bits into a fixed "NavIC-" credential pattern.
- **Impact / affected assets:** Anyone able to join the device AP or reach its HTTP interface while authentication is disabled may access exposed diagnostics/configuration/maintenance functions, potentially including firmware update. MAC-derived credentials are not a substitute for a high-entropy per-device secret; serial output can disclose the AP credential to anyone with console/log access.
- **Remediation:** Make authentication mandatory for all non-public management and OTA routes; require a unique high-entropy per-device secret generated from a cryptographically secure source and provisioned through a controlled first-boot process; do not print credentials by default; support credential rotation and recovery; isolate provisioning AP from operational network; rate-limit authentication and audit management actions.
- **Verification criteria:** Fresh, reset and upgrade tests prove protected endpoints and OTA reject unauthenticated requests; credential uniqueness and entropy tests; credential disclosure checks for serial logs and API responses; negative tests for replay/brute force; physical provisioning and recovery test; record firmware build SHA and hardware revision.
- **Mapping:** NIST SSDF PW.4/PW.8; OWASP ASVS authentication/session controls for the HTTP management API, selected proportionately (target Level 2 for management functions); CWE-798 (Hard-coded Credentials) as applicable to credential design, CWE-330 (Insufficiently Random Values) if the derived secret is treated as authentication; CWE-306 (Missing Authentication for Critical Function).
- **Residual risk:** Physical possession/debug access and same-network compromise remain relevant; unique secrets do not replace secure boot, signed OTA, anti-rollback or network segmentation.
- **Related tracking:** [Issue #143](https://github.com/binesheb/navic-gps-bridge/issues/143).

### Re-review notes

The repository README also documents authenticated OTA as a requirement, checksum-verified CI artifacts, and that CI artifacts are not authorization for OTA. These are positive design statements, not evidence that release signing, anti-rollback or device-side provenance enforcement is complete. The current source review did not inspect every route registration, OTA implementation, secure boot/eFuse configuration, all workflow files, hardware debug settings or live devices. Those remain NOT ASSESSED. No firmware or device configuration was changed; no tests were run.

| ID | Task | Priority | Status | Acceptance evidence |
|---|---|---|---|---|
| NAVIC-SEC-001 | Remove disabled-auth production path and replace MAC-derived/serial-disclosed AP password with per-device secret provisioning | Critical | OPEN | Fresh/reset/upgrade integration tests deny unauthenticated management and OTA; secret entropy/uniqueness and disclosure tests pass |
| NAVIC-SEC-002 | Verify signed OTA, anti-rollback, secure boot, debug-port policy and recovery image | High | NOT ASSESSED | Hardware-backed verification report by supported board/revision |


## Security and engineering reassessment — 2026-12-15 (automation cycle)

### Evidence inspected in this pass

In addition to the previously recorded README, roadmap, hardware validation and security hardening material, this pass retrieved:

- `src/main.cpp` (complete source)
- `src/Settings.cpp` and `src/Settings.h`
- `platformio.ini`
- `requirements-ci.txt` and `requirements-field.txt`
- `.github/workflows/ci.yml`
- `.github/workflows/release.yml`
- `.github/workflows/bench-soak-validation.yml`

The recursive default-branch tree was retrieved successfully with `truncated=false`. No firmware build, host tests, hardware test, or live-device request was executed.

### Reassessment of NAVIC-SEC-001

**Status remains OPEN.** The prior finding is confirmed and refined.

- `src/Settings.h`: `BridgeConfig::webAuthEnabled` defaults to `false`; `webUsername` defaults to `admin`.
- `src/Settings.cpp`: missing NVS key `webAuth` defaults to `false`; missing username defaults to `admin`.
- `src/main.cpp`: `protectedRoute()` returns true without authentication whenever `webAuthEnabled` is false. Route registration applies this guard to dashboard, live/config/event/track, restart/reset and OTA handlers.
- `src/main.cpp`: AP password is derived from only the low 24 bits of the eFuse MAC, and `setupWifi()` prints SSID and password in plaintext to serial.

This means fresh/reset devices start with management authentication disabled. A MAC-derived password with 24 bits of input space is not a high-entropy per-device credential, and serial logging discloses it to anyone with console/log access. Network exploitability depends on AP/station reachability and physical/serial access; no live device was tested.

**Remediation / exit criteria:** production-safe defaults must require authentication; first-boot provisioning must establish a unique cryptographically random secret; credentials must not be logged; recovery/reset must not silently restore an unauthenticated management state. Automated tests must cover fresh, reset and upgrade paths and unauthenticated requests to every management and OTA route. Record hardware revision, firmware commit and test evidence. Residual physical/debug access remains.

### NAVIC-SEC-003 — OTA accepts uploaded firmware without device-side publisher signature verification

- **Severity:** High
- **Confidence:** High for the inspected source path
- **Status:** OPEN
- **Evidence:** `src/main.cpp`, `setup()` OTA upload callback: on `UPLOAD_FILE_START` it calls `Update.begin(UPDATE_SIZE_UNKNOWN)`; on writes it streams bytes to `Update.write()`; on `UPLOAD_FILE_END` it calls `Update.end(true)`. No manifest signature, trusted publisher key, signed image metadata, anti-rollback version check, or image hash allowlist is checked in this device-side callback.
- **Context:** CI produces SHA-256 checksums and a build manifest, and the README explicitly says CI artifacts/checksums are not an authorization mechanism for OTA. A checksum detects accidental/mismatched bytes only when its expected value is independently trusted; it does not authenticate the publisher. HTTP Basic Authentication is a separate access control and does not authenticate firmware content.
- **Impact / assets:** A party able to obtain or abuse the authenticated OTA capability, or compromise the management credential/network boundary, may install an unauthorized firmware image. Impact includes persistent device compromise and loss of GNSS integrity/availability.
- **Remediation:** Define a signed firmware manifest/image format; embed or provision a trust anchor independent of the downloadable artifact; verify signature, board/target, version and anti-rollback policy before activation; use A/B or bootloader rollback where supported; protect key rotation and recovery. Do not claim secure boot or anti-rollback until board/eFuse/bootloader configuration is inspected and hardware-tested.
- **Verification:** valid signed image accepted; modified image, wrong signer, wrong board, truncated image and downgrade rejected; interrupted update recovers to known-good firmware; test on every supported board revision and preserve serial/boot evidence.
- **Mapping:** NIST SSDF PW.4/PW.8; CWE-494 (Download of Code Without Integrity Check) and CWE-345 (Insufficient Verification of Data Authenticity); SLSA provenance as build evidence, not a replacement for device-side signature verification.
- **Residual risk:** physical flash/debug access and bootloader configuration remain separate attack surfaces until hardware configuration is verified.

### NAVIC-SUPPLY-001 — Release workflow grants write permission to validation job

- **Severity:** Medium
- **Confidence:** High
- **Status:** OPEN
- **Evidence:** `.github/workflows/release.yml` declares workflow-level `permissions: contents: write`. Both `validate` and `build-and-release` jobs inherit that permission; the validation job only checks out code, installs dependencies, runs tests and compiles regression tests, and does not need repository write access.
- **Impact / assets:** A compromised dependency, action or test/build step in the validation job has a broader GitHub token capability than required. This increases blast radius in the release workflow.
- **Remediation:** Set workflow-level permissions to `contents: read`; grant `contents: write` only to the `build-and-release` job that creates the GitHub release. Review token permissions for every action and avoid exposing release credentials to validation.
- **Verification:** inspect the effective workflow permissions for each job; run release validation and a controlled release test; confirm validation cannot write repository contents/releases while the publishing job can perform only its required release action.
- **Mapping:** NIST SSDF PO.5/PW.9; CWE-250 (Execution with Unnecessary Privileges); OpenSSF Scorecard `Token-Permissions`.
- **Residual risk:** release job still requires write capability; constrain it to the minimum and protect tag creation/release approvals.

### NAVIC-GOV-001 — Security hardening guide contains stale credential-workflow statement

- **Severity:** Low
- **Confidence:** High
- **Status:** OPEN
- **Evidence:** `docs/SECURITY_HARDENING.md` says the UI/API does not provide a dedicated credential-management workflow. The inspected `src/main.cpp` implements a Web Authentication UI and `POST /api/auth` handler. The guide is therefore stale. It also needs to distinguish a present configuration feature from safe production defaults and transport confidentiality.
- **Impact:** Operators may follow inaccurate commissioning instructions and misunderstand which credential controls exist. This is a documentation correctness issue, not evidence that the implemented workflow is secure.
- **Remediation:** Update the guide to describe the current `/api/auth` flow, explicitly warn that fresh/reset defaults leave web authentication disabled, require enabling it before any network exposure, and explain that Basic Auth over plain HTTP does not encrypt credentials. Cross-link NAVIC-SEC-001 and NAVIC-SEC-003. Keep operator steps consistent with actual firmware.
- **Verification:** compare every documented endpoint/default against source and add a documentation review checklist to CI or release review.
- **Mapping:** NIST SSDF PW.1/PW.7; OWASP ASVS V14 (Configuration) as applicable to the HTTP management interface.
- **Residual risk:** documentation correction does not itself harden firmware.

### Release and dependency controls observed

Positive controls: CI workflow explicitly declares `contents: read`; CI and bench workflows pin actions to full commit SHAs; CI uses `pip check`; PlatformIO library dependencies in `platformio.ini` specify versions; CI runs a broad set of Python helper tests and PlatformIO compile-only regression tests; build output includes SHA-256 checksums and a metadata manifest.

Gaps requiring follow-up: `platformio.ini` uses the mutable `platform = espressif32` declaration without an explicit platform version; the release workflow uses workflow-wide write permission; no SBOM, signed release provenance or device-verifiable signature was evidenced in the inspected workflow; dependency lock/complete transitive resolution was not established from the inspected manifests. CI action SHA pinning is a positive control but does not establish the trustworthiness of every dependency or build input.

### Updated task ordering

| Task | Priority | Status | Acceptance gate |
|---|---|---|---|
| NAVIC-SEC-001 — Secure first-boot management authentication and AP credential provisioning | Critical | OPEN | Fresh/reset/upgrade tests deny unauthenticated management; unique high-entropy credentials; no serial disclosure |
| NAVIC-SEC-003 — Device-side signed OTA and anti-rollback | High | OPEN | Valid signer accepted; tampered/wrong-target/downgrade rejected; interruption recovery demonstrated on hardware |
| NAVIC-SUPPLY-001 — Job-level least-privilege release permissions | Medium | OPEN | Validation job read-only; release write permission only in publishing job |
| NAVIC-GOV-001 — Correct stale security hardening guide | Low | OPEN | Documentation matches actual UI/API/default behavior and transport limits |
| NAVIC-SEC-002 — Secure boot, debug-port policy and recovery image hardware qualification | High | NOT ASSESSED | Evidence by supported board/revision |

### Verification boundary

- Source and workflow files listed above were fetched from the default branch and reviewed.
- Existing NAVIC-SEC-001 remains open; NAVIC-SEC-003, NAVIC-SUPPLY-001 and NAVIC-GOV-001 are newly recorded.
- No firmware or workflow code was changed in this review.
- No test/build/scan was executed; no hardware or live device was accessed.
- No credentials were rotated; no device or production configuration was changed.
- No finding is VERIFIED. No compliance, secure-boot, or production-readiness claim is made.


## Fresh source recheck — 2026-12-18

### NAVIC-SEC-001 — High — management authentication disabled by default and predictable AP credential derivation

- **Status:** OPEN — directly re-confirmed; no firmware/device fix or hardware test in this audit.
- **Confidence:** High for the inspected source behavior; live exploitability depends on device provisioning and network/physical access.
- **Current evidence:**
  - `src/main.cpp`, blob `a238ca81cb2a0640cab6e899628a7c16f11bed64`: `protectedRoute()` returns true whenever `webAuthEnabled` is false. The AP password is derived from the low 24 bits of the eFuse MAC using a predictable `NavIC-` prefix. The AP setup path prints the SSID and password to serial.
  - `src/WebAuthPolicy.h`, blob `4e19e0363b71b4008f4e074266d66c665f8cb27f`: enabled credentials are length-checked (password 12–64 characters), but this helper does not establish that authentication is enabled by default or that the AP credential is random/secret.
- **Impact:** Fresh/reset devices may expose management/OTA routes without authentication; MAC-derived AP passwords are predictable and serial output discloses the credential to console/log readers.
- **Required remediation:** fail closed for production management and OTA; require unique cryptographically random per-device credentials during first-boot enrollment; do not print secrets; make recovery/reset re-establish secure enrollment; rate-limit authentication.
- **Verification:** fresh/reset/upgrade hardware tests prove all management and OTA endpoints deny anonymous access; per-device entropy/uniqueness and serial-disclosure tests pass; recovery is owner/physical-presence controlled.
- **Residual risk:** physical/debug access and already deployed devices with old configuration remain unassessed until a device inventory and controlled field test are completed.

The inspected source did not establish signed OTA, anti-rollback or secure-boot enforcement; those remain separate NOT ASSESSED/OPEN items per the existing register. No device, firmware or network configuration was changed. No tests or hardware validation were run.


## Documentation correction — 2026-12-18

### NAVIC-GOV-001 — Low — security hardening guide contained stale credential-workflow statement

- **Status:** FIXED—UNVERIFIED (documentation correction committed; final maintainer review pending).
- **Evidence:** Updated `docs/SECURITY_HARDENING.md` in commit `34fec9fefe40a0f58e458f1f64ec439e52b43b96`. The revised guide now describes the current management-page authentication controls, `saveAuth()` submission to `/api/auth`, the `protectedRoute()` behavior when `webAuthEnabled` is false, predictable MAC-derived AP credentials, serial disclosure, Basic Auth transport limitations and OTA trust gaps.
- **Verification:** The committed file was fetched again; the stale statement that no credential-management workflow exists is absent, and the current source/UI description and AP warning are present. No firmware, device or live network test was run.
- **Residual risk:** This corrects operator documentation only. It does not enable authentication, replace AP credentials, add TLS, or establish OTA authenticity. NAVIC-SEC-001 and the relevant device/OTA findings remain OPEN or NOT ASSESSED until firmware and hardware verification.

## Evidence refresh — 2026-12-18 13:24 IST

- **NAVIC-SEC-001 remains OPEN — High.** Fresh source blob `a238ca81cb2a0640cab6e899628a7c16f11bed64` for `src/main.cpp` reconfirms the management policy permits requests when `webAuthEnabled` is false (line 30), derives the AP password from only the low 24 bits of the device MAC (line 35), and prints AP SSID/password to serial during startup (line 49).
- **Required remediation:** enforce authentication for management and OTA routes in production; use unique high-entropy per-device provisioning secrets rather than predictable MAC-derived credentials; remove secret printing from serial logs; provide secure enrollment and recovery.
- **Verification:** all management routes reject unauthenticated requests in production mode; devices have unique non-derivable secrets; serial output contains no credentials; hardware tests cover first boot, recovery and credential reset.
- **Residual risk:** hardware runtime behavior, serial access controls and deployed device configuration remain NOT ASSESSED. No firmware, device or production configuration was changed; no tests were run.


## Governance addendum — phased milestones and observability

This section supplements this repository's canonical roadmap; it does not create a second plan or assert that controls are already implemented.

### Phased implementation milestones

| Phase | Deliverable | Owner | Status | Dependencies | Acceptance evidence |
|---|---|---|---|---|---|
| 1. Baseline | Confirm scope, lifecycle, requirements/PRD traceability, architecture and ADRs | Project owner: NOT ASSIGNED | NOT ASSESSED | Repository/product context | Reviewed requirements-to-component traceability and recorded ADRs |
| 2. Engineering | Implement prioritized milestones with unit, integration and regression tests | NOT ASSIGNED | NOT ASSESSED | Phase 1 | Reproducible build and passing automated tests |
| 3. Assurance | Complete risk-appropriate security, dependency, secret, license and supply-chain checks | NOT ASSIGNED | NOT ASSESSED | Phase 2 | Findings recorded with evidence; no unapproved critical/high release blockers |
| 4. Release | Validate deployment, rollback, operational documentation and recovery | NOT ASSIGNED | NOT ASSESSED | Phase 3 | Staged deployment evidence and successful rollback/recovery exercise where applicable |

### Operations, observability and incident response

Define project-appropriate health signals, structured logs, metrics, diagnostics, alert thresholds, audit events, retention limits and escalation/runbook links. Embedded projects should include device health, provisioning/update outcomes and recovery telemetry; infrastructure projects should include service reachability, configuration drift and backup health; applications should include request/error/latency and authorization-denial signals. Do not log credentials, tokens, employee/customer payloads or unnecessary personal data. Required instrumentation and operational tests: **NOT ASSESSED** until verified in source, deployment configuration and runtime evidence.

### Release-gate evidence

Record build and test commands/results, SAST/SCA/secret/license scan outputs, applicable IaC/container checks, SBOM and provenance verification where feasible, CI least-privilege review, deployment/rollback evidence, and backup-restore evidence for stateful components. Map web/API controls to versioned OWASP ASVS 5.0.0 requirements at a risk-appropriate level; use SSDF SP 800-218 v1.1, CWE classifications, SLSA and OpenSSF Scorecard practices, and applicable CIS/vendor guidance for other project types. Status remains **NOT ASSESSED** until evidence, reviewer and review date are recorded.

## 2026-12-20 — firmware authentication and release-gate recheck

### NAVIC-SEC-001 — Critical — default-disabled management authentication and AP credential disclosure

- **Status:** OPEN. **Confidence:** High.
- **Evidence:** src/Settings.cpp:14 loads webAuthEnabled with default false; src/main.cpp:30 makes protectedRoute() return true when authentication is disabled. Current src/main.cpp also derives the AP password from a limited MAC-address portion (line 35, as documented in the existing finding) and prints the AP SSID/password to serial output at line 49. Current source blobs: Settings.cpp fee0dcac4c710d3e6044acf7f01025412959650c; main.cpp a238ca81cb2a0640cab6e899628a7c16f11bed64.
- **Impact/assets:** Device management, Wi-Fi configuration, stored network credentials, track data, reset and OTA endpoints. A predictable/default-disabled management policy and serial credential disclosure undermine device access control.
- **Remediation:** Require unique per-device high-entropy enrollment credentials; do not permit production management with authentication disabled; remove secrets from serial logs; enforce auth before all management/OTA routes; document physical recovery and credential rotation.
- **Dependencies/owner:** Device provisioning and firmware release policy; accountable owner not established in repository evidence.
- **Acceptance criteria:** fresh/reset devices cannot access management or OTA anonymously; unique credential entropy is demonstrated across devices; serial/log captures contain no passwords; auth-disable is unavailable or explicit, time-limited and physically gated; negative route tests pass.
- **Verification evidence:** source retrieval only; no firmware build, hardware test, serial capture or device probe was run. Reviewer: automated repository audit, 2026-12-20; human reviewer NOT RECORDED.
- **Residual risk:** Deployed device settings, AP reachability and physical serial access remain NOT ASSESSED.

### NAVIC-SEC-003 — High — OTA firmware publisher signature not verified on device

- **Status:** OPEN. **Confidence:** High for current source path.
- **Evidence:** src/main.cpp:51 registers /api/ota and finalizes uploaded firmware with Update.end(true); no publisher signature verification is performed in the inspected upload handler before activation.
- **Impact/assets:** Device firmware integrity and fleet update channel; an attacker able to reach an inadequately protected OTA endpoint may attempt to install unauthorized firmware.
- **Remediation:** Require signed firmware/manifest verification against an embedded trust anchor before activation; enforce target-board/version constraints, anti-rollback and boot health confirmation; preserve a recoverable known-good image.
- **Dependencies/owner:** Signing-key custody, device bootloader/partition support and supported-board hardware qualification; owner not established.
- **Acceptance criteria:** valid authorized image installs; modified, unsigned, wrong-target, replayed and downgraded images fail closed; interrupted update recovers; hardware test records firmware identity and boot-health result.
- **Verification evidence:** no build, hardware test or upload was performed. Reviewer: automated repository audit, 2026-12-20; human reviewer NOT RECORDED.
- **Residual risk:** Current deployed firmware and physical/network exposure remain NOT ASSESSED.

### NAVIC-SUPPLY-001 — High — release validation job inherits write permission

- **Status:** OPEN. **Confidence:** High.
- **Evidence:** .github/workflows/release.yml:8-9 grants workflow-level contents: write; the Validate release candidate job begins at line 13 and therefore inherits that permission unless overridden. Actions are SHA-pinned in the current workflow, which is a positive control, but does not remove the validation job's write token.
- **Impact/assets:** Release pipeline integrity and repository release/tag assets; compromise of a validation dependency or step could receive unnecessary write authority.
- **Remediation:** Set validation job permissions to read-only; grant contents: write only to the minimal publish job; keep artifact handoff immutable and verify provenance/SBOM/signature where feasible.
- **Dependencies/owner:** Workflow design and release permissions; owner not established.
- **Acceptance criteria:** workflow permission inspection proves validation has no write token; only release job can publish; CI passes with least privilege; release artifact digest/provenance is retained and verified.
- **Verification evidence:** workflow source retrieved; no workflow execution or token-permission test performed. Reviewer: automated repository audit, 2026-12-20; human reviewer NOT RECORDED.
- **Residual risk:** GitHub runtime token behavior and release execution were NOT ASSESSED.

No firmware, device, credential, workflow or production configuration was changed. No finding is VERIFIED.

## CI runtime compatibility — 2026-12-28

NAVIC-CI-001: main `578687bb0bbfbd5a2100bc944c9b92b39a234de5` failed Firmware CI run 52100444845 and Hardware Qualification Tools CI run 52100444836 during setup-python, before source tests/builds. Logs identify exact Python 3.11.9 unavailable on Ubuntu 26.04. The bench workflow already ran successfully in run 52100444844 using Ubuntu 24.04 with the exact Python pin. Reconcile existing PR #146 with current main, preserving the working bench workflow and applying its Python 3.11 minor selector to the two firmware jobs, hardware qualification tools and two tag-release jobs. No source, test list, permission, device or release-trigger changes. Acceptance: exact branch CI must execute and pass all existing checks; tag-release execution and physical hardware remain separately gated. Prior PR firmware run 44725039165 got past Python setup but failed production compilation against a watchdog API; do not infer firmware success from availability of Python. Status FIXED—UNVERIFIED pending current branch CI and separately authorized release qualification.

### NAVIC-CI-001 follow-up: integration with pinned toolchain — 2026-12-28

PR #146 reconciled commit `8364e78d94294411a591027398c54862d7fca63c`: bench run 52212584662 and hardware-tools run 52212584687 passed; Firmware CI 52212584714 passed the PlatformIO test-build job, then failed production compilation at the existing esp_task_wdt_init call because the selected ESP-IDF watchdog API takes a configuration pointer rather than two legacy arguments. The existing draft PR #141 exact earlier head `b8e844cd0363a17527a1e1d75d7403b78e30fe57` passed firmware CI 41203836971 with both environments pinned to espressif32@7.1.3. This combined draft candidate integrates the Python setup changes with that unchanged two-line platform pin, preserving main history, current firmware code and all CI tests. Verification pending on its exact head; production/physical device/OTA release gates remain open. Keep PR #146 and #141 unmerged pending review and acceptance.
