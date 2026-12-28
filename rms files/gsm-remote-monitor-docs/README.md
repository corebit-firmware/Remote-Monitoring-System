# GSM Remote Monitoring Node (STM32 + Cellular Modem)

Firmware for a battery-friendly remote monitoring node. A host device or sensor board streams data frames over a UART; this firmware **timestamps them with an RTC, sends them as SMS alerts, and forwards them to a server over HTTPS** using a Quectel-style cellular modem. Authorised phone numbers are stored in external EEPROM and can be updated by SMS. The firmware supervises the modem and recovers automatically from SIM, module and network failures.

> **Status:** working prototype. See [`docs/CODE_REVIEW.md`](docs/CODE_REVIEW.md) for known limitations and the improvement roadmap.

---

## Features

| Area | What it does |
|---|---|
| SMS alerts | Formats incoming UART data with date/time and a stored number, then sends it as an SMS when signal is good |
| HTTPS forwarding | Pushes synced data to a server at a fixed interval, aborts and flags a failed HTTP session |
| Remote configuration | Receives SMS notifications (new-message interrupt from the modem), reads them and stores numbers into EEPROM |
| Timekeeping | PCF8523 real-time clock on I²C; time can be set over UART |
| Modem supervision | Staged retry with module power-cycle: SIM check → network registration → SMS and HTTP configuration |
| Status indication | LEDs for configuration in progress, GSM ready, module error and SIM/HTTP fault |

## Architecture at a glance

```mermaid
flowchart LR
    HOST[Host / sensor board] -->|USART2| MCU[(STM32 MCU)]
    MCU <-->|USART1 AT commands| MODEM[Cellular modem]
    MODEM -->|RI pin, falling edge| MCU
    MCU <-->|I2C1| RTC[PCF8523 RTC]
    MCU <-->|I2C1| EE[(EEPROM: phone numbers)]
    MODEM --> SMS[SMS network]
    MODEM --> HTTPS[HTTPS server]
```

Details in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Documentation

| Document | Contents |
|---|---|
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | Boot sequence, main loop, interrupts, clock setup, module map |
| [GSM_RECOVERY.md](docs/GSM_RECOVERY.md) | Status flags, retry and power-cycle logic, LED fault codes |
| [DATA_FLOW.md](docs/DATA_FLOW.md) | UART data to SMS pipeline, message format, HTTPS forwarding, SMS-based configuration |
| [HARDWARE.md](docs/HARDWARE.md) | Peripherals, pin usage, bill of materials |
| [CODE_REVIEW.md](docs/CODE_REVIEW.md) | Issues, risks and roadmap |
| [PUBLISHING_CHECKLIST.md](docs/PUBLISHING_CHECKLIST.md) | Final checks before the repo goes public |

## Repository layout

```
.
├── Core/
│   ├── Inc/            # main.h, custom_lib.h, RTC.h, GSM_Module.h, ...
│   └── Src/            # main.c, custom_lib.c, RTC.c, GSM_Module.c, ...
├── docs/
├── images/             # photos, block diagram, demo screenshots
└── .github/workflows/  # static analysis CI
```

## Build

1. Open the project in **STM32CubeIDE**, or regenerate from the `.ioc` file.
2. Build the Debug or Release configuration.
3. Flash with ST-LINK.

Target: STM32G0-series MCU (64 MHz from HSI + PLL). *(Add the exact part number.)*

## Configuration

Keep private values out of the repository. Put them in a header such as `config_private.h` that is listed in `.gitignore`, with a `config_private.example.h` committed instead:

- APN and server URL
- Default phone numbers and device ID
- Any authentication token

## Fill in before publishing

| Item | Where |
|---|---|
| Exact MCU part number | README |
| Modem model and firmware version | README, `docs/HARDWARE.md` |
| TIM14 period (the unit of `HTTP_FWD_INTERVAL`) | `docs/ARCHITECTURE.md` |
| Format of the three UART2 frame types | `docs/DATA_FLOW.md` |
| Photos, demo video, sample SMS and server screenshot | `images/` |
| Measured current, SMS latency, recovery time | README results table |

## Results

| Metric | Result |
|---|---|
| Boot to GSM ready | _TBD_ |
| SMS delivery time | _TBD_ |
| HTTPS forward success rate | _TBD_ |
| Recovery time after module hang | _TBD_ |
| Average current | _TBD_ |

## License

*Add a `LICENSE` file (MIT or Apache-2.0 are common choices). ST HAL and CubeMX files keep their own headers.*
