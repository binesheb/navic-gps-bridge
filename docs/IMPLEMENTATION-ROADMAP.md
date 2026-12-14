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
