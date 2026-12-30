# INCQ-GREE

Reusable protocol library and equipment adapter for GREE-compatible heating and cooling systems in the INCQ ecosystem. Initial hardware targets are the Premier Products ECO COOL Free Blow 15K BTU heat pump and ECO COOL Ducted V2 15K BTU heat pump.

**Status:** Design baseline. No protocol implementation or hardware compatibility test has been completed in this repository. Wi-Fi/GREE+ support does not establish that a particular unit exposes a compatible local GREE protocol.

## Responsibilities
- Local discovery, identification, binding and session lifecycle for supported GREE devices.
- Version-specific protocol encoding, decoding and encryption using audited libraries.
- Typed capabilities, status, commands, readback, errors and connection health.
- Heating, cooling, power, fan, setpoint and other verified functions.
- ESP32/ESP-IDF adapter and portable C/C++ core usable by Linux/Camp.
- Mock transport, recorded sanitized fixtures and hardware compatibility tests.
- Optional MQTT gateway adapter using INCQ common conventions.

## Consumers
- [INCQ Thermostat](https://github.com/warmkessel/INCQ-Thermostat): climate zones, sensor selection, schedules, alerts and equipment ownership; delegates GREE wire communication to this repository.
- [INCQ-ESP32-Common](https://github.com/warmkessel/INCQ-ESP32-Common): shared ESP32 networking, provisioning, MQTT, device security and diagnostics.

## Documentation
[Detailed design and requirements](docs/DESIGN.md)

## Planned layout
~~~
core/                    # portable protocol and typed API
adapters/espidf/          # ESP-IDF transport and component packaging
adapters/posix/           # Linux transport
adapters/mqtt/            # optional authorized INCQ equipment adapter
examples/
tests/fixtures/
docs/
~~~

Do not bypass native HVAC safety controls. Verify local protocol support on each actual model and firmware before enabling control.
