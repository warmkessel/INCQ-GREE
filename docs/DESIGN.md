# INCQ-GREE — Design and Requirements
Revision 0.1 | Design baseline | 2026-12-30

## 1. Scope and boundary
Implement reusable GREE-compatible HVAC communication for the INCQ ecosystem, initially targeting [ECO COOL Free Blow](https://ecocool.premierproducts.net/products/eco-cool-free-blow-15k-btu-w-heat-pump) and [ECO COOL Ducted V2](https://ecocool.premierproducts.net/products/eco-cool-ducted-15k-btu-w-heat-pump). Manufacturer documents Wi-Fi/GREE+ for Free Blow and Wi-Fi for current Ducted V2. Older wired ducted units may differ. Local protocol, encryption variant and exposed properties must be verified on each model/firmware. If a device does not support local control, report unsupported; do not silently substitute cloud or unsafe wiring. No proprietary keys, real device identifiers or owner credentials in this public repository.

INCQ Thermostat owns the ten-zone topology, sensor selection, unit display, demand arbitration, setpoint policy and notifications. INCQ-GREE owns wire protocol, equipment capabilities and confirmed state. INCQ-ESP32-Common owns device pairing, Wi-Fi, MQTT, HTTPS, storage, security and diagnostics. HVAC retains manufacturer protections. GREE binding is separate from INCQ device pairing. Avoid duplicate GREE protocol implementations in Camp and Thermostat.

## 2. Architecture
Portable C/C++ core with injected transport, clock, cryptography, secure credential storage and diagnostic interfaces. ESP-IDF adapter for ESP32, POSIX adapter for Linux/Raspberry Pi and deterministic fake transport for tests. Use established cryptography APIs (e.g. mbedTLS where appropriate), not custom crypto. No direct dependency on LVGL, zone logic, FreeRTOS in core or Camp UI. Pin dependencies; package ESP-IDF component and portable build target once implemented. Optional MQTT adapter follows common versioned protocol, not a separate source of authority.

## 3. Local communication and discovery
Candidate protocol: local UDP port 7000, discovery/binding, encrypted JSON packets, version-specific cipher support. Discovery is bounded to user-authorized LAN/interfaces; accept only validated matching responses, handle multiple devices and changing IPs by stable identity. Store configured endpoint and binding metadata securely; no plaintext secret logs. Require explicit enrollment of selected devices. Validate schema, packet lengths, correlation, identity, unsupported flags and malformed data, enforce timeouts and rate limits. Implement tested encryption profiles independently and fail closed when not recognized; AES variant and payload details must be verified against actual units and licensed references before enabling. No universal guarantee of connectivity or supported modes. Handle disconnect, reassociation and new binding only after verified authorization. Respect existing GREE+ and native remote control, detect state changes and avoid command loops.

## 4. Typed equipment API
Suggested capabilities:
- Discover, enroll/bind, unbind, query capabilities, read status, submit command, observe updates, health and disconnect.
- Power, heat, cool, auto, fan-only, dry if supported.
- Target temperature in canonical Celsius, supported range and increments; convert at driver boundary only.
- Fan auto/low/medium/high/turbo where verified; optional swing, sleep, display and other features only when model verified.
- Measured internal temperature when actually present, quality/time, error codes when decoded, unknown fields preserved for diagnostics without guessing meaning.
- Distinguish requested, accepted, confirmed by readback, rejected, timed out and unknown. Do not claim compressor operation from power/mode property alone.

Suggested API data structures: DeviceId, Endpoint, ModelFingerprint, ProtocolProfile, Capabilities, EquipmentState, CommandRequest, CommandResult, Health, BindingStore. Immutable request ID, deadline, source/owner epoch and typed values. No automatic mutation if unsupported, expired or unauthorized. Serialize per physical equipment; status reads rate-limited separately. On inconsistent status, report uncertainty and reconcile; never toggle blindly or retry non-idempotent requests. Local polling cadence configurable and measured; adaptive backoff on failures and network recovery.

## 5. Coordination and equipment safety
Only the authorized equipment owner may issue automatic requests, whether ESP32 direct or Linux gateway. Do not run multiple active writers; GREE hardware may not implement fencing, so use fixed owner or explicit safe handover when old owner cannot be confirmed inactive. Preserve native thermostatic regulation, interlocks, compressor protection and manufacturer limits. Do not use remote command polling as a replacement for native safety; external sensor compensation only after model-specific verification. Correctly handle manual remote setpoint/mode changes as external observations, applying thermostat synchronization policy without fighting the user. No recovering old retained commands after reconnect. Owner must check readback before reporting success. Never bridge into unrelated installations.

## 6. Optional MQTT equipment adapter
Use [INCQ-ESP32-Common](https://github.com/warmkessel/INCQ-ESP32-Common) canonical topic base incq/v1/{networkId}/climate/equipment/{equipmentId} with /state (retained confirmed state), /command (non-retained authorized requests), /response (correlated outcomes), and availability through device status. Map C targets and typed modes into verified GREE properties. Apply request expiry/idempotency and ACLs inherited from common protocol; state includes timestamp, revision, availability and confirmation quality. Expose configurable endpoint, protocol profile and polling limits through common config, redacting binding material. Thermostat sends the same typed equipment request whether driver is linked in-process or hosted on Camp with MQTT. Do not duplicate zone calculations in gateway.

## 7. Compatibility matrix and tests
| Target | Wi-Fi evidence | Local protocol | Bench status |
|---|---|---|---|
| ECO COOL Free Blow 15K | Manufacturer Wi-Fi/GREE+ | Candidate GREE UDP | Pending |
| ECO COOL Ducted V2 15K | Manufacturer Wi-Fi | Candidate GREE UDP | Pending |
| Older wired Ducted | Revision-dependent | Not assumed | Out of initial scope |

Verification: capture only authorized local device traffic, sanitize identifiers/keys/network details; confirm discovery, enrollment, all supported modes, temperature units/limits, fan, state readback, manual remote coexistence, unsupported capability response, packet corruption, timeouts/loss/duplicates, reconnect without stale replay, two-device separation, absence of internet, and owner handover safety. Tests include portable unit tests for parsers, encryption fixtures based on documented/tested profiles, fuzzing of untrusted packet input, simulated UDP device and hardware-in-loop on both exact target revisions. Do not publish compatibility until tested. Capture firmware/model revision and test results, not private configuration. Source references: [ECO COOL customer resources](https://ecocool.premierproducts.net/pages/customer-resources), [GREE local connection notes](https://github.com/hass-gree/gree-climate/blob/master/docs/connection-methods.md). Review source licenses before adapting any third-party code; no third-party code copied at baseline.

## 8. Delivery stages
1. Establish portable API, transport/crypto/storage interfaces, fixtures and CI.
2. Test discovery, binding and protocol profiles against actual Free Blow and Ducted V2 units.
3. Implement typed capabilities, status, commands and confirmed readback; document limitations.
4. ESP-IDF component and POSIX adapter; simulator and integration tests.
5. Thermostat dependency and optional Camp MQTT equipment adapter.
6. Long-duration Wi-Fi/offline/reconnect and hardware-in-loop tests; tag compatible release and pin consumers.

Repository contains design only; no implementation exists yet. Exact equipment firmware and local GREE support remain open engineering questions.
