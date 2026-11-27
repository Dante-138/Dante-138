# Ian Gomes

Firmware developer working on embedded IoT systems, and Electrical Engineering student.

I write firmware in C for Nordic nRF52 and Espressif ESP32 devices: BLE, Wi-Fi, MQTT and
LoRaWAN connectivity, low-power design and RTOS task structure. Day to day I also work with
embedded Linux gateways, bench testing and validation, and the Python tools that support it.
I prove the logic on the PC before it touches a board, and the same checks run in CI.

## Stack

- **Languages:** C, Python, Shell
- **RTOS and SDKs:** Zephyr (nRF Connect SDK), FreeRTOS (ESP-IDF)
- **Hardware:** nRF52832, nRF52840, ESP32 family
- **Connectivity:** BLE, Wi-Fi, MQTT, LoRaWAN
- **IoT backend:** ChirpStack, Mosquitto, InfluxDB, PostgreSQL, Grafana
- **Quality and CI:** GitHub Actions, ASan, UBSan, cppcheck, ruff, pytest, Dependabot
- **Tools:** Git, Docker, J-Link, nrfjprog, CMake, West

## Recent work (November 2026)

- Published [lib-embedded-c-ci](https://github.com/Dante-138/lib-embedded-c-ci): reusable C11
  modules for firmware, with no dynamic allocation and no vendor SDK, tested on the PC with ASan,
  UBSan and cppcheck on every push.
- Built [eng-iot-telemetry-pipeline](https://github.com/Dante-138/eng-iot-telemetry-pipeline): a
  LoRaWAN data bench that starts with one `docker compose up` and follows a reading from simulated
  sensors through ChirpStack and MQTT to InfluxDB, PostgreSQL, Grafana and a PASS or FAIL device
  approval report.
- Moved the button handling in
  [fw-nrf52840-ble-sensor-monitor](https://github.com/Dante-138/fw-nrf52840-ble-sensor-monitor) out
  of the interrupt (debounce on delayed work) and put the shared sensor state behind a mutex.
- Hardened CI in all seven firmware repositories: nRF Connect SDK build in a container pinned by
  digest, actions pinned by commit SHA, weekly Dependabot updates.
- Added a CI gate to [tool-embedded-bench](https://github.com/Dante-138/tool-embedded-bench): ruff
  and unit tests on Linux and Windows.

## Projects

### Firmware (Zephyr, nRF Connect SDK)

- [fw-nrf52840-ble-uart](https://github.com/Dante-138/fw-nrf52840-ble-uart): BLE to UART bridge
  with the Nordic UART Service, async UART with DMA.
- [fw-nrf52840-ble-beacon-scanner](https://github.com/Dante-138/fw-nrf52840-ble-beacon-scanner):
  iBeacon transmitter and BLE device scanner.
- [fw-nrf52840-ble-sensor-monitor](https://github.com/Dante-138/fw-nrf52840-ble-sensor-monitor):
  die temperature and supply voltage over BLE notifications.
- First nRF52 exercises: [fw-nrf52832-ble-uart](https://github.com/Dante-138/fw-nrf52832-ble-uart),
  [fw-nrf52832-blinky-echo](https://github.com/Dante-138/fw-nrf52832-blinky-echo),
  [fw-nrf52840-button-echo](https://github.com/Dante-138/fw-nrf52840-button-echo),
  [fw-nrf52840-dk-thermometer](https://github.com/Dante-138/fw-nrf52840-dk-thermometer).

### Libraries, tools and IoT backend

- [lib-embedded-c-ci](https://github.com/Dante-138/lib-embedded-c-ci): reusable C11 firmware
  modules tested on the host with sanitizers.
- [tool-embedded-bench](https://github.com/Dante-138/tool-embedded-bench): Python tools for the
  bench: serial and MQTT loggers, LoRa airtime and link budget, BLE advertising parser, battery
  life, CRC.
- [eng-iot-telemetry-pipeline](https://github.com/Dante-138/eng-iot-telemetry-pipeline):
  reproducible LoRaWAN telemetry bench, from radio to approval report.

### How I work

- [eng-software-quality](https://github.com/Dante-138/eng-software-quality): quality gate template
  (CI, tests, sanitizers, review) for projects built with AI agents.
- [eng-ai-agent-orchestration](https://github.com/Dante-138/eng-ai-agent-orchestration): how I run
  AI coding agents: small verifiable tasks, review by someone who did not write the code, and the
  human decides and merges (in Portuguese).

### Other

- [app-foco](https://github.com/Dante-138/app-foco): personal organization app for routines,
  habits and tasks (in Portuguese, in development).
