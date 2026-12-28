# Hardware

## Block list

| Block | Part | Notes |
|---|---|---|
| MCU | STM32G0-series (add exact part) | 64 MHz from HSI + PLL |
| Cellular modem | Quectel-style module (uses `AT+QHTTP...` commands). Add exact model | Powered and reset from the MCU |
| RTC | NXP PCF8523 | I²C1, battery/supercap backup recommended |
| EEPROM | I²C EEPROM (add part) | Stores phone numbers |
| Host interface | UART (USART2) | Level-shifted if the host is 5 V |
| Indicators | 4 LEDs | See below |

## Pin usage (from `main.c`)

| Function | Pin | Direction | Notes |
|---|---|---|---|
| Modem reset / power key | PA5 | Output | Low 200 ms then high to restart |
| Modem status input | PA6 | Input | Read at boot; result currently unused |
| Modem ring indicator | Pin 7 (EXTI, falling) | Input | New-SMS notification. Confirm the port |
| LED, busy / activity | PB8 | Output | Modem configuring, SMS handling |
| LED, GSM ready | PB7 | Output | Modem and SIM OK |
| LED, module error | PB3 | Output | Blink code |
| LED, SIM / HTTP fault | PB4 | Output | Blink code and HTTP failure pulse |
| Modem enable | `GSM_EN()` | Output | Defined in the GSM library |
| USART1 TX/RX | see `.ioc` | | Modem AT link |
| USART2 TX/RX | see `.ioc` | | Host link |
| I2C1 SCL/SDA | see `.ioc` | | RTC + EEPROM |

## Power notes

- Cellular modems draw current bursts of up to about 2 A on transmit. Use a supply and bulk capacitor sized for the module's datasheet.
- Add measured idle and transmit currents to the README once you have them.

## Schematic and photos

Add the schematic, PCB photos and wiring diagram under `images/` and link them here.
