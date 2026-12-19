# Deployment Security Hardening

The bridge is designed for local/embedded operation, but its Wi-Fi web UI, configuration API, TCP NMEA service, and OTA endpoint should be treated as network-exposed services whenever station mode is enabled.

## Before field deployment

- Keep the device access point disabled unless it is required for commissioning or recovery.
- If station mode is enabled, place the bridge on a trusted management/VLAN network rather than an untrusted guest network.
- Enable web authentication before exposing the web UI beyond the isolated commissioning network.
- Use a unique administrator username and strong password; do not reuse the Wi-Fi password.
- Treat OTA as an administrative operation and never expose the device directly to the public Internet.
- Restrict TCP port 10110 to the downstream GPS consumer where the surrounding network supports ACLs/firewall rules.
- Change credentials after transferring a device between operators or test sites.
- Do not treat the device AP password as a secret suitable for production access control: the current source derives it from a limited MAC-address portion and prints it to serial output.

## Current security boundaries

### Web/API

The current source includes a Web Authentication section in the management page, username/password fields and a client-side `saveAuth()` operation that submits to `/api/auth`. The route policy in `src/main.cpp` calls `protectedRoute()`; it returns access without a challenge when `webAuthEnabled` is false and otherwise requests HTTP Basic Authentication.

This means the presence of credential controls does not prove that authentication is enabled on a particular device. Verify the persisted setting on each device during commissioning and after reset/upgrade. Treat any device with authentication disabled as unprotected.

HTTP Basic Authentication over plain HTTP does not encrypt credentials or session traffic. Keep management traffic on an isolated trusted network until an authenticated TLS transport or a suitably protected VPN/overlay is provided and verified. Do not expose the web UI, configuration API or OTA endpoint directly to the public Internet.

### Wi-Fi access point

The commissioning AP SSID and password are derived from the ESP32 eFuse MAC address. The password uses only a limited portion of the MAC address and is therefore predictable rather than a cryptographically random per-device secret. The startup path prints AP credentials to the serial console.

Do not treat this derivation as secure device enrollment. Before field use, replace it with a unique high-entropy per-device credential provisioned through a controlled first-boot process; avoid serial disclosure; provide an owner-controlled recovery and rotation process. Protect physical/debug access to the console.

### OTA

OTA is an administrative endpoint. Only perform firmware updates from a trusted network and use firmware artifacts produced by the project's release pipeline. A checksum detects accidental corruption but does not authenticate the publisher when the checksum and firmware come from the same untrusted origin.

The firmware release path must be reviewed for TLS peer validation, independently verifiable publisher signatures, anti-rollback, target-device compatibility, boot health confirmation and interrupted-update recovery. Do not claim these properties until source and hardware tests verify them.

## Recommended commissioning sequence

1. Power the bridge with the GNSS receiver attached but keep it on an isolated commissioning network.
2. Confirm GNSS, GPS-compatible UART output, TCP streaming and `/api/live` diagnostics.
3. Configure station mode and required output settings.
4. Set a unique administrator credential and explicitly enable web authentication.
5. Verify anonymous requests to every management, diagnostics, export, maintenance and OTA route are denied.
6. Reconnect using the intended management network and verify authenticated access.
7. Disable the AP if it is not required for field recovery; if retained, use unique secure provisioning.
8. Verify that the downstream GPS consumer can reach only the configured TCP service.
9. Perform hardware validation and retain the firmware commit/tag with test evidence.
10. Record device identity, credential provisioning/rotation evidence and recovery procedure without recording the credentials themselves.

## Known hardening gaps

- Fresh/reset authentication state must be verified; source policy explicitly permits unauthenticated access whenever `webAuthEnabled` is false. Require fail-closed production commissioning and test fresh, reset and upgrade paths.
- The AP password derivation is predictable and serial output discloses it; replace with unique cryptographically random per-device provisioning.
- Basic Authentication over plain HTTP does not provide transport confidentiality; isolate the management network until a protected transport is implemented and verified.
- OTA must be assessed independently for TLS certificate validation, signed publisher metadata, anti-rollback and recovery. A same-origin checksum alone is not publisher authentication.

## Verification and status

These instructions are deployment guidance, not evidence that a device is configured securely. Record the device/firmware revision, test method, result, reviewer and date for each commissioning check. Keep firmware, hardware and live-network controls **NOT ASSESSED** until the corresponding tests are executed. No certification or production-readiness claim is made.

## Audit evidence refresh — 2026-12-19

- Current default-branch `src/main.cpp` blob: `a238ca81cb2a0640cab6e899628a7c16f11bed64`.
- Static inspection reconfirms that `protectedRoute()` permits access when `webAuthEnabled` is false, AP password material is derived from a truncated device MAC value, and the configuration UI permits changing authentication policy.
- Keep mandatory production authentication, unique per-device provisioning, secret-safe diagnostics and protected OTA as OPEN tasks until firmware tests and device commissioning evidence are recorded. No firmware was built, flashed or changed.


## Source evidence recheck — 2026-12-19

- **Existing authentication/provisioning findings remain OPEN.** Fresh retrieval of `src/main.cpp` returned blob `a238ca81cb2a0640cab6e899628a7c16f11bed64`. `protectedRoute()` returns access when `webAuthEnabled` is false; AP password derivation uses only the low 24 bits of the eFuse MAC; the web UI exposes an authentication enable/disable control. These facts reconfirm existing findings rather than creating duplicates.
- **Required remediation:** production fail-closed authentication across every management/diagnostic/export/maintenance/OTA route; unique high-entropy per-device provisioning; no credential disclosure on serial; protected management transport; signed OTA manifest/image, anti-rollback and recovery.
- **Verification:** fresh/reset/upgrade device states deny anonymous access; unique secrets are independently generated and not logged; route authorization matrix passes; invalid TLS/signature, replay/downgrade and interrupted-update tests fail safely. No firmware build, flash or hardware test was run; keep OPEN.


## Fresh audit evidence — 2026-12-19 08:24 IST

### NAVIC-SEC-001 — optional authentication bypass and predictable commissioning AP credential

- **Status:** OPEN.
- **Confidence:** High for source behavior; deployed device settings and physical exposure NOT ASSESSED.
- **Evidence:** src/main.cpp current default-branch blob a238ca81cb2a0640cab6e899628a7c16f11bed64: line 30 returns true from protectedRoute() whenever webAuthEnabled is false; line 35 derives the AP password from only the low 24 bits of the eFuse MAC. Maintenance actions are exposed in the management page (line 41). Existing commissioning guidance already warns about this derivation and Basic Auth over plain HTTP.
- **Impact:** A device commissioned with authentication disabled may expose configuration and maintenance actions to unauthenticated network clients; predictable AP credentials weaken device isolation.
- **Remediation:** Enforce fail-closed authentication for production builds and commissioning; require unique high-entropy per-device credentials from a controlled provisioning flow; protect management transport with TLS or an authenticated isolated overlay; prevent credential disclosure on serial output.
- **Verification:** Fresh, reset and upgraded devices deny anonymous access to every management/diagnostic/export/maintenance/OTA route; AP credentials are unique and non-derivable; packet capture confirms protected management transport; hardware recovery and credential rotation tests pass.
- **Residual risk:** HTTP Basic Authentication over plain HTTP and field-device state require separate deployment/hardware verification.


## Evidence refresh — 2026-12-19 09:24 IST

### NAVIC-SEC-001 — optional authentication and predictable AP credential

- **Status:** OPEN; source recheck only. No remediation or runtime verification is claimed.
- **Confidence:** High for the stated committed-source behavior.
- **Evidence:** `src/main.cpp` blob `a238ca81cb2a0640cab6e899628a7c16f11bed64` shows `protectedRoute()` returns access when `webAuthEnabled` is false; AP password derivation uses only the low 24 bits of the eFuse MAC; management UI exposes the authentication setting.
- **Impact:** Devices commissioned with authentication disabled may expose management, diagnostics and maintenance operations; predictable AP credentials weaken device isolation.
- **Remediation:** Enforce fail-closed authentication in production and commissioning, unique high-entropy per-device provisioning, protected management transport, and no credential disclosure over serial.
- **Verification criteria:** Fresh/reset/upgraded devices deny anonymous access to every protected route; credentials are unique/non-derivable; transport, recovery, OTA signature/anti-rollback and hardware tests pass.
- **Residual risk / limitations:** Deployed device settings, network exposure and physical/hardware behavior remain NOT ASSESSED.
- **Standards mapping:** NIST SSDF PW.4/PW.7/PW.8 as applicable; CWE-798/CWE-295 for HRONE, CWE-862/CWE-306 and CWE-116 for CRM as applicable, CWE-798 for bootstrap/device credentials, and relevant OWASP ASVS 5.0 controls for web/API projects. Firmware/network controls are adapted to device provisioning, authenticated transport and signed update requirements.


## NavIC source revalidation — 2026-12-19 10:24 IST

- Fresh `src/main.cpp` blob `a238ca81cb2a0640cab6e899628a7c16f11bed64` reconfirms `protectedRoute()` allows access when `webAuthEnabled` is false; AP password is derived from only the low 24 bits of the eFuse MAC; the management page exposes an authentication enable/disable control.
- **Status:** optional authentication and predictable AP provisioning remain OPEN. Deployed device settings, field network exposure and hardware behavior remain NOT ASSESSED. No firmware was built, flashed or changed.
- **Verification:** fresh/reset/upgraded devices deny anonymous access to all management, diagnostics, export, maintenance and OTA routes; per-device high-entropy credentials are unique and not derivable/logged; protected transport, signed OTA, anti-rollback and interrupted-update recovery tests pass; reviewer/date recorded.
