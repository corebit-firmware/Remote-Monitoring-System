# Architecture

## Overview

Bare-metal STM32 HAL firmware with a **polling main loop** and a few interrupt callbacks that only set flags and counters. All heavy work (AT commands, SMS, HTTP, EEPROM) runs in the main loop.

## Clock

The system clock is derived from the internal 16 MHz HSI through the PLL:

```
HSI 16 MHz → /1 (PLLM) → ×8 (PLLN) = 128 MHz → /2 (PLLR) = 64 MHz SYSCLK
AHB = APB1 = 64 MHz, flash latency 2 wait states, voltage scale 1
```

## Peripherals

| Peripheral | Role |
|---|---|
| USART1 | AT command link to the cellular modem |
| USART2 | Data/command input from the host device; also used for status text |
| I²C1 | PCF8523 RTC and the configuration EEPROM |
| SPI1 | Initialised by CubeMX; not used in `main.c` (confirm whether another module uses it) |
| TIM14 | Periodic interrupt that increments two software counters |
| EXTI (pin 7) | Modem ring-indicator line, falling edge, signals a new SMS |
| GPIO | Modem power/reset control, status LEDs |

## Boot sequence

```mermaid
flowchart TD
    A[HAL_Init, clock, peripherals] --> B[Start UART1 and UART2 receive interrupts]
    B --> C[PCF8523 RTC init]
    C --> D[f_activateGsmService]
    D --> D1[LED busy on, enable modem, wait 15 s]
    D1 --> D2{Modem and SIM OK?}
    D2 -->|yes| D3[Configure SMS sending and incoming SMS notification, GSM-ready LED on]
    D2 -->|no| D4[Leave flags clear, supervisor retries later]
    D3 --> E
    D4 --> E[Apply pending RTC time set, read time]
    E --> F[Clear SMS state, read phone numbers from EEPROM]
    F --> G[Start TIM14 interrupt]
    G --> H[Main loop]
```

## Main loop

```c
while (1) {
    Handle_UART_Data();          // SMS alert from UART data
    Handle_New_SMS();            // react to modem "new SMS" notification
    f_GSM_retry_confiuration();  // modem supervisor and recovery
    f_HttpsDataFwd();            // periodic HTTPS upload
    f_checkSignal_strngth();     // signal quality check (library)
    /* apply a time-set request received over UART */
}
```

## Interrupts and callbacks

| Source | Callback | Action |
|---|---|---|
| UART1 / UART2 RX | HAL UART RX callbacks (in `custom_lib`) | Collect bytes, set `gUart_*_Received_Flag` when a frame is complete |
| EXTI pin 7, falling | `HAL_GPIO_EXTI_Falling_Callback` | Set `gNew_msg = 1` |
| TIM14 update | `HAL_TIM_PeriodElapsedCallback` | `gHttpFrwdCountr++`, `gChckSignlStngthCountr++` |

The `HTTP_FWD_INTERVAL` constant is **120 timer ticks**. The real interval equals 120 × the TIM14 period. *(Add the configured period here.)*

## Module map

| Module | Functions / data |
|---|---|
| `main.c` | Supervisor, SMS formatting, HTTP forwarding trigger, SMS handling, modem reset |
| `GSM_Module` | AT command layer: `GSM_SendCommand`, `GSM_CheckResponse`, `f_GSM_CheckBasicAndSIM`, `f_GSM_ConfigureSmsSending`, `f_GSM_ConfigureIncomingSms`, `GSM_HTTP_config`, `f_GSM_HTTP_DATA_FRWD`, `Send_SMS`, `GSM_Read_UnreadSMS`, `GSM_EN` |
| `RTC` | `PCF8523_Init`, `PCF8523_GetTime`, `RTC_Set_Time` |
| `custom_lib` | UART buffers and flags, EEPROM helpers (`EEPROM_ReadGSMConfig`, `EEPROM_WriteGSMConfig`), `my_memset`, `my_strlen` |

## Blocking delays in the main loop

These stall everything else while they run:

| Where | Delay |
|---|---|
| Boot, after enabling the modem | 15 s |
| Module reset (`f_reconfig_GSM`) | 200 ms + 15 s |
| HTTP configuration failure | 2 s |
| Network registration retry | 3 s per attempt |
| Final-failure LED blink | 6 × 500 ms = 3 s per pass |
| New-SMS handling | 300 ms |
